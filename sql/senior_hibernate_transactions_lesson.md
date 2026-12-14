# Транзакции, кеши Hibernate и конкурентность
## Урок уровня Senior | Spring Boot 3.x · Hibernate 6 · Jakarta EE

> Это не справочник аннотаций — это объяснение того, **что происходит внутри**.
> Именно это отличает сеньора от мидла: не знание API, а понимание механики.

---

# ЧАСТЬ 1: ЖИЗНЕННЫЙ ЦИКЛ ENTITY В HIBERNATE

Прежде чем говорить о транзакциях — нужно понять **четыре состояния**, в которых живёт сущность.

```
                     new Entity()
                          │
                          ▼
                    ┌──────────┐
                    │ TRANSIENT │   ← объект создан, Hibernate про него не знает
                    └──────────┘
                          │ persist() / save()
                          ▼
                    ┌──────────┐
           ──────── │ MANAGED  │ ────────
          │         │ (Persistent)│        │
          │         └──────────┘         │
          │               │               │
          │ detach()      │ commit()       │ evict() / close session
          │ close()       ▼               ▼
          │          SQL отправляется  ┌──────────┐
          │          в БД              │ DETACHED │
          │                            └──────────┘
          │                                  │ merge()
          ▼                                  ▼
     ┌──────────┐                      ┌──────────┐
     │ DETACHED │──── merge() ────────►│ MANAGED  │
     └──────────┘                      └──────────┘
          │
          │ delete() / remove()
          ▼
     ┌──────────┐
     │ REMOVED  │   ← помечен к удалению, DELETE при commit
     └──────────┘
```

## Что значит каждое состояние

### TRANSIENT — «ещё не знаем»
```java
Employee e = new Employee();    // TRANSIENT
e.setName("Alice");
e.setSalary(new BigDecimal("95000"));
// Hibernate не отслеживает этот объект
// Никаких SQL не будет пока не вызовешь persist()
```

### MANAGED — «под наблюдением» (самое важное состояние)
```java
@Transactional
public void example() {
    Employee e = repository.findById(1L).get();  // MANAGED
    // С этого момента Hibernate отслеживает КАЖДОЕ изменение полей

    e.setName("Bob");  // просто меняем поле
    // НЕ нужно вызывать save() — это ошибка новичков!
    // Hibernate при commit() сам сделает: UPDATE employees SET name='Bob' WHERE id=1

    // Это называется DIRTY CHECKING — проверка изменений
}   // ← здесь commit, Hibernate сравнивает текущее состояние со снимком при загрузке
```

### DETACHED — «отсоединён»
```java
Employee e = repository.findById(1L).get();  // в транзакции — MANAGED
// транзакция закрылась → объект стал DETACHED

e.setName("Alice Updated");   // изменение есть, но Hibernate не видит
// Если попытаться получить lazy-поле → LazyInitializationException

// Вернуть в managed состояние:
Employee reattached = repository.save(e);  // merge() под капотом
// Hibernate сделает SELECT + UPDATE
```

### REMOVED — «помечен к удалению»
```java
@Transactional
public void deleteEmployee(Long id) {
    Employee e = repository.findById(id).get();  // MANAGED
    repository.delete(e);       // REMOVED — но DELETE ещё не отправлен!
    // Можно ещё отменить: entityManager.persist(e)  → обратно в MANAGED

    // При commit → DELETE FROM employees WHERE id = 1
}
```

---

## Dirty Checking — как Hibernate знает что изменилось

**Вопрос на интервью:** *«Почему не нужно вызывать save() для изменения managed entity?»*

При загрузке entity Hibernate создаёт **snapshot** — копию всех полей в памяти (в persistence context / first-level cache).

При commit или flush — сравнивает текущее состояние объекта со snapshot для каждого managed entity. Если что-то изменилось → генерирует и выполняет SQL.

```java
// Что происходит под капотом при commit:
// 1. Hibernate берёт все managed entities
// 2. Для каждой сравнивает поля с snapshot
// 3. Если разные → генерирует UPDATE со ВСЕМИ полями (по умолчанию)
//    или только с изменёнными (с @DynamicUpdate)

@Entity
@DynamicUpdate   // UPDATE только изменившихся полей (экономит трафик, особенно для wide tables)
public class Employee { ... }
```

Стоимость dirty checking — O(N×F), где N — количество managed entities, F — количество полей. При большом количестве объектов в сессии это может быть заметно.

### Flush modes

```java
// FlushModeType.AUTO (дефолт) — flush перед каждым запросом и перед commit
// FlushModeType.COMMIT — только перед commit
// FlushModeType.ALWAYS — перед каждым запросом (даже readonly)
// FlushModeType.MANUAL — только явно: entityManager.flush()

// Пример: отключить auto-flush для read-only операций
entityManager.setFlushMode(FlushModeType.COMMIT);
// Это немного ускоряет read-heavy сценарии

// Ручной flush
entityManager.flush();   // отправить SQL в БД не закрывая транзакцию
entityManager.clear();   // очистить persistence context (evict все entities)
```

