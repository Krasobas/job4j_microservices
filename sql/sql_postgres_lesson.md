# SQL и PostgreSQL: Полный курс от тех лида

> **Кому:** Джуну, который хочет уверенно работать с БД в продакшене  
> **Версия PostgreSQL:** 17.x (актуально на апрель 2026)  
> **Стиль:** Без академической воды — только то, что реально нужно в работе

---

## Как читать этот урок

Каждый раздел устроен так:
1. **Теория** — объясняю концепцию простыми словами
2. **Примеры** — реальный SQL-код
3. **Грабли** — что джуны ломают чаще всего
4. **Задачи** — конкретные упражнения со ссылками

Поднять Postgres локально прямо сейчас:
```bash
docker run --name pg-learn -e POSTGRES_PASSWORD=pass -p 5432:5432 -d postgres:17
psql -h localhost -U postgres -W
```

---

# ЧАСТЬ 1: ОСНОВЫ SQL

## 1.1 Как думать о реляционных данных

Прежде чем писать SELECT — пойми модель.

**Реляционная БД — это:**
- Данные хранятся в таблицах (relations)
- Каждая таблица — набор строк с фиксированными столбцами
- Таблицы связаны через ключи (PRIMARY KEY / FOREIGN KEY)
- Запрос — это описание ТОГО ЧТО ты хочешь получить, не КАК это получить

Это важно: ты описываешь желаемый результат, движок сам решает как его достичь (query planner). Это и сила, и ловушка — об этом поговорим в разделе про EXPLAIN.

**Пример схемы, которую будем использовать весь урок:**

```sql
-- Создаём тренировочную схему
CREATE TABLE departments (
    id       SERIAL PRIMARY KEY,
    name     VARCHAR(100) NOT NULL,
    budget   NUMERIC(12, 2)
);

CREATE TABLE employees (
    id            SERIAL PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(255) UNIQUE NOT NULL,
    department_id INTEGER REFERENCES departments(id),
    salary        NUMERIC(10, 2) NOT NULL,
    hired_at      DATE NOT NULL DEFAULT CURRENT_DATE,
    is_active     BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE projects (
    id          SERIAL PRIMARY KEY,
    title       VARCHAR(200) NOT NULL,
    starts_at   DATE,
    ends_at     DATE,
    dept_id     INTEGER REFERENCES departments(id)
);

CREATE TABLE employee_projects (
    employee_id INTEGER REFERENCES employees(id),
    project_id  INTEGER REFERENCES projects(id),
    role        VARCHAR(50),
    PRIMARY KEY (employee_id, project_id)
);

-- Наполняем данными
INSERT INTO departments (name, budget) VALUES
    ('Engineering', 500000),
    ('Marketing', 200000),
    ('HR', 100000),
    ('Sales', 300000);

INSERT INTO employees (name, email, department_id, salary, hired_at) VALUES
    ('Alice Smith',  'alice@co.com',  1, 95000, '2020-03-15'),
    ('Bob Jones',    'bob@co.com',    1, 85000, '2021-06-01'),
    ('Carol White',  'carol@co.com',  2, 70000, '2019-11-20'),
    ('Dave Brown',   'dave@co.com',   2, 65000, '2022-01-10'),
    ('Eve Davis',    'eve@co.com',    3, 60000, '2020-08-05'),
    ('Frank Wilson', 'frank@co.com',  NULL, 75000, '2023-02-14');
    -- Frank — без отдела (NULL), важен для JOIN-примеров

INSERT INTO projects (title, starts_at, ends_at, dept_id) VALUES
    ('Platform Rewrite', '2024-01-01', '2024-12-31', 1),
    ('Brand Campaign',   '2024-03-01', '2024-09-30', 2),
    ('Hiring Pipeline',  '2024-05-01', NULL,         3);

INSERT INTO employee_projects VALUES
    (1, 1, 'Lead'),
    (2, 1, 'Developer'),
    (3, 2, 'Manager'),
    (1, 3, 'Advisor');
```

---

## 1.2 SELECT — основы выборки

```sql
-- Базовый синтаксис (порядок НАПИСАНИЯ ≠ порядок ВЫПОЛНЕНИЯ)
SELECT  column1, column2        -- 5. что отдать
FROM    table_name              -- 1. откуда берём
WHERE   condition               -- 2. фильтруем строки
GROUP BY column1                -- 3. группируем
HAVING  aggregate_condition     -- 4. фильтруем группы
ORDER BY column1 DESC           -- 6. сортируем
LIMIT   10 OFFSET 20;           -- 7. пагинация
```

> **Запомни:** SQL выполняется не в том порядке, в котором пишется.  
> Порядок выполнения: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT

```sql
-- Простые примеры
SELECT name, salary FROM employees;
SELECT * FROM employees;                          -- В продакшене избегай SELECT *
SELECT name, salary * 12 AS annual_salary         -- Алиасы и вычисления
FROM employees
WHERE is_active = TRUE;

-- Фильтры
SELECT * FROM employees WHERE salary > 70000;
SELECT * FROM employees WHERE department_id IS NULL;     -- NULL проверяется через IS NULL, не = NULL!
SELECT * FROM employees WHERE salary BETWEEN 60000 AND 80000;
SELECT * FROM employees WHERE name LIKE 'A%';            -- Начинается на A
SELECT * FROM employees WHERE name ILIKE 'alice%';       -- То же, без учёта регистра (Postgres-специфика)
SELECT * FROM employees WHERE department_id IN (1, 2);
SELECT * FROM employees WHERE hired_at >= '2022-01-01';
```

### Грабли #1: NULL — не значение, а отсутствие значения

```sql
-- ЭТО НЕ РАБОТАЕТ:
SELECT * FROM employees WHERE department_id = NULL;   -- вернёт 0 строк, ВСЕГДА!

-- ЭТО ПРАВИЛЬНО:
SELECT * FROM employees WHERE department_id IS NULL;
SELECT * FROM employees WHERE department_id IS NOT NULL;

-- COALESCE — замена NULL на дефолтное значение
SELECT name, COALESCE(department_id::text, 'No Department') AS dept
FROM employees;
```

### Грабли #2: LIKE и производительность

`LIKE '%word%'` — полное сканирование таблицы, не использует B-tree индекс. Для поиска по тексту в PostgreSQL используй полнотекстовый поиск или расширение `pg_trgm`.

