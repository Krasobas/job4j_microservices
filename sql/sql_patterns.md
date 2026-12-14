# SQL: Паттерны решения задач

> Читай условие задачи → находи триггерные слова → применяй шаблон.  
> 95% задач — это комбинация паттернов ниже.

---

## Как пользоваться этим документом

1. Прочитай условие задачи
2. Найди триггерные слова (выделены **жирным** в каждом паттерне)
3. Возьми шаблон и подставь свои таблицы/столбцы
4. Скомбинируй паттерны если задача сложная

Для практики используем эту схему:
```sql
employees    (id, name, salary, department_id, hired_at, manager_id)
departments  (id, name, budget)
orders       (id, customer_id, amount, status, created_at)
customers    (id, name, country)
products     (id, name, category, price)
order_items  (order_id, product_id, quantity, price)
```

---

# ПАТТЕРН 1: Фильтрация топ-N / ранжирование

## Триггерные слова
> «**топ N**», «**первый / последний**», «**самый высокий / низкий**»,  
> «**N-й по величине**», «**для каждого X найди Y с наибольшим Z**»

## Когда что использовать

| Задача | Инструмент |
|--------|-----------|
| Глобальный топ-1 | `ORDER BY ... LIMIT 1` |
| Глобальный топ-N | `ORDER BY ... LIMIT N` |
| Топ-1 **в каждой группе** | `ROW_NUMBER()` или `DISTINCT ON` |
| Топ-N **в каждой группе** | `ROW_NUMBER()` |
| N-й элемент глобально | `ORDER BY ... LIMIT 1 OFFSET N-1` |

## Шаблоны

```sql
-- Топ-1 глобально
SELECT name, salary FROM employees
ORDER BY salary DESC LIMIT 1;

-- Топ-N глобально
SELECT name, salary FROM employees
ORDER BY salary DESC LIMIT 5;

-- N-й по величине (например, 2-я по размеру зарплата)
SELECT DISTINCT salary FROM employees
ORDER BY salary DESC LIMIT 1 OFFSET 1;   -- OFFSET = N - 1

-- ✅ Лучше через оконную функцию (обрабатывает дубли правильно):
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) ranked
WHERE rnk = 2;

-- Топ-1 в каждой группе — ШАБЛОН ГЛАВНЫЙ
WITH ranked AS (
    SELECT
        *,
        ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rn
    FROM employees
)
SELECT * FROM ranked WHERE rn = 1;

-- Топ-1 в каждой группе — PostgreSQL-способ (короче, быстрее)
SELECT DISTINCT ON (department_id)
    department_id, name, salary
FROM employees
ORDER BY department_id, salary DESC;

-- Топ-3 в каждой группе
WITH ranked AS (
    SELECT
        *,
        ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rn
    FROM employees
)
SELECT * FROM ranked WHERE rn <= 3;
```

## Разбор задачи

**Условие:** «Найди сотрудника с самой высокой зарплатой в каждом отделе»

Видишь «в каждом отделе» → нужна группировка → это топ-1 в группе → `ROW_NUMBER() OVER (PARTITION BY ...)`

---

# ПАТТЕРН 2: Сравнение с агрегатом группы

## Триггерные слова
> «**выше среднего**», «**больше чем в своём отделе**», «**превышает средний по категории**»,  
> «**отклонение от**», «**сравни с группой**»

## Ловушка
Нельзя написать `WHERE salary > AVG(salary)` — агрегат нельзя в WHERE напрямую.  
Нужен подзапрос, JOIN или оконная функция.

## Шаблоны

```sql
-- Способ 1: Подзапрос (просто, понятно)
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);   -- глобальное среднее

-- Способ 2: Сравнение с агрегатом СВОЕЙ группы — через JOIN
SELECT e.name, e.salary, d_avg.avg_salary
FROM employees e
JOIN (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
) d_avg ON e.department_id = d_avg.department_id
WHERE e.salary > d_avg.avg_salary;

-- Способ 3: Оконная функция (элегантнее, один проход по данным)
SELECT name, salary, department_id
FROM (
    SELECT
        name, salary, department_id,
        AVG(salary) OVER (PARTITION BY department_id) AS dept_avg
    FROM employees
) t
WHERE salary > dept_avg;

-- Отклонение в процентах
SELECT
    name,
    salary,
    AVG(salary) OVER (PARTITION BY department_id) AS dept_avg,
    ROUND(
        100.0 * (salary - AVG(salary) OVER (PARTITION BY department_id))
              / AVG(salary) OVER (PARTITION BY department_id),
        2
    ) AS pct_diff
FROM employees;
```