---

# ЧАСТЬ 2: ТРАНЗАКЦИИ — ГЛУБОКОЕ ПОГРУЖЕНИЕ

## Как работает @Transactional под капотом

`@Transactional` — это AOP-прокси. Spring создаёт обёртку вокруг твоего бина.

```
Вызов метода service.createOrder(...)
           │
           ▼
    ┌─────────────────────────────────┐
    │   Spring AOP Proxy              │
    │                                 │
    │   1. Проверить: есть ли         │
    │      активная транзакция?       │
    │   2. Нет → открыть новую:       │
    │      connection.setAutoCommit(false)
    │   3. Вызвать реальный метод     │
    │   4. Успех → COMMIT             │
    │   5. RuntimeException → ROLLBACK│
    └─────────────────────────────────┘
           │
           ▼
    реальный метод createOrder(...)
```

**Ключевое следствие:** `@Transactional` работает только при вызове через прокси.

```java
@Service
public class OrderService {

    // ❌ САМОВЫЗОВ — обходит прокси, @Transactional игнорируется
    public void processAll() {
        this.processOne();   // вызов через this = прямой вызов = без прокси
    }

    @Transactional
    public void processOne() { ... }

    // ✅ Решение 1: вынести в другой бин
    // ✅ Решение 2: inject self
    // ✅ Решение 3: @Transactional на processAll тоже
}
```

## Propagation — семь режимов с реальными примерами

```java
// REQUIRED (дефолт) — присоединяется к существующей транзакции, создаёт если нет
@Transactional(propagation = Propagation.REQUIRED)
// T1 существует → участвует в T1
// T1 нет → создаёт T2
// Rollback ВНУТРЕННЕГО метода откатывает ВСЮ транзакцию (важно!)

// REQUIRES_NEW — всегда создаёт новую, текущую приостанавливает
@Transactional(propagation = Propagation.REQUIRES_NEW)
// Когда нужно: аудит-логи, уведомления — должны сохраниться даже при rollback основного
// Реальный пример:
@Service
public class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void log(String action) {
        // Эта транзакция независима
        // Если основная транзакция откатится — лог всё равно сохранится
        auditRepository.save(new AuditLog(action));
    }
}

// NESTED — savepoint внутри текущей транзакции
@Transactional(propagation = Propagation.NESTED)
// Rollback вложенного → только до savepoint, внешняя продолжается
// Поддерживается не всеми БД (PostgreSQL поддерживает через savepoints)

// SUPPORTS — транзакционный если есть транзакция, иначе без
@Transactional(propagation = Propagation.SUPPORTS)
// Для readonly операций которые могут работать и так и так

// NOT_SUPPORTED — выполняется БЕЗ транзакции, текущую приостанавливает
@Transactional(propagation = Propagation.NOT_SUPPORTED)
// Для длинных некритичных операций

// MANDATORY — требует существующей транзакции, иначе исключение
@Transactional(propagation = Propagation.MANDATORY)
// Для методов которые не должны вызываться без транзакции

// NEVER — не должно быть транзакции, иначе исключение
@Transactional(propagation = Propagation.NEVER)
```

### Ловушка REQUIRED + исключение во вложенном методе

```java
@Service
public class OrderService {

    @Transactional   // REQUIRED — создаёт T1
    public void createOrder(OrderRequest req) {
        Order order = orderRepository.save(new Order(req));

        try {
            notificationService.send(order);   // тоже REQUIRED — участвует в T1
        } catch (Exception e) {
            log.warn("Notification failed, ignoring");
        }
        // ⚠️ ЛОВУШКА: даже если поймал исключение,
        // транзакция T1 уже помечена как rollback-only!
        // При commit будет: UnexpectedRollbackException
    }
}

@Service
public class NotificationService {
    @Transactional   // REQUIRED — участвует в СУЩЕСТВУЮЩЕЙ T1
    public void send(Order order) {
        // выбросить исключение → T1 помечается как rollback-only
        throw new RuntimeException("SMTP unavailable");
    }
}

// ✅ Правильное решение: REQUIRES_NEW для независимых операций
@Service
public class NotificationService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void send(Order order) {
        // собственная транзакция T2
        // её rollback не влияет на T1
    }
}
```

## Изоляция транзакций и аномалии — то что реально спрашивают

**Вопрос на интервью:** *«Какие аномалии бывают при параллельных транзакциях?»*

### 4 аномалии