---

## 1.3 Агрегации и GROUP BY

```sql
-- Агрегатные функции
SELECT COUNT(*) FROM employees;                    -- Количество всех строк
SELECT COUNT(department_id) FROM employees;        -- Не считает NULL!
SELECT COUNT(DISTINCT department_id) FROM employees; -- Уникальные отделы
SELECT AVG(salary) FROM employees;
SELECT SUM(salary), MIN(salary), MAX(salary) FROM employees;

-- GROUP BY — группируем строки
SELECT department_id, COUNT(*) AS headcount, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id;

-- HAVING — фильтр ПОСЛЕ группировки (WHERE работает ДО)
SELECT department_id, COUNT(*) AS headcount
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 1;             -- Только отделы с больше чем 1 сотрудником

-- Частая ошибка: нельзя использовать алиас из SELECT в WHERE/HAVING
-- ❌ НЕПРАВИЛЬНО:
SELECT department_id, COUNT(*) AS cnt FROM employees HAVING cnt > 1;
-- ✅ ПРАВИЛЬНО:
SELECT department_id, COUNT(*) AS cnt FROM employees HAVING COUNT(*) > 1;
```

### Грабли #3: GROUP BY требует все не-агрегированные столбцы

```sql
-- ❌ ОШИБКА: name не в GROUP BY и не в агрегатной функции
SELECT department_id, name, COUNT(*) FROM employees GROUP BY department_id;

-- ✅ ПРАВИЛЬНО:
SELECT department_id, COUNT(*), STRING_AGG(name, ', ') AS names
FROM employees
GROUP BY department_id;
```

---

## 1.4 JOIN — объединение таблиц

Самая важная тема. 90% джунов путаются в JOIN-ах.

```
INNER JOIN  — только совпадающие строки из обеих таблиц
LEFT JOIN   — все строки из левой + совпадающие из правой (несовпадающие = NULL)
RIGHT JOIN  — всё из правой + совпадающие из левой (используется редко, лучше поменяй таблицы местами)
FULL JOIN   — всё из обеих, NULL там где нет совпадения
CROSS JOIN  — декартово произведение (каждая строка с каждой)
```

```sql
-- INNER JOIN — только сотрудники с отделом
SELECT e.name, d.name AS department
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;
-- Frank не попадёт — у него department_id = NULL

-- LEFT JOIN — все сотрудники, включая без отдела
SELECT e.name, d.name AS department
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;
-- Frank попадёт с department = NULL

-- LEFT JOIN для поиска "сирот" (записи без связанных данных)
SELECT e.name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
WHERE d.id IS NULL;   -- только те, у кого НЕТ отдела

-- FULL JOIN — все отделы и все сотрудники, даже без пары
SELECT e.name, d.name AS department
FROM employees e
FULL JOIN departments d ON e.department_id = d.id;

-- JOIN нескольких таблиц
SELECT e.name, d.name AS dept, p.title AS project, ep.role
FROM employees e
LEFT JOIN departments       d  ON e.department_id = d.id
LEFT JOIN employee_projects ep ON e.id = ep.employee_id
LEFT JOIN projects          p  ON ep.project_id = p.id;
```

### Грабли #4: JOIN на NULL всегда даёт NULL (NULL ≠ NULL)

```sql
-- Если соединяешь по полю, которое может быть NULL — будь осторожен
-- NULL = NULL → FALSE в SQL
-- Поэтому строки с NULL в ключе JOIN никогда не соединятся через INNER JOIN
```

### Задание на JOIN

Напиши запрос: «Показать имя каждого отдела и количество активных сотрудников в нём, включая отделы с нулём сотрудников, отсортировать по убыванию количества».

<details>
<summary>Решение</summary>

```sql
SELECT d.name, COUNT(e.id) AS active_count
FROM departments d
LEFT JOIN employees e ON d.id = e.department_id AND e.is_active = TRUE
GROUP BY d.id, d.name
ORDER BY active_count DESC;
-- Важно: условие e.is_active = TRUE — в ON, не в WHERE!
-- Если в WHERE — LEFT JOIN превратится в INNER JOIN
```
</details>

---

## 1.5 Подзапросы (Subqueries)

```sql
-- Подзапрос в WHERE
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Подзапрос в FROM (derived table)
SELECT dept_stats.department_id, dept_stats.avg_sal
FROM (
    SELECT department_id, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department_id
) AS dept_stats
WHERE dept_stats.avg_sal > 70000;

-- EXISTS — проверка наличия (часто быстрее IN для больших наборов)
SELECT name FROM employees e
WHERE EXISTS (
    SELECT 1 FROM employee_projects ep WHERE ep.employee_id = e.id
);

-- NOT EXISTS — кто не участвует ни в одном проекте
SELECT name FROM employees e
WHERE NOT EXISTS (
    SELECT 1 FROM employee_projects ep WHERE ep.employee_id = e.id
);

-- IN с подзапросом
SELECT name FROM employees
WHERE department_id IN (SELECT id FROM departments WHERE budget > 200000);
```

### Когда IN, а когда EXISTS?

- `IN` — если подзапрос возвращает маленький набор
- `EXISTS` — если подзапрос большой, останавливается при первом совпадении
- `EXISTS` не возвращает NULL-проблем, которые есть у `NOT IN`

```sql
-- ⚠️ Опасность NOT IN с NULL:
-- Если подзапрос вернёт хотя бы один NULL — NOT IN вернёт 0 строк!
SELECT name FROM employees
WHERE department_id NOT IN (SELECT id FROM departments WHERE id IS NULL);
-- Если в результате подзапроса будет NULL — весь запрос вернёт пусто!
-- Используй NOT EXISTS вместо NOT IN когда возможны NULL
```

---

# ЧАСТЬ 2: ПРОДВИНУТЫЙ SQL

## 2.1 CTE — Common Table Expressions (WITH)

CTE — это именованный подзапрос в начале запроса. Делает сложные запросы читаемыми.