## Разбор задачи

**Условие:** «Найди клиентов, чья сумма заказов превышает среднюю сумму заказов по их стране»

Видишь «по их стране» → сравниваем с агрегатом СВОЕЙ группы → JOIN с подзапросом или оконная функция с `PARTITION BY country`

---

# ПАТТЕРН 3: Существование / отсутствие связи

## Триггерные слова
> «**никогда не**», «**хотя бы один**», «**не имеет ни одного**», «**есть ли**»,  
> «**заказывал / не заказывал**», «**участвовал / не участвовал**»,  
> «**только те кто**», «**исключить тех кто**»

## Шаблоны

```sql
-- Кто сделал хотя бы один заказ (EXISTS — остановится при первом совпадении)
SELECT c.name FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id
);

-- Кто НЕ сделал ни одного заказа
SELECT c.name FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id
);

-- Альтернатива: LEFT JOIN + IS NULL (иногда быстрее)
SELECT c.name FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;

-- ⚠️ НЕ используй NOT IN если возможны NULL в подзапросе:
-- NOT IN с NULL вернёт пустой результат!
SELECT name FROM customers
WHERE id NOT IN (SELECT customer_id FROM orders WHERE customer_id IS NOT NULL);
-- Безопаснее: NOT EXISTS

-- Кто заказал ВСЕ продукты из списка (реляционное деление)
-- «Найди клиентов, которые заказали оба продукта: 1 и 2»
SELECT customer_id FROM orders o
JOIN order_items oi ON o.id = oi.order_id
WHERE oi.product_id IN (1, 2)
GROUP BY customer_id
HAVING COUNT(DISTINCT oi.product_id) = 2;   -- 2 = количество продуктов в списке
```

## Разбор задачи

**Условие:** «Найди менеджеров, у которых нет ни одного подчинённого»

Видишь «нет ни одного» → это `NOT EXISTS` или `LEFT JOIN + IS NULL`

```sql
SELECT e.name FROM employees e
WHERE NOT EXISTS (
    SELECT 1 FROM employees sub WHERE sub.manager_id = e.id
);
```

---

# ПАТТЕРН 4: Дубликаты — найти, удалить, оставить уникальные

## Триггерные слова
> «**дубликаты**», «**повторяющиеся**», «**встречается более одного раза**»,  
> «**уникальные**», «**оставить только первое вхождение**», «**удалить повторы**»

## Шаблоны

```sql
-- Найти значения, которые встречаются > 1 раза
SELECT email, COUNT(*) AS cnt
FROM employees
GROUP BY email
HAVING COUNT(*) > 1;

-- Найти СТРОКИ с дублирующимися значениями
SELECT * FROM employees
WHERE email IN (
    SELECT email FROM employees GROUP BY email HAVING COUNT(*) > 1
);

-- Найти дубли через оконную функцию (видишь все строки с их count)
SELECT *,
       COUNT(*) OVER (PARTITION BY email) AS email_count
FROM employees;

-- Удалить дубликаты, оставив одну строку (с минимальным id)
DELETE FROM employees
WHERE id NOT IN (
    SELECT MIN(id) FROM employees GROUP BY email
);

-- Через CTE (более читаемо):
WITH dupes AS (
    SELECT id,
           ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM employees
)
DELETE FROM employees WHERE id IN (SELECT id FROM dupes WHERE rn > 1);

-- Выбрать уникальные строки (все поля одинаковые)
SELECT DISTINCT * FROM employees;
```

## Разбор задачи

**Условие:** «Найди всех сотрудников с одинаковым email»

Видишь «одинаковый» → дубли → `GROUP BY email HAVING COUNT(*) > 1`, потом JOIN обратно

---

# ПАТТЕРН 5: Последовательные события / пробелы в данных

## Триггерные слова
> «**подряд**», «**N дней/строк подряд**», «**пробелы**», «**разрыв**»,  
> «**предыдущий / следующий**», «**изменение состояния**», «**streak**»

## Инструменты
`LAG()`, `LEAD()`, `ROW_NUMBER()`, разности дат, группировка последовательностей (islands and gaps)

## Шаблоны