```
Dirty Read       — читаем незакоммиченные данные другой транзакции
Non-Repeatable  — одна и та же строка даёт разные значения при повторном чтении
Read            в рамках одной транзакции
Phantom Read    — повторный запрос возвращает ДРУГОЙ НАБОР строк
                 (появились новые строки которых не было при первом чтении)
Lost Update     — две транзакции читают одно значение, оба пишут,
                 первый UPDATE перезаписывается вторым
```

### 4 уровня изоляции

```
READ UNCOMMITTED — видим грязные данные. Практически не используется.
READ COMMITTED   — видим только закоммиченные. PostgreSQL по умолчанию.
                   Защищает от: Dirty Read
                   НЕ защищает от: Non-Repeatable Read, Phantom Read
REPEATABLE READ  — строки не меняются в рамках транзакции.
                   Защищает от: Dirty Read, Non-Repeatable Read
                   НЕ защищает от: Phantom Read (теоретически, PostgreSQL
                   реализует через MVCC и защищает от фантомов тоже)
SERIALIZABLE     — транзакции будто выполняются последовательно.
                   Защищает от: всех аномалий
                   Цена: самый медленный, возможны rollback при конфликте
```

### Конкретный пример: почему READ COMMITTED не защищает от Non-Repeatable Read

```
Транзакция T1:                  Транзакция T2:
─────────────────────────────────────────────────
BEGIN                           BEGIN
SELECT salary FROM employees
WHERE id=1; → 80000

                                UPDATE employees
                                SET salary=90000
                                WHERE id=1;
                                COMMIT;

SELECT salary FROM employees
WHERE id=1; → 90000  ← ДРУГОЕ ЗНАЧЕНИЕ!
             ↑
             Non-Repeatable Read!
             При READ COMMITTED мы видим закоммиченные изменения T2
COMMIT
```

### В Spring / Hibernate

```java
// PostgreSQL дефолт — READ COMMITTED
@Transactional(isolation = Isolation.READ_COMMITTED)

// Для финансовых операций — REPEATABLE_READ
@Transactional(isolation = Isolation.REPEATABLE_READ)

// Строгий контроль — SERIALIZABLE
@Transactional(isolation = Isolation.SERIALIZABLE)
```

---

# ЧАСТЬ 3: БЛОКИРОВКИ (LOCKING)

**Вопрос на интервью:** *«Как предотвратить потерянные обновления (Lost Update)?»*

## Проблема Lost Update

```
T1:  читает счёт → 100$
T2:  читает счёт → 100$
T1:  списывает 30$ → пишет 70$
T2:  начисляет 50$ → пишет 150$  ← ПЕРЕЗАПИСЫВАЕТ обновление T1!
Итого: 150$ вместо правильных 120$
```

Два подхода к решению: **оптимистичная** и **пессимистичная** блокировка.

---

## Оптимистичная блокировка (@Version)

**Идея:** не блокируем данные при чтении. Проверяем при записи — не изменились ли.

```java
@Entity
public class Account {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private BigDecimal balance;

    @Version                    // ← магия оптимистичной блокировки
    private Integer version;    // Long, Short, Timestamp тоже работают
}
```

### Что генерирует Hibernate

```sql
-- Обычный UPDATE без @Version:
UPDATE accounts SET balance = 70 WHERE id = 1;

-- UPDATE с @Version — Hibernate добавляет version в WHERE:
UPDATE accounts SET balance = 70, version = 2 WHERE id = 1 AND version = 1;
--                                                            ^^^^^^^^^^^^
-- Если version уже не 1 (кто-то изменил данные) → 0 строк обновлено
-- Hibernate бросает: OptimisticLockException → Spring: ObjectOptimisticLockingFailureException
```

### Полный флоу

```
T1: SELECT id=1, balance=100, version=1
T2: SELECT id=1, balance=100, version=1

T1: UPDATE ... WHERE id=1 AND version=1 → OK (version становится 2)

T2: UPDATE ... WHERE id=1 AND version=1 → 0 строк! version уже 2
    → OptimisticLockException → ROLLBACK T2
    → приложение должно обработать конфликт (повторить / сообщить пользователю)
```

### Обработка конфликта

```java
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    // Попытка с повтором
    @Retryable(retryFor = ObjectOptimisticLockingFailureException.class,
               maxAttempts = 3,
               backoff = @Backoff(delay = 100, multiplier = 2))
    @Transactional
    public void withdraw(Long accountId, BigDecimal amount) {
        Account account = accountRepository.findById(accountId).orElseThrow();

        if (account.getBalance().compareTo(amount) < 0) {
            throw new InsufficientFundsException();
        }

        account.setBalance(account.getBalance().subtract(amount));
        // save() вызовет UPDATE ... WHERE id=? AND version=?
    }

    @Recover
    public void handleOptimisticLockFailure(ObjectOptimisticLockingFailureException ex) {
        throw new ConcurrentModificationException("Данные изменены другим пользователем", ex);
    }
}
```