```sql
-- Базовый CTE
WITH dept_stats AS (
    SELECT department_id,
           COUNT(*)    AS headcount,
           AVG(salary) AS avg_salary
    FROM employees
    WHERE is_active = TRUE
    GROUP BY department_id
)
SELECT d.name, ds.headcount, ds.avg_salary
FROM departments d
JOIN dept_stats ds ON d.id = ds.department_id
WHERE ds.avg_salary > 70000;

-- Несколько CTE через запятую
WITH
active_employees AS (
    SELECT * FROM employees WHERE is_active = TRUE
),
dept_budgets AS (
    SELECT id, name, budget / 12 AS monthly_budget FROM departments
)
SELECT ae.name, ae.salary, db.monthly_budget
FROM active_employees ae
JOIN dept_budgets db ON ae.department_id = db.id;

-- Рекурсивный CTE — для иерархических данных (дерево)
-- Представим, что у employees есть поле manager_id
WITH RECURSIVE hierarchy AS (
    -- Базовый случай: сотрудники без менеджера (топ)
    SELECT id, name, NULL::integer AS manager_id, 0 AS level
    FROM employees WHERE department_id = 1 AND id = 1

    UNION ALL

    -- Рекурсивная часть: подчинённые
    SELECT e.id, e.name, e.department_id, h.level + 1
    FROM employees e
    JOIN hierarchy h ON e.department_id = h.id
    WHERE h.level < 10  -- защита от бесконечных циклов
)
SELECT * FROM hierarchy;
```

### PostgreSQL 17: CTE и оптимизация

В PostgreSQL 12+ CTE по умолчанию НЕ являются «заборами оптимизации» — планировщик может заглядывать внутрь. Но если CTE используется несколько раз — можно зафиксировать результат:

```sql
-- MATERIALIZED — вычислить CTE один раз и закешировать
WITH expensive_calc AS MATERIALIZED (
    SELECT ... FROM huge_table WHERE complex_condition
)
SELECT * FROM expensive_calc
UNION ALL
SELECT * FROM expensive_calc WHERE ...;

-- NOT MATERIALIZED — разрешить планировщику оптимизировать
WITH simple_filter AS NOT MATERIALIZED (
    SELECT * FROM employees WHERE is_active = TRUE
)
SELECT * FROM simple_filter WHERE salary > 80000;
```

---

## 2.2 Оконные функции (Window Functions)

**Самая мощная фича SQL, которую джуны игнорируют.** Позволяют делать агрегации без потери строк.

```sql
-- Синтаксис
функция() OVER (
    PARTITION BY столбец    -- аналог GROUP BY, но строки сохраняются
    ORDER BY столбец        -- порядок внутри окна
    ROWS/RANGE BETWEEN ...  -- рамка окна
)
```

```sql
-- Ранжирование
SELECT
    name,
    department_id,
    salary,
    ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS row_num,
    RANK()       OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk,
    DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS dense_rnk
FROM employees;

-- Разница: ROW_NUMBER даёт уникальный номер всегда
--          RANK пропускает номера при одинаковых значениях (1,2,2,4)
--          DENSE_RANK не пропускает (1,2,2,3)

-- Агрегации в окне (без GROUP BY!)
SELECT
    name,
    salary,
    department_id,
    AVG(salary) OVER (PARTITION BY department_id)       AS dept_avg,
    salary - AVG(salary) OVER (PARTITION BY department_id) AS diff_from_avg,
    SUM(salary) OVER ()                                 AS total_payroll,
    salary / SUM(salary) OVER () * 100                 AS pct_of_total
FROM employees;

-- LAG и LEAD — доступ к соседним строкам
SELECT
    name,
    hired_at,
    LAG(hired_at,  1) OVER (ORDER BY hired_at) AS prev_hire_date,
    LEAD(hired_at, 1) OVER (ORDER BY hired_at) AS next_hire_date
FROM employees;

-- FIRST_VALUE / LAST_VALUE
SELECT
    name,
    department_id,
    salary,
    FIRST_VALUE(name) OVER (PARTITION BY department_id ORDER BY salary DESC) AS top_earner
FROM employees;

-- Нарастающий итог (cumulative sum)
SELECT
    name,
    hired_at,
    salary,
    SUM(salary) OVER (ORDER BY hired_at
                      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM employees;
```

### Практическое применение: найти N-ых сотрудников в каждом отделе

```sql
-- Топ-1 по зарплате в каждом отделе
WITH ranked AS (
    SELECT
        name, department_id, salary,
        ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rn
    FROM employees
    WHERE is_active = TRUE
)
SELECT name, department_id, salary
FROM ranked
WHERE rn = 1;
```

---

## 2.3 Манипуляция данными: INSERT, UPDATE, DELETE, UPSERT

```sql
-- INSERT
INSERT INTO departments (name, budget)
VALUES ('Legal', 150000);

-- INSERT нескольких строк
INSERT INTO employees (name, email, department_id, salary, hired_at)
VALUES
    ('Grace Lee',  'grace@co.com',  1, 90000, '2024-01-15'),
    ('Henry Kim',  'henry@co.com',  4, 80000, '2024-02-20');

-- INSERT ... SELECT (копирование данных)
INSERT INTO employees (name, email, department_id, salary, hired_at)
SELECT name || '_backup', 'backup_' || email, department_id, salary, CURRENT_DATE
FROM employees WHERE department_id = 1;

-- UPDATE
UPDATE employees SET salary = salary * 1.10 WHERE department_id = 1;

-- UPDATE с JOIN (PostgreSQL синтаксис)
UPDATE employees e
SET salary = e.salary * 1.05
FROM departments d
WHERE e.department_id = d.id AND d.name = 'Engineering';

-- UPDATE ... RETURNING (получить обновлённые строки обратно)
UPDATE employees
SET is_active = FALSE
WHERE hired_at < '2019-01-01'
RETURNING id, name, is_active;

-- DELETE
DELETE FROM employees WHERE is_active = FALSE;

-- DELETE с RETURNING
DELETE FROM employees
WHERE department_id IS NULL
RETURNING *;

-- UPSERT — INSERT или UPDATE если уже существует (ON CONFLICT)
INSERT INTO employees (id, name, email, salary, hired_at)
VALUES (1, 'Alice Updated', 'alice_new@co.com', 100000, '2020-03-15')
ON CONFLICT (id) DO UPDATE
    SET name   = EXCLUDED.name,
        email  = EXCLUDED.email,
        salary = EXCLUDED.salary;

-- ON CONFLICT DO NOTHING — просто игнорировать дубликат
INSERT INTO departments (name, budget)
VALUES ('Engineering', 0)
ON CONFLICT (name) DO NOTHING;
```