```sql
-- Предыдущее / следующее значение
SELECT
    order_id,
    created_at,
    amount,
    LAG(amount, 1, 0) OVER (ORDER BY created_at)  AS prev_amount,
    LEAD(amount, 1, 0) OVER (ORDER BY created_at) AS next_amount,
    amount - LAG(amount) OVER (ORDER BY created_at) AS change
FROM orders;

-- Разница между соседними строками (например, дни между заказами)
SELECT
    customer_id,
    created_at,
    LAG(created_at) OVER (PARTITION BY customer_id ORDER BY created_at) AS prev_order,
    created_at - LAG(created_at) OVER (PARTITION BY customer_id ORDER BY created_at) AS days_gap
FROM orders;

-- Найти пробелы (дни без заказов)
WITH date_series AS (
    SELECT generate_series(MIN(created_at), MAX(created_at), '1 day'::interval)::date AS d
    FROM orders
),
order_dates AS (
    SELECT DISTINCT created_at::date AS d FROM orders
)
SELECT ds.d AS missing_date
FROM date_series ds
LEFT JOIN order_dates od ON ds.d = od.d
WHERE od.d IS NULL;

-- Паттерн "острова и пробелы" (Islands and Gaps):
-- Найти группы последовательных дней с активностью
WITH numbered AS (
    SELECT
        date,
        ROW_NUMBER() OVER (ORDER BY date) AS rn
    FROM (SELECT DISTINCT created_at::date AS date FROM orders) d
),
grouped AS (
    SELECT
        date,
        date - (rn || ' days')::interval AS grp   -- ключ группы: если даты подряд, grp одинаковый
    FROM numbered
)
SELECT MIN(date) AS streak_start, MAX(date) AS streak_end, COUNT(*) AS days
FROM grouped
GROUP BY grp
ORDER BY streak_start;

-- N строк подряд с условием (например, 3 заказа подряд > $100)
-- Классическое решение: ROW_NUMBER разница
WITH flagged AS (
    SELECT
        id, amount, created_at,
        ROW_NUMBER() OVER (ORDER BY created_at) AS rn,
        ROW_NUMBER() OVER (ORDER BY created_at)
            - ROW_NUMBER() OVER (PARTITION BY (amount > 100) ORDER BY created_at) AS grp
    FROM orders
)
SELECT MIN(created_at), MAX(created_at), COUNT(*)
FROM flagged
WHERE amount > 100
GROUP BY grp
HAVING COUNT(*) >= 3;
```

## Разбор задачи

**Условие:** «Найди клиентов, которые делали заказы 3 дня подряд»

Видишь «подряд» → паттерн islands and gaps → `ROW_NUMBER()` минус `ROW_NUMBER() PARTITION BY`

---

# ПАТТЕРН 6: Сводные таблицы (Pivot / Unpivot)

## Триггерные слова
> «**по столбцам**», «**для каждого X показать Y по Z**», «**разбить по**»,  
> «**таблица вида: строки = X, столбцы = Y**», «**сравнение за периоды**»

## Шаблоны

```sql
-- PIVOT: из строк в столбцы
-- Задача: продажи по кварталам в одной строке на год

-- Через FILTER (PostgreSQL-способ, самый чистый):
SELECT
    EXTRACT(YEAR FROM created_at)                           AS year,
    SUM(amount) FILTER (WHERE EXTRACT(QUARTER FROM created_at) = 1) AS q1,
    SUM(amount) FILTER (WHERE EXTRACT(QUARTER FROM created_at) = 2) AS q2,
    SUM(amount) FILTER (WHERE EXTRACT(QUARTER FROM created_at) = 3) AS q3,
    SUM(amount) FILTER (WHERE EXTRACT(QUARTER FROM created_at) = 4) AS q4
FROM orders
GROUP BY year
ORDER BY year;

-- Через CASE WHEN (универсально):
SELECT
    EXTRACT(YEAR FROM created_at) AS year,
    SUM(CASE WHEN EXTRACT(QUARTER FROM created_at) = 1 THEN amount ELSE 0 END) AS q1,
    SUM(CASE WHEN EXTRACT(QUARTER FROM created_at) = 2 THEN amount ELSE 0 END) AS q2,
    SUM(CASE WHEN EXTRACT(QUARTER FROM created_at) = 3 THEN amount ELSE 0 END) AS q3,
    SUM(CASE WHEN EXTRACT(QUARTER FROM created_at) = 4 THEN amount ELSE 0 END) AS q4
FROM orders
GROUP BY year;

-- Подсчёт статусов в столбцах
SELECT
    customer_id,
    COUNT(*) FILTER (WHERE status = 'completed') AS completed,
    COUNT(*) FILTER (WHERE status = 'pending')   AS pending,
    COUNT(*) FILTER (WHERE status = 'cancelled') AS cancelled
FROM orders
GROUP BY customer_id;

-- UNPIVOT: из столбцов в строки (через UNION ALL)
-- Если есть таблица с: jan_sales, feb_sales, mar_sales
SELECT year, 'jan' AS month, jan_sales AS sales FROM monthly_summary
UNION ALL
SELECT year, 'feb' AS month, feb_sales AS sales FROM monthly_summary
UNION ALL
SELECT year, 'mar' AS month, mar_sales AS sales FROM monthly_summary
ORDER BY year, month;
```