### Явный запрос оптимистичной блокировки

```java
// В репозитории
@Lock(LockModeType.OPTIMISTIC)
Optional<Account> findById(Long id);

// OPTIMISTIC_FORCE_INCREMENT — увеличивает version даже если entity не менялась
// Используется для агрегатов: изменение дочернего объекта → инкремент version родителя
@Lock(LockModeType.OPTIMISTIC_FORCE_INCREMENT)
Optional<Order> findById(Long id);
```

---

## Пессимистичная блокировка

**Идея:** блокируем строку в БД при чтении. Никто другой не может её изменить пока мы не закончим.

```java
// В репозитории
public interface AccountRepository extends JpaRepository<Account, Long> {

    // PESSIMISTIC_READ → SELECT ... FOR SHARE
    // Другие могут читать, но не изменять
    @Lock(LockModeType.PESSIMISTIC_READ)
    Optional<Account> findForReadById(Long id);

    // PESSIMISTIC_WRITE → SELECT ... FOR UPDATE
    // Эксклюзивная блокировка: никто не может читать или писать
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    Optional<Account> findForUpdateById(Long id);

    // SKIP LOCKED — пропускает уже заблокированные строки (для очередей задач!)
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @QueryHints(@QueryHint(name = "javax.persistence.lock.timeout", value = "-2"))
    Optional<Account> findForUpdateSkipLockedById(Long id);
}

// В сервисе
@Transactional
public void transferMoney(Long fromId, Long toId, BigDecimal amount) {
    // ВАЖНО: всегда блокируй в одном порядке чтобы избежать deadlock!
    // Сортируй по id: меньший id всегда блокируется первым
    Long first  = Math.min(fromId, toId);
    Long second = Math.max(fromId, toId);

    Account acc1 = accountRepository.findForUpdateById(first).orElseThrow();
    Account acc2 = accountRepository.findForUpdateById(second).orElseThrow();

    Account from = fromId.equals(first) ? acc1 : acc2;
    Account to   = fromId.equals(first) ? acc2 : acc1;

    from.setBalance(from.getBalance().subtract(amount));
    to.setBalance(to.getBalance().add(amount));
}
```

### Timeout для блокировки

```java
// Не ждать бесконечно — бросить исключение если не получили блокировку за 5 секунд
@Lock(LockModeType.PESSIMISTIC_WRITE)
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "5000"))
Optional<Account> findForUpdateById(Long id);
// При timeout → LockTimeoutException
```

### SKIP LOCKED — паттерн для очередей задач

```java
// Отличный паттерн для воркеров, обрабатывающих задачи из БД
// Воркер захватывает незаблокированную задачу и пропускает занятые

@Query("SELECT t FROM Task t WHERE t.status = 'PENDING' ORDER BY t.createdAt")
@Lock(LockModeType.PESSIMISTIC_WRITE)
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "-2"))
// -2 = SKIP_LOCKED в PostgreSQL
Optional<Task> findNextPendingTask(Pageable pageable);

// Теперь несколько инстансов приложения могут параллельно брать разные задачи
// без конкурирования за одну и ту же задачу
```

## Оптимистичная vs Пессимистичная — когда что

| Критерий | Оптимистичная | Пессимистичная |
|---------|--------------|----------------|
| Конфликты | Редкие | Частые |
| Производительность | Выше (нет блокировок) | Ниже (ожидание) |
| Deadlock | Невозможен | Возможен |
| Откат | При конфликте | Не нужен (превентивная) |
| Когда использовать | Web-формы, UI, редко конкурирующие данные | Финансы, стоки, критические секции |
| Примеры | Редактирование профиля, контента | Списание денег, бронирование |

---

# ЧАСТЬ 4: КЕШИ HIBERNATE — ПОЛНОЕ ПОНИМАНИЕ

## First-Level Cache (Кеш первого уровня, L1)

**Всегда включён. Не настраивается. Уровень: сессия (транзакция).**

```java
@Transactional
public void demonstrateL1Cache() {
    // Запрос 1 — SELECT к БД
    Employee e1 = repository.findById(1L).get();

    // Запрос 2 — НИКАКОГО SQL! Из L1 кеша
    Employee e2 = repository.findById(1L).get();

    System.out.println(e1 == e2);  // true — один и тот же объект в памяти!

    // L1 гарантирует: в рамках одной сессии id=1 → всегда один объект
}

// Как очистить L1 кеш (иногда нужно при batch-обработке):
entityManager.flush();   // сначала сбросить изменения в БД
entityManager.clear();   // потом очистить кеш

// Или через Spring:
// @Modifying(clearAutomatically = true)  — очищает L1 после @Modifying запроса
```

### Проблема с L1 при batch-обработке