---

## 2.4 Транзакции

**Транзакция — это атомарная единица работы.** Либо всё выполнилось, либо ничего.

### ACID

- **A**tomicity — всё или ничего
- **C**onsistency — БД переходит из одного корректного состояния в другое
- **I**solation — транзакции не мешают друг другу
- **D**urability — после COMMIT данные сохранены навсегда

```sql
-- Базовый синтаксис
BEGIN;
    UPDATE employees SET salary = salary + 5000 WHERE id = 1;
    UPDATE departments SET budget = budget - 5000 WHERE id = 1;
COMMIT;

-- Откат при ошибке
BEGIN;
    UPDATE employees SET salary = -100 WHERE id = 1;  -- Вдруг это ошибка
    -- Что-то пошло не так...
ROLLBACK;  -- Всё возвращается назад

-- SAVEPOINT — частичный откат
BEGIN;
    INSERT INTO employees (...) VALUES (...);
    SAVEPOINT sp1;
    UPDATE employees SET salary = 0 WHERE id = 1;  -- Ошибка!
    ROLLBACK TO SAVEPOINT sp1;  -- Откат только до точки
    UPDATE employees SET salary = 90000 WHERE id = 1;  -- Правильный вариант
COMMIT;
```

### Уровни изоляции

| Уровень | Read Uncommitted | Read Committed | Repeatable Read | Serializable |
|---------|:-:|:-:|:-:|:-:|
| Dirty read | ✅ возможен | ❌ | ❌ | ❌ |
| Non-repeatable read | ✅ | ✅ возможен | ❌ | ❌ |
| Phantom read | ✅ | ✅ | ✅ | ❌ |
| Аномалия сериализации | ✅ | ✅ | ✅ | ❌ |

**PostgreSQL по умолчанию**: READ COMMITTED — каждый оператор видит только закоммиченные данные на момент его выполнения.

```sql
-- Изменить уровень изоляции для транзакции
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
    SELECT ... ;
    SELECT ... ;  -- увидит те же данные что и первый SELECT
COMMIT;

-- Serializable — самый строгий, PostgreSQL реализует через SSI (Serializable Snapshot Isolation)
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
    -- ...
COMMIT;
```

### MVCC — Multi-Version Concurrency Control

PostgreSQL не блокирует читателей при записи и наоборот. Вместо этого хранит несколько версий строк. Это называется MVCC.

- При UPDATE старая версия строки не удаляется сразу — помечается как «мёртвая»
- VACUUM убирает мёртвые версии и освобождает место
- Поэтому VACUUM важен: если не запускать — таблицы распухают (table bloat)

```sql
-- Посмотреть активность автовакуума
SELECT schemaname, tablename, last_autovacuum, last_autoanalyze, n_dead_tup
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

---

# ЧАСТЬ 3: POSTGRESQL СПЕЦИФИКА

## 3.1 Типы данных PostgreSQL

PostgreSQL богаче стандарта SQL. Знай эти типы:

```sql
-- Числа
SMALLINT, INTEGER, BIGINT               -- целые числа
NUMERIC(precision, scale)               -- точные (деньги!)
REAL, DOUBLE PRECISION                  -- с плавающей точкой (не для денег!)
SERIAL, BIGSERIAL                       -- автоинкремент (старый стиль)
GENERATED ALWAYS AS IDENTITY            -- новый стандартный автоинкремент

-- Строки
VARCHAR(n), CHAR(n), TEXT               -- TEXT в Postgres — без лимита, эффективен
CITEXT                                  -- case-insensitive text (расширение)

-- Дата и время
DATE                                    -- только дата
TIME                                    -- только время
TIMESTAMP                               -- без временной зоны (опасно!)
TIMESTAMPTZ                             -- с временной зоной (используй это!)
INTERVAL                                -- промежуток времени

-- Специфика PostgreSQL
BOOLEAN                                 -- true/false/null
UUID                                    -- gen_random_uuid() в PG 13+
JSONB                                   -- JSON с индексами (используй, не JSON)
JSON                                    -- просто текст с валидацией (редко нужен)
ARRAY                                   -- массивы любого типа
INET, CIDR                              -- IP-адреса
TSVECTOR                                -- для полнотекстового поиска
```

### Использование TIMESTAMPTZ вместо TIMESTAMP

```sql
-- ❌ ПРОБЛЕМА: TIMESTAMP хранит без timezone
-- Если сервер в UTC, клиент в Москве — получишь несоответствие
CREATE TABLE events_bad (
    created_at TIMESTAMP DEFAULT NOW()
);