## Разбор задачи

**Условие:** «Выведи количество заказов каждого статуса для каждого клиента в одной строке»

Видишь «в одной строке» + «каждого статуса» → PIVOT → `FILTER` или `CASE WHEN` внутри `SUM/COUNT`

---

# ПАТТЕРН 7: Накопительные / скользящие вычисления

## Триггерные слова
> «**нарастающий итог**», «**running total**», «**накопительный**»,  
> «**за последние N дней**», «**скользящее среднее**», «**moving average**»,  
> «**доля от общего**», «**процент от**», «**кумулятивный**»

## Шаблоны

```sql
-- Нарастающий итог
SELECT
    created_at::date,
    amount,
    SUM(amount) OVER (ORDER BY created_at
                      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM orders;

-- Нарастающий итог сбрасывается каждый месяц
SELECT
    created_at,
    amount,
    SUM(amount) OVER (
        PARTITION BY DATE_TRUNC('month', created_at)
        ORDER BY created_at
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS monthly_running_total
FROM orders;

-- Скользящее среднее за 7 дней
SELECT
    created_at::date AS date,
    SUM(amount) AS daily_sales,
    AVG(SUM(amount)) OVER (
        ORDER BY created_at::date
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW   -- текущая + 6 предыдущих = 7 дней
    ) AS moving_avg_7d
FROM orders
GROUP BY created_at::date;

-- Процент от общего итога
SELECT
    name,
    salary,
    ROUND(100.0 * salary / SUM(salary) OVER (), 2) AS pct_of_total,
    ROUND(100.0 * salary / SUM(salary) OVER (PARTITION BY department_id), 2) AS pct_of_dept
FROM employees;

-- Процентиль / перцентиль распределение
SELECT
    name,
    salary,
    PERCENT_RANK() OVER (ORDER BY salary) AS percentile,   -- 0.0 до 1.0
    NTILE(4) OVER (ORDER BY salary)       AS quartile       -- 1,2,3,4
FROM employees;

-- ROWS vs RANGE — важное различие:
-- ROWS — физические строки (предсказуемо)
-- RANGE — логические значения (все строки с одинаковым значением попадают вместе)
SUM(amount) OVER (ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)  -- рекомендую
SUM(amount) OVER (ORDER BY date RANGE BETWEEN '6 days' PRECEDING AND CURRENT ROW)
```

## Разбор задачи

**Условие:** «Для каждого дня посчитай сумму продаж за этот и предыдущие 6 дней»

Видишь «за последние N дней» → скользящее окно → `ROWS BETWEEN N-1 PRECEDING AND CURRENT ROW`

---

# ПАТТЕРН 8: Иерархические данные (деревья)

## Триггерные слова
> «**менеджер / подчинённые**», «**родитель / дочерние**», «**все предки**»,  
> «**путь от корня**», «**дерево**», «**уровень вложенности**», «**организационная структура**»

## Шаблон: рекурсивный CTE