```java
@Transactional
public void processMillionRecords() {
    List<Record> records = repository.findAll();  // 1M объектов в памяти!
    // L1 кеш растёт → OutOfMemoryError

    // ✅ Правильно — батчами с очисткой L1
    int batchSize = 100;
    for (int offset = 0; offset < total; offset += batchSize) {
        List<Record> batch = repository.findBatch(PageRequest.of(offset/batchSize, batchSize));
        processBatch(batch);
        entityManager.flush();  // сохранить изменения
        entityManager.clear();  // освободить L1 кеш
    }
}
```

---

## Second-Level Cache (Кеш второго уровня, L2)

**Межсессионный кеш. Нужно включить явно. Разделяется между всеми сессиями.**

```
                ┌──────────────┐
Session 1 ────► │              │
                │   L2 Cache   │ ◄─── Межсессионный, сохраняется дольше
Session 2 ────► │ (EhCache,    │
                │  Caffeine,   │
Session 3 ────► │  Redis...)   │
                └──────────────┘
```

### Стратегии конкурентного доступа

```java
@Entity
@Cache(usage = CacheConcurrencyStrategy.READ_ONLY)
// READ_ONLY — данные никогда не меняются (справочники, коды стран)
// Самый быстрый. Нельзя изменять entity.
public class Country { ... }

@Entity
@Cache(usage = CacheConcurrencyStrategy.NONSTRICT_READ_WRITE)
// NONSTRICT_READ_WRITE — данные меняются редко, eventual consistency приемлема
// Нет жёстких гарантий согласованности. Небольшое окно "грязного" кеша.
// Хорошо для: категории товаров, конфигурации приложения
public class Category { ... }

@Entity
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
// READ_WRITE — строгая согласованность с мягкими блокировками
// "Soft lock" в кеше при UPDATE. Другие читают из БД пока идёт обновление.
// Хорошо для: часто читаемые, иногда изменяемые данные
public class Product { ... }

@Entity
@Cache(usage = CacheConcurrencyStrategy.TRANSACTIONAL)
// TRANSACTIONAL — JTA транзакции. Только для distributed TX.
// Поддерживается только некоторыми провайдерами (Infinispan).
public class CriticalEntity { ... }
```

### Настройка L2 с Caffeine (один инстанс)

```yaml
spring:
  jpa:
    properties:
      hibernate:
        cache:
          use_second_level_cache: true
          use_query_cache: true
          region.factory_class: org.hibernate.cache.jcache.JCacheRegionFactory
```

```java
// Конфигурация через Spring Bean
@Bean
public CacheManager cacheManager() {
    CaffeineCacheManager manager = new CaffeineCacheManager();
    manager.setCaffeine(
        Caffeine.newBuilder()
            .maximumSize(1000)          // макс записей
            .expireAfterWrite(10, TimeUnit.MINUTES)
            .recordStats()              // статистика для мониторинга
    );
    return manager;
}
```

### L2 в кластере — критически важный момент

```
⚠️ ГЛАВНАЯ ПРОБЛЕМА L2 в кластере:

Инстанс A: обновляет Product(id=1) → инвалидирует свой L2
Инстанс B: не знает об изменении → возвращает СТАРЫЕ данные из своего L2!

Caffeine/EhCache без синхронизации = несогласованный кеш в кластере!
```

**Решения для кластера:**
```
1. Redis (через Redisson или Spring Cache) — единый кеш для всех инстансов
2. Hazelcast — distributed in-memory store
3. Infinispan — clustered cache
4. Kafka/events — инвалидация через события

Для большинства продакшен приложений: Redis + Spring Cache (@Cacheable) поверх
репозиторного слоя проще и понятнее чем настройка Hibernate L2 в кластере.
```

```java
// Простой и понятный паттерн с Spring Cache
@Service
public class DepartmentService {

    @Cacheable(value = "departments", key = "#id")
    public DepartmentDTO findById(Long id) {
        return mapper.toDTO(repository.findById(id).orElseThrow());
    }

    @CacheEvict(value = "departments", key = "#id")
    @Transactional
    public DepartmentDTO update(Long id, UpdateDepartmentRequest req) {
        // ...
    }

    @CacheEvict(value = "departments", allEntries = true)
    @Transactional
    public void evictAll() { }
}
```

---

## Query Cache — кеш запросов

```java
// Включить в конфиге:
// hibernate.use_query_cache: true

// В репозитории
@QueryHints(value = { @QueryHint(name = HINT_CACHEABLE, value = "true") })
List<Department> findAll();

// ⚠️ ВАЖНО: Query Cache кешируем только СПИСОК ID, не сами объекты!
// Сами объекты лежат в L2 Cache.
// При каждом обращении к query cache → достать объекты из L2 по id.

// ⚠️ Query Cache инвалидируется при ЛЮБОМ изменении таблицы.
// Если таблица часто меняется — Query Cache бесполезен или вреден.

// Когда полезен:
// - Таблицы-справочники (countries, currencies, statuses)
// - Данные которые никогда или очень редко меняются
```