-- ✅ ПРАВИЛЬНО: TIMESTAMPTZ хранит в UTC, показывает в timezone сессии
CREATE TABLE events_good (
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Работа с датами
SELECT NOW();                                    -- текущее время с tz
SELECT CURRENT_DATE;                             -- только дата
SELECT NOW() AT TIME ZONE 'Europe/Moscow';       -- конвертация
SELECT AGE(NOW(), '1990-01-01'::date);           -- разница в years/months/days
SELECT EXTRACT(YEAR FROM NOW());                 -- извлечь часть даты
SELECT DATE_TRUNC('month', NOW());               -- начало текущего месяца
SELECT NOW() + INTERVAL '7 days';               -- через неделю
SELECT NOW() - INTERVAL '1 month 2 days';       -- вычесть период
```

---

## 3.2 JSONB — JSON в PostgreSQL

PostgreSQL — мощная альтернатива документным БД для JSON-данных.

```sql
-- Создание таблицы с JSONB
CREATE TABLE products (
    id      BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name    TEXT NOT NULL,
    attrs   JSONB NOT NULL DEFAULT '{}'
);

INSERT INTO products (name, attrs) VALUES
    ('Laptop Pro', '{"brand": "Apple", "specs": {"ram": 16, "cpu": "M3"}, "tags": ["laptop","pro"]}'),
    ('Phone X',    '{"brand": "Samsung", "specs": {"ram": 8, "cpu": "Snapdragon"}, "tags": ["phone"]}'),
    ('Tablet Z',   '{"brand": "Apple", "specs": {"ram": 12, "cpu": "A17"}, "tags": ["tablet","apple"]}');

-- Доступ к полям JSONB
SELECT attrs -> 'brand' AS brand FROM products;              -- возвращает JSON (с кавычками)
SELECT attrs ->> 'brand' AS brand FROM products;             -- возвращает текст (без кавычек)
SELECT attrs -> 'specs' -> 'ram' AS ram FROM products;       -- вложенный объект
SELECT attrs -> 'specs' ->> 'ram' AS ram FROM products;      -- значение как текст
SELECT attrs #> '{specs, ram}' AS ram FROM products;         -- путь через массив ключей
SELECT attrs #>> '{specs, ram}' AS ram FROM products;        -- то же, как текст

-- Фильтрация по JSONB
SELECT * FROM products WHERE attrs ->> 'brand' = 'Apple';
SELECT * FROM products WHERE attrs -> 'specs' ->> 'ram' = '16';
SELECT * FROM products WHERE (attrs -> 'specs' ->> 'ram')::int > 10;
SELECT * FROM products WHERE attrs @> '{"brand": "Apple"}';   -- содержит (GIN индекс!)
SELECT * FROM products WHERE 'laptop' = ANY(ARRAY(SELECT jsonb_array_elements_text(attrs->'tags')));

-- Модификация JSONB
UPDATE products SET attrs = attrs || '{"price": 999}' WHERE id = 1;   -- добавить/обновить ключ
UPDATE products SET attrs = attrs - 'price' WHERE id = 1;             -- удалить ключ
UPDATE products SET attrs = jsonb_set(attrs, '{specs,ram}', '32') WHERE id = 1;  -- обновить вложенный

-- PostgreSQL 17: JSON_TABLE (новинка!)
-- Преобразует JSON-массив в строки таблицы
SELECT p.name, jt.*
FROM products p,
JSON_TABLE(
    p.attrs -> 'tags', '$[*]'
    COLUMNS (tag TEXT PATH '$')
) AS jt;

-- GIN индекс для быстрого поиска в JSONB
CREATE INDEX idx_products_attrs ON products USING GIN (attrs);
-- Теперь @> работает быстро даже на миллионах строк
```

---

## 3.3 Индексы

**Индекс — это отдельная структура данных, которая ускоряет поиск строк.** Платим за это местом на диске и замедлением INSERT/UPDATE/DELETE.

### Типы индексов в PostgreSQL

```sql
-- B-TREE — основной, для сравнений (=, <, >, BETWEEN, LIKE 'prefix%')
CREATE INDEX idx_employees_salary ON employees (salary);
CREATE INDEX idx_employees_hired ON employees (hired_at DESC);

-- Составной индекс — порядок столбцов ВАЖЕН
-- Запросы по (department_id) или (department_id, salary) используют индекс
-- Запрос только по salary — НЕТ
CREATE INDEX idx_emp_dept_salary ON employees (department_id, salary);

-- Частичный индекс — только для подмножества строк (маленький, быстрый)
CREATE INDEX idx_active_employees ON employees (department_id)
WHERE is_active = TRUE;
-- Полезен когда 95% запросов только по активным сотрудникам

-- Уникальный индекс
CREATE UNIQUE INDEX idx_unique_email ON employees (email);

-- Функциональный индекс — индекс по выражению
CREATE INDEX idx_lower_email ON employees (LOWER(email));
-- Теперь работает: WHERE LOWER(email) = 'alice@co.com'

-- GIN — для JSONB, массивов, полнотекстового поиска
CREATE INDEX idx_products_attrs_gin ON products USING GIN (attrs);
CREATE INDEX idx_employees_search ON employees USING GIN (to_tsvector('english', name));

-- BRIN — для очень больших таблиц с физически упорядоченными данными
-- (например, таблица логов, куда пишут только в конец)
CREATE INDEX idx_logs_created ON logs USING BRIN (created_at);
-- Занимает в 1000 раз меньше места чем B-tree, но медленнее

-- GiST — геометрия, интервалы, полнотекстовый поиск
CREATE INDEX idx_schedule_dates ON schedule USING GiST (daterange(starts_at, ends_at));
```

### Когда индексы НЕ работают

```sql
-- 1. Нет индекса по столбцу в WHERE
-- 2. LIKE с маской в начале
SELECT * FROM employees WHERE email LIKE '%gmail.com';  -- не использует B-tree

-- 3. Функция над индексированным столбцом
SELECT * FROM employees WHERE UPPER(name) = 'ALICE';    -- нет funcional index

-- 4. Столбец преобразуется в WHERE
SELECT * FROM employees WHERE salary::text = '85000';   -- приводим к другому типу

-- 5. Слишком низкая селективность (мало уникальных значений)
-- Индекс по is_active (2 значения) обычно бесполезен

-- 6. Маленькие таблицы — seq scan быстрее
```

### Обслуживание индексов

```sql
-- Посмотреть все индексы таблицы
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'employees';

-- Статистика использования индексов
SELECT schemaname, tablename, indexname, idx_scan, idx_tup_read
FROM pg_stat_user_indexes
WHERE tablename = 'employees';

-- Неиспользуемые индексы (кандидаты на удаление)
SELECT * FROM pg_stat_user_indexes WHERE idx_scan = 0;

-- Пересобрать индекс без блокировки (PostgreSQL 12+)
REINDEX INDEX CONCURRENTLY idx_employees_salary;
```

---

## 3.4 EXPLAIN ANALYZE — понимание планов запросов

**Это must-know для любого разработчика, работающего с PostgreSQL.**

```sql
-- EXPLAIN — показывает план без выполнения
EXPLAIN SELECT * FROM employees WHERE salary > 80000;

-- EXPLAIN ANALYZE — выполняет запрос и показывает реальные метрики
EXPLAIN ANALYZE SELECT * FROM employees WHERE salary > 80000;

-- Полная версия с буферами (для продакшена)
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT e.name, d.name
FROM employees e
JOIN departments d ON e.department_id = d.id
WHERE e.salary > 80000;
```

### Как читать план

```
Seq Scan on employees  (cost=0.00..1.06 rows=1 width=164)
                            ^      ^     ^       ^
                            |      |     |       ширина строки в байтах
                            |      |     ожидаемое кол-во строк
                            |      общая стоимость
                            стоимость первой строки

Hash Join  (cost=...) (actual time=0.123..0.456 rows=5 loops=1)
                                    ^           ^     ^
                                    реальное время в мс
                                                реальные строки
                                                      кол-во повторений
```

**Типы сканирований (от быстрого к медленному при правильных условиях):**

| Тип | Когда используется |
|-----|-------------------|
| `Index Scan` | Индекс есть, мало строк → хорошо |
| `Index Only Scan` | Все нужные данные в индексе → отлично |
| `Bitmap Index Scan` | Много строк по индексу → ок |
| `Seq Scan` | Нет индекса или таблица маленькая → может быть нормально |

**Красные флаги в плане:**

```sql
-- 1. rows= сильно расходится с actual rows — устаревшая статистика
--    Решение: ANALYZE employees;

-- 2. Seq Scan на большой таблице в WHERE — нет нужного индекса

-- 3. Nested Loop с большим количеством rows во внутреннем узле

-- 4. Sort без Index Scan — нет индекса для ORDER BY
```

```sql
-- Принудительно обновить статистику
ANALYZE employees;
ANALYZE;  -- все таблицы

-- Посмотреть оценочную точность планировщика
EXPLAIN ANALYZE
SELECT * FROM employees WHERE department_id = 1;
-- Смотри: rows=X в EXPLAIN vs actual rows=Y в ANALYZE
-- Если X сильно не равно Y — статистика плохая
```

---

## 3.5 Схемы, роли и безопасность

```sql
-- СХЕМЫ (namespaces для таблиц)
CREATE SCHEMA analytics;
CREATE TABLE analytics.reports (...);
SELECT * FROM analytics.reports;

-- Путь поиска (search_path)
SET search_path = analytics, public;
SELECT * FROM reports;  -- теперь ищет в analytics.reports

-- РОЛИ (в PostgreSQL роль = пользователь + группа)
CREATE ROLE readonly_user LOGIN PASSWORD 'secret';
CREATE ROLE app_user LOGIN PASSWORD 'apppass';
CREATE ROLE developers;

-- Права
GRANT CONNECT ON DATABASE mydb TO readonly_user;
GRANT USAGE ON SCHEMA public TO readonly_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;

-- Row Level Security (RLS) — контроль доступа на уровне строк
ALTER TABLE employees ENABLE ROW LEVEL SECURITY;

CREATE POLICY emp_isolation ON employees
    USING (department_id = current_setting('app.current_dept_id')::int);

-- Теперь каждый пользователь видит только строки своего отдела
SET app.current_dept_id = 1;
SELECT * FROM employees;  -- только Engineering
```

---

## 3.6 Партиционирование таблиц

Для очень больших таблиц (сотни миллионов строк). Физически делит таблицу на части.

```sql
-- Партиционирование по диапазону (например, логи по месяцам)
CREATE TABLE logs (
    id         BIGINT GENERATED ALWAYS AS IDENTITY,
    message    TEXT,
    level      TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

-- Создаём партиции
CREATE TABLE logs_2024_01 PARTITION OF logs
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE logs_2024_02 PARTITION OF logs
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
-- ... и т.д.

-- Индексы создаются на партиции, но через родительскую таблицу:
CREATE INDEX ON logs (created_at);  -- создаётся на всех партициях

-- Удалить целый месяц мгновенно (не DELETE, который медленный!)
DROP TABLE logs_2024_01;
-- или "отсоединить" без удаления:
ALTER TABLE logs DETACH PARTITION logs_2024_01;

-- Партиционирование по списку (например, по региону)
CREATE TABLE orders (
    id     BIGINT,
    region TEXT,
    amount NUMERIC
) PARTITION BY LIST (region);

CREATE TABLE orders_eu PARTITION OF orders FOR VALUES IN ('DE', 'FR', 'UK');
CREATE TABLE orders_us PARTITION OF orders FOR VALUES IN ('US', 'CA');

-- Партиционирование по хэшу (равномерное распределение)
CREATE TABLE events (
    id   BIGINT,
    data JSONB
) PARTITION BY HASH (id);

CREATE TABLE events_p0 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE events_p1 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE events_p2 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE events_p3 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 3);
```

---

## 3.7 Полезные PostgreSQL-специфичные функции

```sql
-- Генерация серий данных (очень полезно для тестов)
SELECT generate_series(1, 10) AS n;
SELECT generate_series(
    '2024-01-01'::date,
    '2024-12-01'::date,
    '1 month'::interval
) AS month;

-- STRING_AGG — агрегация строк
SELECT department_id, STRING_AGG(name, ', ' ORDER BY name) AS members
FROM employees GROUP BY department_id;

-- ARRAY_AGG — агрегация в массив
SELECT department_id, ARRAY_AGG(name ORDER BY salary DESC) AS names
FROM employees GROUP BY department_id;

-- UNNEST — разворачивание массива в строки
SELECT UNNEST(ARRAY['a', 'b', 'c']) AS element;

-- LATERAL JOIN — подзапрос со ссылкой на внешнюю таблицу
SELECT e.name, top_project.title
FROM employees e
LEFT JOIN LATERAL (
    SELECT p.title
    FROM employee_projects ep
    JOIN projects p ON ep.project_id = p.id
    WHERE ep.employee_id = e.id
    ORDER BY p.starts_at DESC
    LIMIT 1
) AS top_project ON TRUE;

-- FILTER — условный агрегат
SELECT
    COUNT(*) AS total,
    COUNT(*) FILTER (WHERE is_active = TRUE)     AS active,
    COUNT(*) FILTER (WHERE department_id = 1)    AS in_engineering,
    AVG(salary) FILTER (WHERE department_id = 1) AS eng_avg_salary
FROM employees;

-- DISTINCT ON — первая строка в группе (PostgreSQL-специфика)
SELECT DISTINCT ON (department_id)
    department_id, name, salary
FROM employees
ORDER BY department_id, salary DESC;
-- Для каждого отдела — сотрудник с максимальной зарплатой

-- Полнотекстовый поиск
SELECT name FROM employees
WHERE to_tsvector('english', name) @@ to_tsquery('english', 'alice');

-- Более продвинуто:
SELECT name, ts_rank(to_tsvector('english', name), query) AS rank
FROM employees, to_tsquery('english', 'alice | bob') query
WHERE to_tsvector('english', name) @@ query
ORDER BY rank DESC;
```

---

## 3.8 MERGE (PostgreSQL 15+)

```sql
-- MERGE — условные INSERT/UPDATE/DELETE в одном операторе
MERGE INTO employees AS target
USING (
    VALUES
        ('alice@co.com', 105000),
        ('newperson@co.com', 75000)
) AS source (email, salary)
ON target.email = source.email
WHEN MATCHED THEN
    UPDATE SET salary = source.salary
WHEN NOT MATCHED THEN
    INSERT (name, email, salary, hired_at)
    VALUES ('Unknown', source.email, source.salary, CURRENT_DATE)
WHEN NOT MATCHED BY SOURCE THEN
    DELETE;  -- PostgreSQL 17+: можно удалять строки которых нет в source
```

---

# ЧАСТЬ 4: ПРОДАКШЕН-ПРАКТИКИ

## 4.1 Миграции схемы

В продакшене никогда не меняешь схему вручную. Только через миграции.

```sql
-- Безопасные операции (не блокируют таблицу):
ALTER TABLE employees ADD COLUMN middle_name TEXT;         -- добавить столбец
ALTER TABLE employees ADD COLUMN score INT DEFAULT 0;      -- с дефолтом (PostgreSQL 11+)
CREATE INDEX CONCURRENTLY idx_new ON employees (salary);   -- создать индекс
DROP INDEX CONCURRENTLY idx_old;                           -- удалить индекс

-- ОПАСНЫЕ операции (блокируют таблицу!):
ALTER TABLE employees ADD COLUMN score INT NOT NULL;       -- без дефолта = блокировка
ALTER TABLE employees ALTER COLUMN salary TYPE BIGINT;     -- изменение типа
ALTER TABLE employees SET NOT NULL;                        -- установить NOT NULL
ADD CONSTRAINT fk_...;                                     -- добавить FK

-- Безопасный способ добавить NOT NULL столбец в большую таблицу:
-- 1. Добавить с DEFAULT (быстро, PostgreSQL 11+)
ALTER TABLE employees ADD COLUMN score INT NOT NULL DEFAULT 0;
-- 2. Или если нельзя дефолт:
ALTER TABLE employees ADD COLUMN score INT;               -- шаг 1: без NOT NULL
UPDATE employees SET score = 0;                           -- шаг 2: заполнить
ALTER TABLE employees ALTER COLUMN score SET NOT NULL;    -- шаг 3: поставить NOT NULL

-- Добавить FK без блокировки:
ALTER TABLE employees ADD CONSTRAINT fk_dept
    FOREIGN KEY (department_id) REFERENCES departments(id)
    NOT VALID;           -- создаёт без проверки существующих строк
ALTER TABLE employees VALIDATE CONSTRAINT fk_dept;  -- проверяет, но с ShareUpdateExclusiveLock
```

---

## 4.2 Мониторинг и диагностика

```sql
-- Активные запросы прямо сейчас
SELECT pid, now() - pg_stat_activity.query_start AS duration,
       query, state
FROM pg_stat_activity
WHERE (now() - pg_stat_activity.query_start) > interval '5 seconds'
  AND state = 'active';

-- Убить зависший запрос
SELECT pg_cancel_backend(pid);   -- мягко (отправляет SIGINT)
SELECT pg_terminate_backend(pid); -- жёстко (SIGTERM)

-- Блокировки
SELECT
    blocked.pid,
    blocked.query AS blocked_query,
    blocking.pid AS blocking_pid,
    blocking.query AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
    ON blocking.pid = ANY(pg_blocking_pids(blocked.pid))
WHERE cardinality(pg_blocking_pids(blocked.pid)) > 0;

-- Размер таблиц
SELECT
    tablename,
    pg_size_pretty(pg_total_relation_size(tablename::text)) AS total_size,
    pg_size_pretty(pg_relation_size(tablename::text)) AS table_size,
    pg_size_pretty(pg_total_relation_size(tablename::text)
                   - pg_relation_size(tablename::text)) AS index_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(tablename::text) DESC;

-- Медленные запросы (нужно расширение pg_stat_statements)
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;

-- Статистика по таблицам: раздутость, vacuum
SELECT relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 2) AS dead_pct,
       last_vacuum, last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