```sql
-- Структура: employees (id, name, manager_id)
-- manager_id = NULL означает топ-менеджера

-- Все подчинённые сотрудника с id = 1 (на всех уровнях)
WITH RECURSIVE subordinates AS (
    -- Базовый случай: сам сотрудник
    SELECT id, name, manager_id, 0 AS level
    FROM employees
    WHERE id = 1

    UNION ALL

    -- Рекурсия: подчинённые
    SELECT e.id, e.name, e.manager_id, s.level + 1
    FROM employees e
    INNER JOIN subordinates s ON e.manager_id = s.id
)
SELECT * FROM subordinates ORDER BY level, name;

-- Путь от листа до корня (предки)
WITH RECURSIVE ancestors AS (
    SELECT id, name, manager_id, name::text AS path
    FROM employees WHERE id = 5   -- начинаем с конкретного сотрудника

    UNION ALL

    SELECT e.id, e.name, e.manager_id, e.name || ' → ' || a.path
    FROM employees e
    INNER JOIN ancestors a ON e.id = a.manager_id
)
SELECT path FROM ancestors WHERE manager_id IS NULL;   -- выводим путь корневого элемента

-- Глубина дерева
WITH RECURSIVE tree AS (
    SELECT id, manager_id, 1 AS depth FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.id, e.manager_id, t.depth + 1
    FROM employees e JOIN tree t ON e.manager_id = t.id
)
SELECT MAX(depth) AS max_depth FROM tree;

-- ВАЖНО: всегда ставь защиту от циклов
WITH RECURSIVE safe_tree AS (
    SELECT id, manager_id, ARRAY[id] AS visited
    FROM employees WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id, e.manager_id, t.visited || e.id
    FROM employees e
    JOIN safe_tree t ON e.manager_id = t.id
    WHERE NOT e.id = ANY(t.visited)   -- не посещали этот узел
      AND array_length(t.visited, 1) < 100  -- или просто ограничь глубину
)
SELECT * FROM safe_tree;
```

---

# ПАТТЕРН 9: Реляционное деление («для всех»)

## Триггерные слова
> «**заказал ВСЕ продукты**», «**прошёл все курсы**», «**участвовал во всех проектах**»,  
> «**присутствовал каждый день**», «**выполнил каждое условие**»

Это паттерн реляционного деления — один из самых нелюбимых на собеседованиях.

## Шаблон

```sql
-- «Найди клиентов, которые заказали ВСЕ продукты из категории 'Electronics'»

-- Способ 1: COUNT DISTINCT = количеству условий
SELECT o.customer_id
FROM orders o
JOIN order_items oi ON o.id = oi.order_id
JOIN products p ON oi.product_id = p.id
WHERE p.category = 'Electronics'
GROUP BY o.customer_id
HAVING COUNT(DISTINCT oi.product_id) = (
    SELECT COUNT(*) FROM products WHERE category = 'Electronics'
);

-- Способ 2: NOT EXISTS (двойное отрицание — нет продукта которого он не заказал)
SELECT c.id, c.name FROM customers c
WHERE NOT EXISTS (
    SELECT p.id FROM products p WHERE p.category = 'Electronics'
    EXCEPT
    SELECT oi.product_id
    FROM orders o JOIN order_items oi ON o.id = oi.order_id
    WHERE o.customer_id = c.id
);
-- Читается: «нет такого Electronics-продукта, которого этот клиент не заказал»

-- Способ 3: через EXCEPT (более явный)
-- Находим тех, у кого в "недостающих" = 0
SELECT customer_id
FROM customers
WHERE (
    SELECT COUNT(*) FROM products WHERE category = 'Electronics'
) = (
    SELECT COUNT(DISTINCT product_id)
    FROM orders o JOIN order_items oi ON o.id = oi.order_id
    WHERE o.customer_id = customers.id
      AND oi.product_id IN (SELECT id FROM products WHERE category = 'Electronics')
);
```

---

# КАК РЕШАТЬ ЛЮБУЮ ЗАДАЧУ: АЛГОРИТМ

```
1. ПРОЧИТАЙ условие целиком, не торопись писать SQL

2. ОПРЕДЕЛИ:
   - Что на выходе? (какие столбцы, какие строки)
   - Откуда берём данные? (какие таблицы нужны)
   - Есть ли группировка? (слова: "для каждого X", "по X")
   - Есть ли фильтр по агрегату? (слова: "больше среднего", "топ N")
   - Нужны ли строки без пары? (LEFT JOIN vs INNER JOIN)

3. НАЙДИ ПАТТЕРН по триггерным словам

4. НАПИШИ запрос снизу вверх:
   а) FROM + JOIN (откуда данные)
   б) WHERE (базовые фильтры строк)
   в) GROUP BY (если есть группировка)
   г) HAVING (фильтр по агрегату)
   д) SELECT (что достать)
   е) ORDER BY + LIMIT

5. ПРОВЕРЬ результат на граничных случаях:
   - Что будет с NULL?
   - Что если группа пустая?
   - Правильно ли я использую LEFT vs INNER JOIN?
   - Есть ли дубликаты там где их не должно быть?
```