---

## Статистика кеша

```java
// Просмотр статистики Hibernate
@Component
@RequiredArgsConstructor
public class HibernateStats {

    private final EntityManagerFactory entityManagerFactory;

    public void printStats() {
        SessionFactory sf = entityManagerFactory.unwrap(SessionFactory.class);
        Statistics stats = sf.getStatistics();

        // Общая статистика
        log.info("Запросов к БД: {}", stats.getPrepareStatementCount());
        log.info("Транзакций: {}", stats.getTransactionCount());

        // L2 статистика
        log.info("L2 hits: {}", stats.getSecondLevelCacheHitCount());
        log.info("L2 misses: {}", stats.getSecondLevelCacheMissCount());
        log.info("L2 puts: {}", stats.getSecondLevelCachePutCount());

        double hitRatio = (double) stats.getSecondLevelCacheHitCount()
                        / (stats.getSecondLevelCacheHitCount()
                         + stats.getSecondLevelCacheMissCount());
        log.info("L2 hit ratio: {}%", hitRatio * 100);
    }
}
```

---

# ЧАСТЬ 5: MVCC И БЛОКИРОВКИ В POSTGRESQL

Понимание того, что происходит **на уровне БД** — признак сеньора.

## Как PostgreSQL реализует изоляцию через MVCC

```
MVCC = Multi-Version Concurrency Control

Каждая строка имеет:
  xmin — id транзакции, которая создала версию
  xmax — id транзакции, которая удалила/обновила (0 = актуальная версия)

UPDATE в PostgreSQL = INSERT новой версии + пометка старой как удалённой
DELETE = пометка строки как удалённой (физически не удаляется!)

Это значит:
- Читатели не блокируют писателей
- Писатели не блокируют читателей
- Каждая транзакция видит "снимок" данных на момент своего начала
```

```sql
-- Посмотреть скрытые поля MVCC (только в PostgreSQL)
SELECT xmin, xmax, id, name FROM employees WHERE id = 1;

-- Мёртвые версии убирает VACUUM
-- PostgreSQL 17: новая система управления памятью VACUUM — до 20x меньше памяти
```

## Типы блокировок в PostgreSQL

```sql
-- Row-level locks:
SELECT ... FOR SHARE          -- S-lock: читать можно, писать нельзя
SELECT ... FOR UPDATE         -- X-lock: никто не может ни читать FOR UPDATE, ни писать
SELECT ... FOR UPDATE NOWAIT  -- бросить ошибку если не можем получить блокировку
SELECT ... FOR UPDATE SKIP LOCKED  -- пропустить заблокированные строки

-- Table-level locks (от самой мягкой к самой жёсткой):
-- ACCESS SHARE     — SELECT
-- ROW SHARE        — SELECT FOR SHARE
-- ROW EXCLUSIVE    — UPDATE, DELETE, INSERT
-- SHARE UPDATE EXCLUSIVE — VACUUM, CREATE INDEX CONCURRENTLY
-- SHARE           — CREATE INDEX (обычный, без CONCURRENTLY)
-- SHARE ROW EXCLUSIVE
-- EXCLUSIVE
-- ACCESS EXCLUSIVE — ALTER TABLE, DROP TABLE (блокирует всё!)
```

## Deadlock — когда и как

```
T1 блокирует строку A, ждёт B
T2 блокирует строку B, ждёт A
→ Deadlock! PostgreSQL обнаружит и откатит одну из транзакций.
```

**Как избежать:**
```java
// Всегда блокируй ресурсы в одном порядке!
@Transactional
public void transfer(Long fromId, Long toId, BigDecimal amount) {
    // Сортировка по id — гарантирует порядок блокировки
    Long firstId  = Math.min(fromId, toId);
    Long secondId = Math.max(fromId, toId);

    Account first  = accountRepo.findForUpdateById(firstId).orElseThrow();
    Account second = accountRepo.findForUpdateById(secondId).orElseThrow();
    // Теперь T1 и T2 всегда блокируют в одном порядке → deadlock невозможен
}
```

---

# ЧАСТЬ 6: ВОПРОСЫ ИНТЕРВЬЮ + ЭТАЛОННЫЕ ОТВЕТЫ

---

### «Расскажи про жизненный цикл entity в Hibernate»

**Эталонный ответ:** Entity существует в четырёх состояниях.

*Transient* — объект создан через `new`, Hibernate ничего о нём не знает, никакого SQL не будет.

*Managed (Persistent)* — объект под наблюдением Hibernate в persistence context. Все изменения полей автоматически синхронизируются с БД при flush или commit через механизм dirty checking — Hibernate хранит snapshot при загрузке и сравнивает с текущим состоянием.