---

## 4.3 Параметризованные запросы — НИКОГДА не делай строковую конкатенацию

```python
# ❌ КАТЕГОРИЧЕСКИ ЗАПРЕЩЕНО — SQL инъекция!
user_input = "1; DROP TABLE employees; --"
query = f"SELECT * FROM employees WHERE id = {user_input}"

# ✅ ПРАВИЛЬНО — параметризованный запрос (psycopg3)
import psycopg

with psycopg.connect("host=localhost dbname=mydb user=postgres password=pass") as conn:
    with conn.cursor() as cur:
        # Параметры через %s или $1 в зависимости от драйвера
        cur.execute("SELECT * FROM employees WHERE id = %s", (user_id,))
        result = cur.fetchall()

        # Несколько параметров
        cur.execute(
            "SELECT * FROM employees WHERE department_id = %s AND salary > %s",
            (dept_id, min_salary)
        )

        # executemany — пакетная вставка
        employees = [(name1, email1, salary1), (name2, email2, salary2)]
        cur.executemany(
            "INSERT INTO employees (name, email, salary, hired_at) VALUES (%s, %s, %s, NOW())",
            employees
        )
```

---

## 4.4 Connection Pooling

В продакшене никогда не подключай приложение напрямую к PostgreSQL — используй пулер.