---

# КОМБИНАЦИЯ ПАТТЕРНОВ: Примеры сложных задач

## Задача: «Найди клиентов, у которых сумма заказов за последние 30 дней выше их среднего за всё время»

Видишь:
- «за последние 30 дней» → FILTER по дате
- «выше среднего за всё время» → сравнение с агрегатом → паттерн 2

```sql
SELECT customer_id
FROM (
    SELECT
        customer_id,
        SUM(amount) FILTER (WHERE created_at >= NOW() - INTERVAL '30 days') AS last_30d,
        AVG(amount) AS all_time_avg
    FROM orders
    GROUP BY customer_id
) stats
WHERE last_30d > all_time_avg;
```

## Задача: «Топ-3 продукта по продажам в каждой категории за текущий год»

Видишь:
- «топ-3 ... в каждой категории» → паттерн 1 (топ-N в группе)
- «за текущий год» → фильтр по дате

```sql
WITH sales AS (
    SELECT
        p.category,
        p.name AS product,
        SUM(oi.quantity * oi.price) AS total_sales,
        ROW_NUMBER() OVER (PARTITION BY p.category ORDER BY SUM(oi.quantity * oi.price) DESC) AS rn
    FROM order_items oi
    JOIN products p ON oi.product_id = p.id
    JOIN orders o ON oi.order_id = o.id
    WHERE EXTRACT(YEAR FROM o.created_at) = EXTRACT(YEAR FROM NOW())
    GROUP BY p.category, p.name
)
SELECT category, product, total_sales
FROM sales WHERE rn <= 3
ORDER BY category, rn;
```

## Задача: «Для каждого месяца 2024 года: выручка, выручка предыдущего месяца, рост в %»

Видишь:
- «предыдущего месяца» → `LAG()` → паттерн 5
- «рост в %» → вычисление из текущего и LAG

```sql
WITH monthly AS (
    SELECT
        DATE_TRUNC('month', created_at) AS month,
        SUM(amount) AS revenue
    FROM orders
    WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'
    GROUP BY 1
)
SELECT
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month)    AS prev_revenue,
    ROUND(
        100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
              / LAG(revenue) OVER (ORDER BY month),
        2
    ) AS pct_growth
FROM monthly
ORDER BY month;
```

---

# ШПАРГАЛКА ПО ТРИГГЕРНЫМ СЛОВАМ

| Слово в условии | Паттерн | Инструмент |
|-----------------|---------|-----------|
| топ N, первый | 1 | `LIMIT`, `ROW_NUMBER()` |
| в каждом / для каждого | 1 | `PARTITION BY` |
| N-й по величине | 1 | `DENSE_RANK()` |
| выше/ниже среднего | 2 | Подзапрос или оконная функция |
| выше среднего своей группы | 2 | `AVG() OVER (PARTITION BY)` |
| никогда не, не имеет | 3 | `NOT EXISTS`, `LEFT JOIN IS NULL` |
| хотя бы один | 3 | `EXISTS` |
| дубликаты, повторяется | 4 | `GROUP BY HAVING COUNT > 1` |
| оставить уникальные | 4 | `ROW_NUMBER()` + delete duplicates |
| подряд, streak | 5 | Islands & Gaps (`ROW_NUMBER` разность) |
| предыдущий/следующий | 5 | `LAG()` / `LEAD()` |
| пробелы в данных | 5 | `generate_series` + `LEFT JOIN` |
| по столбцам, по периодам | 6 | `FILTER` или `CASE WHEN` + агрегат |
| нарастающий, накопительный | 7 | `SUM() OVER (ROWS UNBOUNDED)` |
| за последние N дней | 7 | `ROWS BETWEEN N PRECEDING` |
| доля от общего | 7 | `/ SUM() OVER ()` |
| дерево, иерархия, предки | 8 | `WITH RECURSIVE` |
| заказал ВСЕ, прошёл все | 9 | `COUNT DISTINCT =` или `NOT EXISTS + EXCEPT` |

---

> Паттерны не запоминают — их узнают через практику.  
> Прореши 10 задач каждого паттерна и они начнут «щёлкать» автоматически.  
> Лучшие источники: **pgexercises.com** (паттерны 1-3, 7), **LeetCode Database** (1-6), **StrataScratch** (реальные бизнес-задачи, все паттерны).