*Detached* — сессия закрылась, объект вышел из persistence context. Изменения не отслеживаются. Доступ к lazy-полям вызовет `LazyInitializationException`. Вернуть в managed: `merge()`.

*Removed* — помечен к удалению через `remove()`. DELETE будет при flush/commit.

---

### «Что такое N+1 и как решить?»

**Эталонный ответ:** N+1 — это когда 1 запрос загружает список сущностей, а затем для каждой из N сущностей выполняется дополнительный запрос к связанной ассоциации. Происходит при обходе lazy-загруженных коллекций.

Три решения:
- **JOIN FETCH** в JPQL — загружает всё в одном запросе
- **@EntityGraph** — декларативный способ указать что загружать eagerly
- **Batch fetching** (`hibernate.default_batch_fetch_size`) — загружает lazy-ассоциации батчами через `WHERE id IN (...)`

Обнаружить: включить `show_sql=true`, считать запросы, использовать datasource-proxy.

---

### «Оптимистичная vs пессимистичная блокировка. Когда что?»

**Эталонный ответ:** Обе решают проблему потерянных обновлений — когда две транзакции читают данные, а потом обе пытаются записать.

*Оптимистичная* (`@Version`): не блокирует при чтении. При записи Hibernate добавляет `AND version = ?` в WHERE. Если 0 строк обновлено — конфликт, `OptimisticLockException`. Приложение должно обработать: повторить или сообщить пользователю. Подходит для: редких конфликтов, read-heavy нагрузки, многопользовательского редактирования документов.

*Пессимистичная* (`SELECT FOR UPDATE`): блокирует строку при чтении. Другие транзакции ждут или получают timeout. Конфликтов нет — превентивная блокировка. Подходит для: финансовых операций, бронирований, систем с высоким contention.

**Выбор:** если вероятность конфликта низкая — оптимистичная (меньше накладных расходов). Если высокая или retry дорогой — пессимистичная.

---

### «Расскажи про кеши Hibernate»

**Эталонный ответ:** В Hibernate два уровня кеша.

*L1 (First-level cache)* — всегда включён, уровень сессии. Хранит все managed entities текущей транзакции. Гарантирует что `findById(1)` дважды в одной транзакции — один объект в памяти, один SELECT. Очищается при закрытии сессии.

*L2 (Second-level cache)* — межсессионный, нужно включить явно. Поддерживается Ehcache, Caffeine, Infinispan, Redis. Сущности помечаются `@Cache(usage = ...)`. Стратегии: READ_ONLY (справочники), NONSTRICT_READ_WRITE (редко меняемые), READ_WRITE (строгая согласованность). Проблема в кластере: у каждого инстанса свой L2 → нужна синхронизация через Redis или события.

*Query cache* — кеширует результаты запросов (только ID, не объекты). Инвалидируется при любом изменении таблицы. Полезен только для таблиц-справочников.

---

### «Что такое dirty checking и когда flush происходит?»

**Эталонный ответ:** Dirty checking — механизм Hibernate по которому он автоматически обнаруживает изменения managed entities. При загрузке создаётся snapshot полей. Перед flush — сравнивает snapshot с текущим состоянием. Если поля изменились — генерирует UPDATE.

Flush происходит при: commit транзакции, явном вызове `flush()`, перед выполнением JPQL-запроса (FlushMode.AUTO). Последнее означает что если ты изменил entity и затем выполняешь запрос к той же таблице — Hibernate flush'нет изменения чтобы запрос видел актуальные данные.

---

### «Что происходит при @Transactional self-invocation?»

**Эталонный ответ:** `@Transactional` работает через Spring AOP прокси. Когда ты вызываешь `this.method()` внутри того же бина — вызов идёт напрямую на объект, минуя прокси. Соответственно, Spring не может перехватить вызов и применить транзакционную логику. `@Transactional` на вызываемом методе просто игнорируется.

Решения: вынести метод в другой `@Service` бин; инжектировать сам себя через `@Autowired`; использовать `AopContext.currentProxy()` (нужно включить `exposeProxy=true`).

---

### «Чем отличается REQUIRES_NEW от NESTED?»

**Эталонный ответ:** Оба создают вложенный "контекст" транзакции, но по-разному.

`REQUIRES_NEW` приостанавливает текущую транзакцию и создаёт **новую физическую транзакцию** в БД. Они полностью независимы: rollback вложенной не влияет на внешнюю и наоборот. Используется для: аудит-логов, уведомлений — когда нужно гарантировать сохранение независимо от основной операции.

`NESTED` создаёт **savepoint** внутри текущей транзакции. Rollback вложенной — откат до savepoint, внешняя продолжается. Rollback внешней — откатывает и вложенную. Физически одна транзакция. Полезен для: частичных откатов внутри одной транзакции.

---