```
Приложение → PgBouncer → PostgreSQL

Почему: PostgreSQL создаёт отдельный процесс на каждое соединение.
100 соединений = 100 процессов = ~50MB RAM каждый = 5GB только на соединения.
PgBouncer переиспользует соединения.
```

```ini
# Пример конфига PgBouncer (pgbouncer.ini)
[databases]
mydb = host=localhost port=5432 dbname=mydb

[pgbouncer]
pool_mode = transaction       # transaction / session / statement
max_client_conn = 1000        # максимум клиентов
default_pool_size = 20        # соединений к PostgreSQL
```

---

# ЧАСТЬ 5: ПЛАН ЗАДАЧ ДЛЯ ПРАКТИКИ

## 🏋️ Уровень 1 — База (pgexercises.com)

pgexercises.com — упражнения именно на PostgreSQL с моментальной проверкой.

| Раздел | Что тренируем | Сколько задач |
|--------|---------------|:---:|
| Basic | SELECT, WHERE, DISTINCT, ORDER | 13 |
| Joins | INNER/LEFT/FULL JOIN | 13 |
| Aggregates | GROUP BY, HAVING, COUNT/SUM/AVG | 14 |
| Date | Работа с датами, EXTRACT, AGE | 5 |
| String | STRING функции | 9 |
| Recursive | Рекурсивные CTE | 5 |