### «Как работают уровни изоляции в Spring/Hibernate?»

**Эталонный ответ:** Уровни изоляции — это настройка JDBC соединения, Hibernate просто передаёт её в драйвер. В Spring устанавливаются через `@Transactional(isolation = Isolation.X)`.

READ_COMMITTED (PostgreSQL по умолчанию): каждый оператор видит только закоммиченные данные на момент **начала оператора**. Не защищает от Non-Repeatable Read: один и тот же SELECT в разных частях транзакции может вернуть разное.

REPEATABLE_READ: снимок данных на начало **транзакции**. Один SELECT всегда вернёт то же. PostgreSQL через MVCC защищает и от фантомных чтений.

SERIALIZABLE: транзакции выполняются будто последовательно. PostgreSQL реализует через SSI (Serializable Snapshot Isolation) — при конфликте транзакция откатывается с ошибкой `serialization failure`, приложение должно повторить.

---

### «Как обнаружить и устранить проблемы производительности в Hibernate?»

**Эталонный ответ:**

**Обнаружение:**
- `show_sql=true` + `format_sql=true` — видеть все запросы
- `hibernate.generate_statistics=true` + `SessionFactory.getStatistics()` — метрики
- `datasource-proxy` или `p6spy` — считать запросы в тестах, видеть параметры
- Actuator метрики: `spring.datasource.hikari.*`

**Типичные проблемы и решения:**
- N+1 → JOIN FETCH / @EntityGraph / batch_fetch_size
- SELECT * везде → projections/DTO вместо entity
- UPDATE всех полей → @DynamicUpdate
- Загрузка всей таблицы → пагинация
- Медленные запросы → EXPLAIN ANALYZE + индексы
- Много соединений к БД → настройка HikariCP
- Bloat таблиц → мониторинг VACUUM, pg_stat_user_tables

---

### «Что такое Open Session in View и почему его нужно отключить?»

**Эталонный ответ:** OSIV — паттерн (антипаттерн) при котором Hibernate Session открывается в начале HTTP-запроса и закрывается только после отправки ответа. В Spring Boot включён по умолчанию.

Проблемы:
1. **Скрывает N+1**: lazy-загрузка происходит в слое View/Controller, далеко от слоя данных, сложно обнаружить
2. **Держит соединение** с БД на всё время запроса включая время сериализации JSON, вызовов внешних API — впустую расходует пул соединений
3. **Нарушает разделение слоёв**: слой представления не должен инициировать запросы к БД

Правильный подход: `spring.jpa.open-in-view=false`, явно загружать все данные в сервисном слое, маппить в DTO до выхода из `@Transactional`.

---

# ЧЕКЛИСТ СЕНЬОРА

### Транзакции
- [ ] Понимаю как работает Spring AOP прокси и почему self-invocation ломает @Transactional
- [ ] Знаю все 7 propagation режимов и реальные use-cases для REQUIRES_NEW и NESTED
- [ ] Понимаю 4 аномалии и какой уровень изоляции от чего защищает
- [ ] Знаю когда rollback происходит (только RuntimeException по умолчанию)
- [ ] Понимаю разницу flush() и commit()

### Hibernate механика
- [ ] Знаю 4 состояния entity и переходы между ними
- [ ] Понимаю dirty checking и когда flush происходит автоматически
- [ ] Знаю почему save() не нужен для managed entity
- [ ] Понимаю проблему со сборкой L1 кеша при batch-операциях

### Кеши
- [ ] L1: уровень сессии, всегда включён, гарантирует идентичность объектов
- [ ] L2: межсессионный, провайдер (Caffeine/Redis), стратегии конкурентности
- [ ] Query cache: только IDs + проблема инвалидации
- [ ] Знаю когда L2 не стоит использовать (кластер без синхронизации)

### Блокировки
- [ ] @Version — как работает SQL UPDATE с version в WHERE
- [ ] Умею обрабатывать OptimisticLockException (retry паттерн)
- [ ] PESSIMISTIC_WRITE → SELECT FOR UPDATE, знаю про SKIP LOCKED
- [ ] Знаю как предотвратить deadlock (всегда блокировать в одном порядке)
- [ ] Выбор оптимистичная/пессимистичная в зависимости от сценария

### PostgreSQL
- [ ] Понимаю MVCC: строки версионируются, читатели не блокируют писателей
- [ ] Знаю что UPDATE = INSERT новой версии + пометка старой
- [ ] Знаю зачем VACUUM и почему table bloat опасен

---

> **От тех лида:** На собеседовании сеньора ловят не на знание аннотаций,
> а на понимание **почему** так работает и **что произойдёт** в edge case.
> Лучший способ подготовиться — поставить `show_sql=true`,
> написать код с разными сценариями и **смотреть в лог**,
> пока не сможешь предсказать каждый SQL запрос до его выполнения.