**Обязательно пройти все 59 задач.** Это займёт 3-5 дней.

## 🏋️ Уровень 2 — Оконные функции (mode.com/sql-tutorial)

Раздел "Advanced SQL" на mode.com. Особенно:
- Window Functions (все задачи)
- Performance Tuning (концептуально)

Плюс: задачи на LeetCode Database (бесплатные):
- **Easy:** 175, 176, 183, 184, 196, 197
- **Medium:** 177, 178, 180, 181, 182, 185

## 🏋️ Уровень 3 — PostgreSQL-специфика (самостоятельно)

Создай локальную базу и выполни следующие упражнения:

### Упражнение A: Индексы и EXPLAIN

```sql
-- 1. Создай таблицу с 1 миллионом строк
INSERT INTO employees (name, email, department_id, salary, hired_at)
SELECT
    'Employee ' || i,
    'emp' || i || '@co.com',
    (RANDOM() * 3 + 1)::int,
    (50000 + RANDOM() * 100000)::numeric(10,2),
    '2015-01-01'::date + (RANDOM() * 3000)::int
FROM generate_series(1, 1000000) AS i;

-- 2. Запусти EXPLAIN ANALYZE на поиск без индекса:
EXPLAIN ANALYZE SELECT * FROM employees WHERE salary BETWEEN 70000 AND 80000;
-- Запомни время

-- 3. Создай индекс
CREATE INDEX idx_salary ON employees(salary);

-- 4. Повтори запрос, сравни время
EXPLAIN ANALYZE SELECT * FROM employees WHERE salary BETWEEN 70000 AND 80000;

-- 5. Проверь: использует ли планировщик индекс?
-- 6. Попробуй запрос который НЕ будет использовать индекс и объясни почему
```

### Упражнение B: Транзакции и изоляция

```sql
-- Открой два psql соединения и выполни в них одновременно:

-- Соединение 1:
BEGIN;
UPDATE employees SET salary = 999999 WHERE id = 1;
-- НЕ делай COMMIT — просто жди

-- Соединение 2:
SELECT salary FROM employees WHERE id = 1;
-- Что видит второе соединение? Почему?
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT salary FROM employees WHERE id = 1;

-- Теперь в соединении 1: COMMIT;
-- Снова в соединении 2: SELECT salary FROM employees WHERE id = 1;
-- Что изменилось?
```

### Упражнение C: Оконные функции

Напиши запросы:
1. Для каждого сотрудника: его зарплата, средняя зарплата в отделе, отклонение от средней в %
2. Ранжирование сотрудников по зарплате внутри отдела (1 = самый высокооплачиваемый)
3. Для каждого сотрудника — его зарплата и зарплата предыдущего нанятого сотрудника
4. Нарастающий итог зарплатного фонда по дате найма

### Упражнение D: JSONB

```sql
-- Создай таблицу пользователей с JSONB профилем
CREATE TABLE users (
    id       BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username TEXT UNIQUE NOT NULL,
    profile  JSONB NOT NULL DEFAULT '{}'
);

-- Вставь 5 пользователей с разными профилями
-- profile должен содержать: age, city, skills (массив), settings (объект)

-- Напиши запросы:
-- 1. Все пользователи из города "Moscow"
-- 2. Пользователи, у которых в skills есть "python"
-- 3. Средний возраст по городам
-- 4. Обновить settings.theme = "dark" для всех пользователей из Moscow
```

---

# БЫСТРАЯ ШПАРГАЛКА

```sql
-- NULL
IS NULL / IS NOT NULL
COALESCE(val, default)
NULLIF(val, other)       -- возвращает NULL если val = other

-- Строки
LENGTH(str), LOWER(str), UPPER(str), TRIM(str)
SUBSTRING(str, start, len)
CONCAT(a, b) или a || b
REPLACE(str, from, to)
SPLIT_PART(str, delim, n)
REGEXP_REPLACE(str, pattern, replacement)

-- Числа
ROUND(n, decimals), CEIL(n), FLOOR(n), ABS(n)
MOD(a, b), POWER(base, exp), SQRT(n)
RANDOM()  -- 0.0 до 1.0

-- Даты
NOW(), CURRENT_DATE, CURRENT_TIME
EXTRACT(YEAR|MONTH|DAY|HOUR|... FROM timestamp)
DATE_TRUNC('month'|'year'|..., timestamp)
AGE(timestamp1, timestamp2)
timestamp + INTERVAL '1 day'

-- Условная логика
CASE WHEN cond THEN val ELSE other END
CASE col WHEN val1 THEN r1 WHEN val2 THEN r2 END

-- Работа с множествами
UNION (убирает дубли), UNION ALL (оставляет)
INTERSECT (пересечение)
EXCEPT (разница — строки из первого без второго)
```

---

# ФИНАЛЬНЫЙ ЧЕКЛИСТ ДЖУНА

Ты готов к продакшену, когда умеешь:

- [ ] Писать сложные SELECT с несколькими JOIN без подглядывания
- [ ] Объяснять разницу между WHERE и HAVING
- [ ] Написать запрос с оконной функцией (ROW_NUMBER, LAG, SUM OVER)
- [ ] Понимать вывод EXPLAIN ANALYZE и находить проблемы
- [ ] Создавать правильные индексы под конкретные запросы
- [ ] Понимать что такое MVCC и зачем VACUUM
- [ ] Писать транзакции и знать уровни изоляции
- [ ] Использовать JSONB для хранения и поиска
- [ ] Никогда не конкатенировать строки в SQL-запросах
- [ ] Делать миграции безопасно (без блокировок)
- [ ] Использовать CTE для читаемости сложных запросов

---

> **Напоследок от тех лида:** Не старайся выучить всё сразу.  
> 80% времени ты будешь писать SELECT, JOIN и GROUP BY.  
> Выучи их до автоматизма. Остальное — по мере необходимости.  
> И всегда запускай EXPLAIN ANALYZE перед тем как сказать "этот запрос медленный".
