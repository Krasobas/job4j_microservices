# Hibernate, Spring Data JPA и работа с БД в Java
### Урок от тех лида для джуна | Spring Boot 3.x · Hibernate 6 · Jakarta EE · Апрель 2026

---

## Карта урока

```
ЧАСТЬ 1: Архитектура       — Что такое JDBC, JPA, Hibernate, Spring Data JPA. Кто кем управляет.
ЧАСТЬ 2: Настройка         — Spring Boot 3, зависимости, application.yml, подключение к PostgreSQL.
ЧАСТЬ 3: Entity mapping    — Аннотации, типы данных, связи (@OneToMany и т.д.)
ЧАСТЬ 4: Repository слой   — Spring Data JPA репозитории, query methods, @Query, JPQL.
ЧАСТЬ 5: Fetching стратегии — LAZY vs EAGER, N+1 проблема, JOIN FETCH, @EntityGraph, batch size.
ЧАСТЬ 6: Транзакции        — @Transactional изнутри, изоляция, propagation.
ЧАСТЬ 7: Проекции и DTO    — Как правильно доставать данные без лишней нагрузки.
ЧАСТЬ 8: Кеширование       — L1/L2 кеш Hibernate, когда использовать.
ЧАСТЬ 9: Миграции          — Flyway vs Liquibase. Никакого ddl-auto=update в продакшене.
ЧАСТЬ 10: Продакшен        — Пулы соединений, мониторинг, частые ошибки.
```

---

# ЧАСТЬ 1: АРХИТЕКТУРА — КТО ЧТО ДЕЛАЕТ

## Слои стека (снизу вверх)

```
┌─────────────────────────────────────────┐
│          Spring Data JPA                │  ← твой код работает здесь
│    (Repository<T,ID>, query methods)    │
├─────────────────────────────────────────┤
│             JPA (Jakarta EE)            │  ← контракт / спецификация
│     (EntityManager, @Entity, JPQL)     │
├─────────────────────────────────────────┤
│              Hibernate ORM              │  ← реализация JPA
│      (SessionFactory, Session, HQL)    │
├─────────────────────────────────────────┤
│                 JDBC                    │  ← стандартный Java API для БД
│          (Connection, PreparedStatement)│
├─────────────────────────────────────────┤
│          PostgreSQL Driver (pgjdbc)     │  ← vendor-специфичный драйвер
├─────────────────────────────────────────┤
│              PostgreSQL                 │
└─────────────────────────────────────────┘
```

**JPA** — это спецификация (интерфейсы, аннотации). Сам по себе ничего не делает.  
**Hibernate** — реализация JPA. Именно он генерирует SQL, управляет кешем, сессиями.  
**Spring Data JPA** — слой поверх JPA. Генерирует репозитории, убирает бойлерплейт.  
**Spring Boot** — автоконфигурация всего вышеперечисленного через стартеры.

> **Аналогия от тех лида:** JPA — это USB-стандарт. Hibernate — конкретная флешка. Spring Data JPA — USB-хаб, который делает работу с любой флешкой удобнее.

### Важное изменение: Spring Boot 3 = Jakarta EE

С Spring Boot 3 (и Spring Framework 6) все пакеты переехали с `javax.*` на `jakarta.*`.

```java
// Spring Boot 2.x (СТАРОЕ — не используй)
import javax.persistence.Entity;
import javax.persistence.Id;

// Spring Boot 3.x (ПРАВИЛЬНО)
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
```

Это первое что сломается если копируешь старые примеры из интернета.

---

# ЧАСТЬ 2: НАСТРОЙКА ПРОЕКТА

## Зависимости (pom.xml)

```xml
<properties>
    <java.version>21</java.version>  <!-- Java 21 LTS — рекомендуется в 2026 -->
</properties>

<dependencies>
    <!-- Spring Data JPA — тянет Hibernate 6 автоматически -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- PostgreSQL JDBC драйвер -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Flyway — миграции БД (рекомендую вместо ddl-auto) -->
    <dependency>
        <groupId>org.flywaydb</groupId>
        <artifactId>flyway-core</artifactId>
    </dependency>
    <dependency>
        <groupId>org.flywaydb</groupId>
        <artifactId>flyway-database-postgresql</artifactId>
    </dependency>

    <!-- Lombok — убирает геттеры/сеттеры/конструкторы -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>

    <!-- Тесты -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>postgresql</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## application.yml — правильная конфигурация

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    username: ${DB_USERNAME}        # из environment, не хардкод!
    password: ${DB_PASSWORD}
    driver-class-name: org.postgresql.Driver

    # HikariCP — дефолтный пул соединений в Spring Boot
    hikari:
      maximum-pool-size: 10         # для продакшена настраивай под нагрузку
      minimum-idle: 5
      connection-timeout: 30000     # 30 сек
      idle-timeout: 600000          # 10 мин
      max-lifetime: 1800000         # 30 мин

  jpa:
    # НЕ ИСПОЛЬЗУЙ update или create в продакшене! Только через Flyway/Liquibase
    hibernate:
      ddl-auto: validate            # dev: update, prod: validate или none

    open-in-view: false             # ⚠️ ВАЖНО: отключи! Об этом ниже.

    properties:
      hibernate:
        # Логирование SQL (только для разработки!)
        show_sql: true
        format_sql: true

        # Батчинг — ускоряет массовые INSERT/UPDATE
        jdbc:
          batch_size: 25
        order_inserts: true
        order_updates: true

        # Статистика для отладки N+1
        generate_statistics: false  # включи если нужно профилировать

        # Диалект — Hibernate 6 определяет автоматически, но можно явно
        # dialect: org.hibernate.dialect.PostgreSQLDialect

  # Flyway конфиг
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
```

### Почему `open-in-view: false` так важно?

Open Session in View (OSIV) — антипаттерн. Он держит Hibernate Session открытой на всё время HTTP-запроса, включая время рендеринга ответа. Это:
- Скрывает N+1 проблемы (ленивые загрузки происходят незаметно в контроллере)
- Держит соединение с БД дольше чем нужно
- В Spring Boot по умолчанию **включён** — это историческая ошибка дизайна

Всегда ставь `open-in-view: false` и явно управляй тем, что загружаешь.

---

# ЧАСТЬ 3: ENTITY MAPPING

## Базовая сущность

```java
package com.example.domain;

import jakarta.persistence.*;
import lombok.*;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.OffsetDateTime;

@Entity
@Table(name = "employees",
       indexes = {
           @Index(name = "idx_employees_email", columnList = "email"),
           @Index(name = "idx_employees_dept", columnList = "department_id")
       })
@Getter
@Setter
@NoArgsConstructor
@ToString(exclude = {"department", "projects"})  // exclude relations!
@EqualsAndHashCode(of = "id")                   // только по PK
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // SERIAL в PostgreSQL
    private Long id;

    @Column(name = "name", nullable = false, length = 100)
    private String name;

    @Column(name = "email", nullable = false, unique = true, length = 255)
    private String email;

    @Column(name = "salary", nullable = false, precision = 10, scale = 2)
    private BigDecimal salary;                           // BigDecimal — для денег!

    @Column(name = "hired_at", nullable = false)
    private LocalDate hiredAt;

    @Column(name = "is_active", nullable = false)
    private boolean active = true;

    // Связь — ниже разбираем подробно
    @ManyToOne(fetch = FetchType.LAZY)                  // всегда LAZY для @ManyToOne
    @JoinColumn(name = "department_id")
    private Department department;

    // Аудит — когда создан/обновлён
    @Column(name = "created_at", updatable = false)
    private OffsetDateTime createdAt;

    @Column(name = "updated_at")
    private OffsetDateTime updatedAt;

    @PrePersist
    protected void onCreate() {
        createdAt = OffsetDateTime.now();
        updatedAt = createdAt;
    }

    @PreUpdate
    protected void onUpdate() {
        updatedAt = OffsetDateTime.now();
    }
}
```

### Типы данных — что выбирать

| Java тип | PostgreSQL тип | Когда использовать |
|----------|---------------|-------------------|
| `Long` | `BIGINT` | ID, счётчики |
| `String` | `VARCHAR(n)` / `TEXT` | Текст |
| `BigDecimal` | `NUMERIC(p,s)` | **Деньги, точные числа** |
| `Double` / `Float` | `DOUBLE PRECISION` | Никогда для денег! |
| `Boolean` | `BOOLEAN` | Флаги |
| `LocalDate` | `DATE` | Только дата |
| `LocalDateTime` | `TIMESTAMP` | Дата+время без timezone |
| `OffsetDateTime` | `TIMESTAMPTZ` | **Используй для timestamp!** |
| `UUID` | `UUID` | Альтернативный PK |
| `byte[]` | `BYTEA` | Бинарные данные |

### @GeneratedValue — стратегии

```java
// IDENTITY — auto_increment / SERIAL (PostgreSQL) — рекомендуется
@GeneratedValue(strategy = GenerationType.IDENTITY)

// SEQUENCE — Hibernate создаёт свою последовательность (лучше для батч-вставок)
@GeneratedValue(strategy = GenerationType.SEQUENCE,
                generator = "employee_seq")
@SequenceGenerator(name = "employee_seq",
                   sequenceName = "employee_id_seq",
                   allocationSize = 50)          // выделяет 50 ID за раз — эффективно

// UUID — когда нужен не числовой PK
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private UUID id;
```

### Enums

```java
public enum EmployeeStatus { ACTIVE, INACTIVE, ON_LEAVE }

// ❌ ПЛОХО: хранит число (0,1,2) — при рефакторинге порядка всё ломается
@Enumerated(EnumType.ORDINAL)
private EmployeeStatus status;

// ✅ ХОРОШО: хранит строку ('ACTIVE', 'INACTIVE')
@Enumerated(EnumType.STRING)
@Column(name = "status", length = 20)
private EmployeeStatus status;
```

### Embeddable — встраиваемые объекты

```java
@Embeddable
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class Address {
    @Column(name = "street")
    private String street;

    @Column(name = "city")
    private String city;

    @Column(name = "country", length = 2)
    private String country;
}

@Entity
public class Employee {
    // ...
    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "street", column = @Column(name = "home_street")),
        @AttributeOverride(name = "city",   column = @Column(name = "home_city"))
    })
    private Address homeAddress;
}
```

---

## Связи между сущностями

### @ManyToOne (самая частая)

```java
// Сторона "многих" (Employee) → ссылается на "одного" (Department)
@Entity
public class Employee {
    // ...

    // ✅ Всегда LAZY для @ManyToOne — это явный выбор, не дефолт!
    // (дефолт @ManyToOne — EAGER, что плохо)
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id",
                foreignKey = @ForeignKey(name = "fk_employees_department"))
    private Department department;
}
```

### @OneToMany (коллекция)

```java
@Entity
public class Department {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    // ✅ LAZY — дефолт для @OneToMany, оставляй
    @OneToMany(mappedBy = "department",          // "department" — поле в Employee
               cascade = CascadeType.ALL,         // операции на детях каскадируются
               orphanRemoval = true,              // удалять сирот
               fetch = FetchType.LAZY)
    private List<Employee> employees = new ArrayList<>();

    // Вспомогательные методы для бидирекциональной связи (важно!)
    public void addEmployee(Employee employee) {
        employees.add(employee);
        employee.setDepartment(this);
    }

    public void removeEmployee(Employee employee) {
        employees.remove(employee);
        employee.setDepartment(null);
    }
}
```

> **Правило:** В бидирекциональных связях всегда синхронизируй обе стороны через helper-методы. Иначе кеш Hibernate будет содержать устаревшие данные.

### @ManyToMany

```java
@Entity
public class Employee {
    // ...

    @ManyToMany
    @JoinTable(
        name = "employee_projects",
        joinColumns = @JoinColumn(name = "employee_id"),
        inverseJoinColumns = @JoinColumn(name = "project_id")
    )
    private Set<Project> projects = new HashSet<>();   // Set, не List!
}

@Entity
public class Project {
    // ...

    @ManyToMany(mappedBy = "projects")
    private Set<Employee> employees = new HashSet<>();
}
```

> **Почему Set, не List для @ManyToMany?**  
> С List Hibernate генерирует проблемный SQL при удалении: удаляет всё из join-таблицы и вставляет заново. С Set — удаляет только нужную строку.

### @OneToOne

```java
@Entity
public class Employee {
    // ...

    @OneToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinColumn(name = "profile_id", unique = true)
    private EmployeeProfile profile;
}
```

> Важно: `@OneToOne` с LAZY работает только на стороне с `@JoinColumn`. На обратной стороне (`mappedBy`) LAZY не гарантируется из-за особенностей проксирования Hibernate.

### CascadeType — что каскадировать

| Тип | Что делает |
|-----|-----------|
| `PERSIST` | Сохраняет дочерние при сохранении родителя |
| `MERGE` | Мержит дочерние при мерже родителя |
| `REMOVE` | Удаляет дочерние при удалении родителя |
| `REFRESH` | Обновляет дочерние при refresh |
| `DETACH` | Detach дочерних при detach родителя |
| `ALL` | Все выше |

```java
// ✅ CascadeType.ALL — для "агрегата" (Department → Employees)
// ❌ НЕ используй CascadeType.ALL для @ManyToMany — можешь случайно удалить объект
//    который используется другими сущностями
```

---

# ЧАСТЬ 4: REPOSITORY СЛОЙ — SPRING DATA JPA

## Иерархия репозиториев

```
Repository (маркерный интерфейс)
  └── CrudRepository<T, ID>       — базовые CRUD операции
        └── PagingAndSortingRepository  — + пагинация и сортировка
              └── JpaRepository<T, ID>  — + flush, saveAll, findAll(Sort), deleteAllInBatch
```

Обычно расширяешь `JpaRepository`:

```java
package com.example.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

@Repository
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    // --- Query Methods — Spring Data генерирует SQL по имени метода ---

    // SELECT * FROM employees WHERE email = ?
    Optional<Employee> findByEmail(String email);

    // SELECT * FROM employees WHERE is_active = ?
    List<Employee> findByActiveTrue();

    // SELECT * FROM employees WHERE salary > ?
    List<Employee> findBySalaryGreaterThan(BigDecimal minSalary);

    // SELECT * FROM employees WHERE department_id = ?
    List<Employee> findByDepartmentId(Long departmentId);

    // SELECT * FROM employees WHERE name LIKE ?
    List<Employee> findByNameContainingIgnoreCase(String namePart);

    // SELECT * FROM employees WHERE department_id = ? AND is_active = ?
    List<Employee> findByDepartmentIdAndActiveTrue(Long departmentId);

    // Сортировка
    List<Employee> findByActiveTrueOrderBySalaryDesc();

    // Существование
    boolean existsByEmail(String email);

    // Количество
    long countByDepartmentId(Long departmentId);

    // Удаление
    void deleteByActiveFalse();
    long deleteByDepartmentId(Long departmentId);  // возвращает количество удалённых
}
```

### Ключевые слова для Query Methods

| Ключевое слово | Пример | SQL |
|---------------|--------|-----|
| `findBy` | `findByName` | `WHERE name = ?` |
| `And` | `findByNameAndSalary` | `WHERE name = ? AND salary = ?` |
| `Or` | `findByNameOrEmail` | `WHERE name = ? OR email = ?` |
| `Not` | `findByNameNot` | `WHERE name <> ?` |
| `IsNull` | `findByManagerIsNull` | `WHERE manager IS NULL` |
| `IsNotNull` | `findByManagerIsNotNull` | `WHERE manager IS NOT NULL` |
| `GreaterThan` | `findBySalaryGreaterThan` | `WHERE salary > ?` |
| `LessThan` | `findBySalaryLessThan` | `WHERE salary < ?` |
| `Between` | `findBySalaryBetween` | `WHERE salary BETWEEN ? AND ?` |
| `Like` | `findByNameLike` | `WHERE name LIKE ?` |
| `Containing` | `findByNameContaining` | `WHERE name LIKE '%?%'` |
| `StartingWith` | `findByNameStartingWith` | `WHERE name LIKE '?%'` |
| `In` | `findByDeptIn` | `WHERE dept IN (?)` |
| `True`/`False` | `findByActiveTrue` | `WHERE active = true` |
| `OrderBy` | `findByDeptOrderBySalaryDesc` | `ORDER BY salary DESC` |
| `Top`/`First` | `findTop3BySalaryDesc` | `LIMIT 3` |

## @Query — кастомные запросы

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    // JPQL (Java Persistence Query Language) — объектно-ориентированный SQL
    // Работает с именами классов и полей, не таблиц!
    @Query("SELECT e FROM Employee e WHERE e.salary > :minSalary AND e.active = true")
    List<Employee> findActiveWithSalaryAbove(@Param("minSalary") BigDecimal minSalary);

    // JOIN FETCH — загружаем связь в одном запросе (решение N+1)
    @Query("SELECT e FROM Employee e LEFT JOIN FETCH e.department WHERE e.active = true")
    List<Employee> findActiveWithDepartment();

    // Native SQL — когда JPQL не хватает (PostgreSQL-специфика, JSON и т.д.)
    @Query(value = "SELECT * FROM employees WHERE salary > :salary AND is_active = true",
           nativeQuery = true)
    List<Employee> findActiveAboveSalaryNative(@Param("salary") BigDecimal salary);

    // Проекция через JPQL (выбираем только нужные поля)
    @Query("SELECT new com.example.dto.EmployeeSummaryDTO(e.id, e.name, e.salary) " +
           "FROM Employee e WHERE e.department.id = :deptId")
    List<EmployeeSummaryDTO> findSummaryByDepartment(@Param("deptId") Long deptId);

    // Модифицирующий запрос — UPDATE / DELETE
    @Modifying
    @Transactional
    @Query("UPDATE Employee e SET e.salary = e.salary * :multiplier WHERE e.department.id = :deptId")
    int raiseSalaryInDepartment(@Param("deptId") Long deptId,
                                 @Param("multiplier") BigDecimal multiplier);

    // Пагинация
    @Query("SELECT e FROM Employee e WHERE e.department.id = :deptId")
    Page<Employee> findByDepartment(@Param("deptId") Long deptId, Pageable pageable);

    // Named parameters стиль #{#entityName} — избегаем хардкода имени класса
    @Query("SELECT e FROM #{#entityName} e WHERE e.active = :active")
    List<Employee> findByActiveStatus(@Param("active") boolean active);
}
```

### Пагинация

```java
// В сервисе
public Page<Employee> getEmployees(int page, int size, String sortBy) {
    Pageable pageable = PageRequest.of(
        page, size,
        Sort.by(Sort.Direction.DESC, sortBy)
    );
    return employeeRepository.findAll(pageable);
}

// Page<T> содержит:
// - getContent()        — список сущностей
// - getTotalElements()  — всего записей
// - getTotalPages()     — всего страниц
// - getNumber()         — текущая страница
// - isFirst() / isLast()

// Если нужен только список без count запроса — используй Slice<T>
public Slice<Employee> getEmployeesSlice(int page, int size) {
    return employeeRepository.findAll(PageRequest.of(page, size));
}
```

### Specifications — динамические запросы

```java
// Когда параметры фильтрации опциональны (поиск с фильтрами)
public interface EmployeeRepository extends
        JpaRepository<Employee, Long>,
        JpaSpecificationExecutor<Employee> {  // добавляем Specification поддержку
}

// Класс со спецификациями
public class EmployeeSpecs {

    public static Specification<Employee> hasName(String name) {
        return (root, query, cb) ->
            name == null ? null : cb.like(cb.lower(root.get("name")), "%" + name.toLowerCase() + "%");
    }

    public static Specification<Employee> hasSalaryAbove(BigDecimal minSalary) {
        return (root, query, cb) ->
            minSalary == null ? null : cb.greaterThan(root.get("salary"), minSalary);
    }

    public static Specification<Employee> inDepartment(Long deptId) {
        return (root, query, cb) ->
            deptId == null ? null : cb.equal(root.get("department").get("id"), deptId);
    }

    public static Specification<Employee> isActive() {
        return (root, query, cb) -> cb.isTrue(root.get("active"));
    }
}

// В сервисе — комбинируем спецификации
public List<Employee> search(String name, BigDecimal minSalary, Long deptId) {
    Specification<Employee> spec = Specification
        .where(EmployeeSpecs.isActive())
        .and(EmployeeSpecs.hasName(name))
        .and(EmployeeSpecs.hasSalaryAbove(minSalary))
        .and(EmployeeSpecs.inDepartment(deptId));

    return employeeRepository.findAll(spec);
}
```

---

# ЧАСТЬ 5: FETCHING СТРАТЕГИИ — N+1 ПРОБЛЕМА

## Что такое N+1

Это главная проблема производительности в Hibernate. Суть:

```
1 запрос достаёт список сущностей
N запросов достают связанные данные для каждой сущности
```

```java
// ❌ КЛАССИЧЕСКАЯ N+1 ЛОВУШКА
List<Employee> employees = employeeRepository.findAll(); // 1 запрос
for (Employee e : employees) {
    System.out.println(e.getDepartment().getName()); // N запросов!
    //  ↑ каждое обращение к lazy-ассоциации = новый SELECT
}

// Если 100 сотрудников → 101 запрос к БД вместо 1
```

Что происходит в SQL-логах:
```sql
-- Запрос 1
SELECT * FROM employees;
-- Запросы 2..N+1
SELECT * FROM departments WHERE id = 1;
SELECT * FROM departments WHERE id = 1;  -- снова! (L1 кеш в той же сессии поможет)
SELECT * FROM departments WHERE id = 2;
SELECT * FROM departments WHERE id = 3;
-- ...
```

## Как обнаружить N+1

```yaml
# application.yml — включить логирование SQL
spring:
  jpa:
    properties:
      hibernate:
        show_sql: true
        format_sql: true
        generate_statistics: true
```

Или подключи **Hypersistence Utils** / **datasource-proxy** — они умеют считать запросы автоматически.

В тестах:
```java
// Используй библиотеку db-util или datasource-proxy для assertion
@Test
void shouldNotHaveNPlusOne() {
    // Должен быть 1 запрос, а не N+1
    assertSelectCount(1, () -> employeeService.getAllWithDepartments());
}
```

## Решение 1: JOIN FETCH в JPQL

```java
// В репозитории
@Query("SELECT e FROM Employee e LEFT JOIN FETCH e.department WHERE e.active = true")
List<Employee> findActiveWithDepartment();

// Несколько JOIN FETCH (осторожно с коллекциями!)
@Query("SELECT DISTINCT e FROM Employee e " +
       "LEFT JOIN FETCH e.department " +
       "LEFT JOIN FETCH e.projects " +   // ⚠️ только одна коллекция!
       "WHERE e.active = true")
List<Employee> findActiveWithAll();
```

> **Правило:** Можно делать JOIN FETCH только одной коллекции за раз. Несколько коллекций → декартово произведение → дубли строк. Используй `DISTINCT` или делай два отдельных запроса.

## Решение 2: @EntityGraph — декларативный способ

```java
// В репозитории
@EntityGraph(attributePaths = {"department"})
List<Employee> findByActiveTrue();

// Или с именованным графом
@EntityGraph(attributePaths = {"department", "projects"})
@Query("SELECT e FROM Employee e WHERE e.active = true")
List<Employee> findActiveWithDeptAndProjects();

// В сущности — именованный граф
@Entity
@NamedEntityGraph(
    name = "Employee.withDepartment",
    attributeNodes = @NamedAttributeNode("department")
)
public class Employee { ... }

// В репозитории — ссылка на именованный граф
@EntityGraph("Employee.withDepartment")
Optional<Employee> findByEmail(String email);
```

## Решение 3: Batch Fetching — ленивая загрузка батчами

```yaml
# Вместо N запросов по 1 — несколько запросов по batch_size
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 25
```

Или на уровне сущности:
```java
@OneToMany(mappedBy = "department", fetch = FetchType.LAZY)
@BatchSize(size = 25)
private List<Employee> employees;
```

Как работает:
```sql
-- Без batch fetching (N+1):
SELECT * FROM departments WHERE id = 1;
SELECT * FROM departments WHERE id = 2;
SELECT * FROM departments WHERE id = 3;
-- ...и так N раз

-- С batch_fetch_size = 25:
SELECT * FROM departments WHERE id IN (1, 2, 3, 4, ..., 25);  -- один запрос!
SELECT * FROM departments WHERE id IN (26, 27, ...);          -- следующий батч
```

## Когда что использовать

| Ситуация | Решение |
|---------|---------|
| Всегда нужна связь вместе с сущностью | `JOIN FETCH` в @Query |
| Связь нужна в некоторых случаях | `@EntityGraph` на методе репозитория |
| Много мест где нужна связь | `default_batch_fetch_size` глобально |
| Тонкая настройка | `@BatchSize` на конкретной ассоциации |

## FetchType — главные правила

```java
// @ManyToOne — дефолт EAGER! Всегда меняй на LAZY!
@ManyToOne(fetch = FetchType.LAZY)   // ✅

// @OneToMany — дефолт LAZY. Хорошо, оставляй.
@OneToMany(fetch = FetchType.LAZY)   // ✅ (это дефолт, можно не писать)

// @ManyToMany — дефолт LAZY. Хорошо.
@ManyToMany(fetch = FetchType.LAZY)  // ✅

// @OneToOne — дефолт EAGER. Меняй на LAZY.
@OneToOne(fetch = FetchType.LAZY)    // ✅

// ❌ НИКОГДА не делай так — ломает производительность
@ManyToOne(fetch = FetchType.EAGER)
@OneToMany(fetch = FetchType.EAGER)
```

### LazyInitializationException — что это и как правильно фиксить

```java
// ❌ ПРОБЛЕМА: сессия закрыта, обращаемся к lazy-полю снаружи транзакции
@Service
public class EmployeeService {
    public Employee findById(Long id) {
        return employeeRepository.findById(id).orElseThrow(); // транзакция закрылась
    }
}

// В контроллере:
Employee e = employeeService.findById(1L);
e.getDepartment().getName(); // 💥 LazyInitializationException — сессия уже закрыта!

// ✅ ПРАВИЛЬНОЕ РЕШЕНИЕ — загружай нужные данные внутри транзакции:
@Service
public class EmployeeService {
    public EmployeeDTO findByIdWithDepartment(Long id) {
        Employee e = employeeRepository.findWithDepartmentById(id)  // JOIN FETCH
            .orElseThrow();
        return EmployeeDTO.from(e);  // маппинг в DTO ДО выхода из транзакции
    }
}

// ❌ НЕПРАВИЛЬНЫЙ "фикс" — не делай так:
// spring.jpa.open-in-view=true  — антипаттерн
// hibernate.enable_lazy_load_no_trans=true — ещё хуже
// FetchType.EAGER — плохо по другим причинам
```

---

# ЧАСТЬ 6: ТРАНЗАКЦИИ

## @Transactional изнутри

```java
@Service
@Transactional(readOnly = true)  // ✅ Дефолт readOnly для чтения — оптимизация
public class EmployeeService {

    private final EmployeeRepository employeeRepository;
    private final DepartmentRepository departmentRepository;

    public EmployeeService(EmployeeRepository employeeRepository,
                            DepartmentRepository departmentRepository) {
        this.employeeRepository = employeeRepository;
        this.departmentRepository = departmentRepository;
    }

    // Наследует readOnly=true от класса
    public List<Employee> findAll() {
        return employeeRepository.findAll();
    }

    // Переопределяем для write-операций
    @Transactional        // readOnly=false по умолчанию
    public Employee create(CreateEmployeeRequest request) {
        Department dept = departmentRepository.findById(request.getDepartmentId())
            .orElseThrow(() -> new EntityNotFoundException("Department not found"));

        Employee employee = new Employee();
        employee.setName(request.getName());
        employee.setEmail(request.getEmail());
        employee.setSalary(request.getSalary());
        employee.setHiredAt(LocalDate.now());
        dept.addEmployee(employee);  // синхронизируем обе стороны!

        return employeeRepository.save(employee);
        // Hibernate сделает INSERT при commit транзакции
    }

    @Transactional
    public void raiseAllSalaries(Long departmentId, BigDecimal percent) {
        // Bulk update — эффективнее чем загружать и сохранять каждую сущность
        BigDecimal multiplier = BigDecimal.ONE.add(percent.divide(BigDecimal.valueOf(100)));
        employeeRepository.raiseSalaryInDepartment(departmentId, multiplier);
    }

    @Transactional
    public void transferEmployee(Long employeeId, Long newDeptId) {
        Employee employee = employeeRepository.findById(employeeId).orElseThrow();
        Department newDept = departmentRepository.findById(newDeptId).orElseThrow();

        employee.getDepartment().removeEmployee(employee);
        newDept.addEmployee(employee);
        // Hibernate обнаружит изменения (dirty checking) и сгенерирует UPDATE
        // save() вызывать не нужно для managed entities!
    }
}
```

## Propagation — поведение при вложенных транзакциях

```java
// REQUIRED (дефолт) — использует существующую, или создаёт новую
@Transactional(propagation = Propagation.REQUIRED)

// REQUIRES_NEW — всегда создаёт новую, текущую приостанавливает
// Полезно: аудит-логи, которые должны сохраниться даже при rollback основного
@Transactional(propagation = Propagation.REQUIRES_NEW)

// SUPPORTS — если есть транзакция — участвует, нет — без транзакции
@Transactional(propagation = Propagation.SUPPORTS)

// NOT_SUPPORTED — не участвует в транзакциях
@Transactional(propagation = Propagation.NOT_SUPPORTED)

// MANDATORY — должна быть существующая, иначе exception
@Transactional(propagation = Propagation.MANDATORY)

// NEVER — не должно быть транзакции, иначе exception
@Transactional(propagation = Propagation.NEVER)

// NESTED — создаёт savepoint внутри текущей транзакции
@Transactional(propagation = Propagation.NESTED)
```

## Уровни изоляции

```java
@Transactional(isolation = Isolation.READ_COMMITTED)    // дефолт PostgreSQL
@Transactional(isolation = Isolation.REPEATABLE_READ)
@Transactional(isolation = Isolation.SERIALIZABLE)
```

## Rollback — когда транзакция откатывается

```java
// По умолчанию: rollback только на RuntimeException и Error
// Checked exceptions НЕ вызывают rollback!

// Явно указать что откатывать
@Transactional(rollbackFor = Exception.class)       // все exceptions
@Transactional(rollbackFor = {MyException.class, AnotherException.class})

// Явно указать что НЕ откатывать
@Transactional(noRollbackFor = BusinessException.class)
```

## Самовызов — главная ловушка @Transactional

```java
@Service
public class OrderService {

    @Transactional
    public void processOrder(Long orderId) {
        // ...
        this.sendNotification(orderId);  // ❌ САМОВЫЗОВ — @Transactional не работает!
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void sendNotification(Long orderId) {
        // Думаешь что тут новая транзакция? НЕТ!
        // @Transactional работает через прокси.
        // Вызов через this обходит прокси → аннотация игнорируется!
    }
}

// ✅ Решения:
// 1. Вынести метод в отдельный @Service
// 2. Инжектировать сам себя (ApplicationContext.getBean или @Autowired self)
// 3. Использовать AopContext.currentProxy()
```

---

# ЧАСТЬ 7: ПРОЕКЦИИ И DTO

## Зачем нужны проекции

Сущности тянут все поля. Если нужен только id + name — зачем грузить salary, hiredAt, relations?

**Правило:** Никогда не возвращай Entity из REST-контроллера напрямую. Только DTO.  
Причины: безопасность (лишние поля), производительность, избежание LazyInit в контроллере.

## Способ 1: Interface-based Projection (Spring Data)

```java
// Просто интерфейс — Spring Data генерирует реализацию
public interface EmployeeSummary {
    Long getId();
    String getName();
    BigDecimal getSalary();

    // Вложенная проекция
    DepartmentInfo getDepartment();

    interface DepartmentInfo {
        String getName();
    }

    // Вычисляемые поля через SpEL
    @Value("#{target.name + ' (' + target.salary + ')'}")
    String getDisplayName();
}

// В репозитории
List<EmployeeSummary> findByActiveTrue();
// Spring Data сгенерирует SELECT id, name, salary, dept.name FROM employees...
// без лишних полей!
```

## Способ 2: Class-based Projection (DTO)

```java
// Record (Java 16+) — идеально для DTO
public record EmployeeDTO(
    Long id,
    String name,
    String email,
    BigDecimal salary,
    String departmentName
) {}

// В репозитории — JPQL с new
@Query("SELECT new com.example.dto.EmployeeDTO(" +
       "e.id, e.name, e.email, e.salary, d.name) " +
       "FROM Employee e LEFT JOIN e.department d " +
       "WHERE e.active = true")
List<EmployeeDTO> findActiveSummaries();
```

## Способ 3: MapStruct — маппинг Entity → DTO

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.6.3</version>
</dependency>
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct-processor</artifactId>
    <version>1.6.3</version>
    <scope>provided</scope>
</dependency>
```

```java
// DTO
public record EmployeeResponse(Long id, String name, BigDecimal salary, String departmentName) {}

// Mapper — MapStruct генерирует реализацию во время компиляции
@Mapper(componentModel = "spring")  // делает Spring бином
public interface EmployeeMapper {

    @Mapping(source = "department.name", target = "departmentName")
    EmployeeResponse toResponse(Employee employee);

    List<EmployeeResponse> toResponseList(List<Employee> employees);

    // Обратный маппинг
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "active", constant = "true")
    @Mapping(target = "department", ignore = true)  // устанавливаем отдельно
    Employee toEntity(CreateEmployeeRequest request);
}

// В сервисе
@Service
public class EmployeeService {
    private final EmployeeRepository repository;
    private final EmployeeMapper mapper;

    public List<EmployeeResponse> findAll() {
        return mapper.toResponseList(
            repository.findActiveWithDepartment()  // JOIN FETCH!
        );
    }
}
```

---

# ЧАСТЬ 8: КЕШИРОВАНИЕ HIBERNATE

## Уровни кеша

```
L1 Cache (First-Level Cache)
  — Кеш сессии/EntityManager
  — Включён всегда, автоматически
  — Жизнь: одна транзакция
  — Гарантирует: один объект = одна ссылка в памяти внутри сессии

L2 Cache (Second-Level Cache)
  — Межсессионный кеш (Ehcache, Caffeine, Redis через Hazelcast)
  — Нужно настраивать явно
  — Жизнь: настраиваемая (TTL)
  — Подходит для: редко меняющихся справочников (статусы, категории, конфиги)

Query Cache
  — Кеш результатов запросов
  — Работает вместе с L2
  — Использовать осторожно — инвалидируется при любом UPDATE таблицы
```

## Настройка L2 кеша (Caffeine — для одного сервера)

```xml
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-jcache</artifactId>
</dependency>
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
```

```yaml
spring:
  jpa:
    properties:
      hibernate:
        cache:
          use_second_level_cache: true
          region.factory_class: org.hibernate.cache.jcache.JCacheRegionFactory
          use_query_cache: true
```

```java
// На сущности — пометить как кешируемую
@Entity
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)   // READ_ONLY если данные не меняются
public class Department {
    // ...
}

// В репозитории — кешировать запрос
@QueryHints(value = { @QueryHint(name = HINT_CACHEABLE, value = "true") })
List<Department> findAll();
```

## Когда использовать L2 кеш

✅ Справочники (статусы, типы, категории) — редко меняются, часто читаются  
✅ Конфигурационные данные  
❌ Пользовательские данные — часто меняются, инвалидация сложная  
❌ Данные требующие актуальности в реальном времени  
❌ В кластерном окружении без Redis — у каждого инстанса свой кеш, данные расходятся

---

# ЧАСТЬ 9: МИГРАЦИИ БАЗЫ ДАННЫХ

## Почему не ddl-auto=create/update в продакшене

```yaml
# ❌ ОПАСНО В ПРОДАКШЕНЕ
spring.jpa.hibernate.ddl-auto: update
# Hibernate сам меняет схему. Он может добавить столбец, но НИКОГДА не удалит.
# Нет истории изменений. Нет возможности откатить.
# Разные инстансы могут иметь разные схемы при параллельном старте.

# ✅ ПРАВИЛЬНО
spring.jpa.hibernate.ddl-auto: validate   # только проверяет соответствие схемы
# или
spring.jpa.hibernate.ddl-auto: none       # ничего не делает с схемой
```

Используй **Flyway** или **Liquibase** для миграций. Я рекомендую Flyway — проще.

## Flyway

```
src/main/resources/db/migration/
  V1__create_departments.sql
  V2__create_employees.sql
  V3__add_email_index.sql
  V4__add_profile_table.sql
```

Соглашение по именованию: `V{version}__{описание}.sql`

```sql
-- V1__create_departments.sql
CREATE TABLE departments (
    id     BIGSERIAL PRIMARY KEY,
    name   VARCHAR(100) NOT NULL UNIQUE,
    budget NUMERIC(12, 2)
);

-- V2__create_employees.sql
CREATE TABLE employees (
    id            BIGSERIAL PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(255) NOT NULL UNIQUE,
    salary        NUMERIC(10, 2) NOT NULL,
    hired_at      DATE NOT NULL,
    is_active     BOOLEAN NOT NULL DEFAULT TRUE,
    department_id BIGINT REFERENCES departments(id),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT chk_salary_positive CHECK (salary > 0)
);

CREATE INDEX idx_employees_email ON employees (email);
CREATE INDEX idx_employees_department ON employees (department_id);

-- V3__add_manager_to_employees.sql
ALTER TABLE employees ADD COLUMN manager_id BIGINT REFERENCES employees(id);
CREATE INDEX idx_employees_manager ON employees (manager_id);
```

Flyway создаёт таблицу `flyway_schema_history` и отслеживает примененные миграции. Версии применяются по порядку, каждая — один раз.

## Безопасные операции в миграциях

```sql
-- ✅ Безопасно (не блокирует)
ALTER TABLE employees ADD COLUMN score INT DEFAULT 0;
CREATE INDEX CONCURRENTLY idx_new ON employees (salary);
ALTER TABLE employees ADD COLUMN notes TEXT;

-- ⚠️ Блокирует таблицу (делай в окно обслуживания или ночью)
ALTER TABLE employees ADD COLUMN score INT NOT NULL;    -- без дефолта = блокировка
ALTER TABLE employees ALTER COLUMN salary TYPE BIGINT;  -- изменение типа
ALTER TABLE employees DROP COLUMN old_field;            -- удаление столбца

-- Безопасный способ добавить NOT NULL без дефолта в большую таблицу:
-- Шаг 1: добавить nullable
ALTER TABLE employees ADD COLUMN priority INT;
-- Шаг 2: заполнить (батчами если таблица большая)
UPDATE employees SET priority = 0;
-- Шаг 3: поставить NOT NULL
ALTER TABLE employees ALTER COLUMN priority SET NOT NULL;
```

---

# ЧАСТЬ 10: ПРОДАКШЕН — МОНИТОРИНГ И ЧАСТЫЕ ОШИБКИ

## Пул соединений — HikariCP

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      # Формула: (number_of_cores * 2) + effective_spindle_count
      # Для PostgreSQL рекомендация: не более 100 на инстанс
      minimum-idle: 5
      connection-timeout: 30000      # время ожидания соединения из пула
      idle-timeout: 600000           # через сколько удалять idle соединение
      max-lifetime: 1800000          # максимальное время жизни соединения
      leak-detection-threshold: 5000 # логировать если соединение занято > 5 сек
```

Мониторинг пула через Actuator:
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, metrics
```

```
GET /actuator/metrics/hikaricp.connections.active
GET /actuator/metrics/hikaricp.connections.pending
```

## Логирование SQL в продакшене

В продакшене `show_sql=true` — слишком шумно. Используй **datasource-proxy**:

```xml
<dependency>
    <groupId>net.ttddyy</groupId>
    <artifactId>datasource-proxy</artifactId>
    <version>1.10.0</version>
</dependency>
```

Или подключи **p6spy** — логирует реальные SQL с параметрами.

## ТОП-10 ошибок джунов с Hibernate

### 1. Использование FetchType.EAGER везде
```java
// ❌ — тянет всё всегда, даже когда не нужно
@ManyToOne(fetch = FetchType.EAGER)  // "фикс" LazyInitializationException
```

### 2. Изменение managed entity без вызова save()
```java
// ❌ НЕПОНИМАНИЕ: думает что нужно вызвать save()
@Transactional
public void updateName(Long id, String newName) {
    Employee e = repository.findById(id).orElseThrow();
    e.setName(newName);
    repository.save(e);  // save() здесь лишний — Hibernate и так сделает UPDATE
}                        // но и не сломает — просто избыточно

// Хуже — не понимает что managed entity обновляется автоматически при commit
```

### 3. Открытие транзакции в контроллере
```java
// ❌ Транзакция должна быть в Service, не в Controller
@RestController
public class EmployeeController {
    @Transactional  // НЕПРАВИЛЬНО — контроллер не должен управлять транзакциями
    public ResponseEntity<Employee> create(...) { ... }
}
```

### 4. Equals/HashCode через все поля
```java
// ❌ Если включать все поля в equals/hashCode — Set<Employee> будет вести себя непредсказуемо
//    после изменения любого поля
@EqualsAndHashCode    // Lombok по умолчанию — все поля

// ✅ Только по PK (или по business key)
@EqualsAndHashCode(of = "id")
```

### 5. toString() включает lazy relations
```java
// ❌ Вызов toString() (например, в логах) загрузит все lazy relations
@ToString   // Lombok по умолчанию — все поля

// ✅
@ToString(exclude = {"department", "projects", "employees"})
```

### 6. Возврат Entity из сервиса без маппинга в DTO
```java
// ❌
public Employee getEmployee(Long id) {
    return repository.findById(id).orElseThrow();
    // Lazy relations будут доступны только внутри транзакции.
    // После выхода из метода — LazyInitializationException в контроллере.
}

// ✅
public EmployeeDTO getEmployee(Long id) {
    Employee e = repository.findWithDepartmentById(id).orElseThrow();
    return mapper.toDTO(e);  // маппим ВНУТРИ транзакции
}
```

### 7. Массовое обновление через find + set + save в цикле
```java
// ❌ Для 1000 сотрудников — 1001 запрос
List<Employee> employees = repository.findByDepartmentId(deptId);
for (Employee e : employees) {
    e.setSalary(e.getSalary().multiply(BigDecimal.valueOf(1.1)));
    repository.save(e);  // N UPDATE запросов
}

// ✅ Один UPDATE
@Modifying
@Query("UPDATE Employee e SET e.salary = e.salary * 1.1 WHERE e.department.id = :deptId")
int raiseSalaries(@Param("deptId") Long deptId);
```

### 8. Хранение транзакционного состояния в полях сервиса
```java
// ❌ Сервисы — синглтоны в Spring! Поля shared между всеми запросами
@Service
public class OrderService {
    private List<Order> currentOrders;  // ❌ НЕ ДЕЛАЙ ТАК

    @Transactional
    public void process() {
        currentOrders = repository.findAll();
        // ... эти данные увидят все потоки!
    }
}
```

### 9. Игнорирование returnValue от @Modifying
```java
// @Modifying возвращает количество изменённых строк — логируй или проверяй
@Transactional
public void deleteInactiveDepartmentMembers(Long deptId) {
    int deleted = employeeRepository.deleteByDepartmentIdAndActiveFalse(deptId);
    log.info("Deleted {} inactive employees from dept {}", deleted, deptId);
}
```

### 10. ddl-auto=update или create в продакшене (разобрали выше)

---

## Шаблон сервиса — итоговая структура

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)  // дефолт для всего сервиса — только чтение
@Slf4j
public class EmployeeService {

    private final EmployeeRepository employeeRepository;
    private final DepartmentRepository departmentRepository;
    private final EmployeeMapper mapper;

    public List<EmployeeResponse> findAll() {
        return mapper.toResponseList(
            employeeRepository.findActiveWithDepartment()  // JOIN FETCH
        );
    }

    public EmployeeResponse findById(Long id) {
        return employeeRepository.findWithDepartmentById(id)
            .map(mapper::toResponse)
            .orElseThrow(() -> new EntityNotFoundException("Employee not found: " + id));
    }

    public Page<EmployeeResponse> findPaginated(int page, int size) {
        return employeeRepository.findByActiveTrue(PageRequest.of(page, size, Sort.by("name")))
            .map(mapper::toResponse);
    }

    @Transactional
    public EmployeeResponse create(CreateEmployeeRequest request) {
        if (employeeRepository.existsByEmail(request.getEmail())) {
            throw new DuplicateEmailException(request.getEmail());
        }

        Department dept = departmentRepository.findById(request.getDepartmentId())
            .orElseThrow(() -> new EntityNotFoundException("Department not found"));

        Employee employee = mapper.toEntity(request);
        dept.addEmployee(employee);

        Employee saved = employeeRepository.save(employee);
        log.info("Created employee: id={}, email={}", saved.getId(), saved.getEmail());
        return mapper.toResponse(saved);
    }

    @Transactional
    public EmployeeResponse update(Long id, UpdateEmployeeRequest request) {
        Employee employee = employeeRepository.findById(id)
            .orElseThrow(() -> new EntityNotFoundException("Employee not found: " + id));

        mapper.updateEntity(request, employee);  // MapStruct обновляет поля
        // save() не нужен — Hibernate отследит изменения (dirty checking)

        return mapper.toResponse(employee);
    }

    @Transactional
    public void deactivate(Long id) {
        Employee employee = employeeRepository.findById(id)
            .orElseThrow(() -> new EntityNotFoundException("Employee not found: " + id));
        employee.setActive(false);
        log.info("Deactivated employee: id={}", id);
    }
}
```

---

# ФИНАЛЬНЫЙ ЧЕКЛИСТ ДЖУНА

### Entity
- [ ] Все imports из `jakarta.persistence.*` (не `javax`)
- [ ] Все `@ManyToOne` и `@OneToOne` имеют `fetch = FetchType.LAZY`
- [ ] `@ToString` исключает lazy relations
- [ ] `@EqualsAndHashCode` только по `id`
- [ ] Для денег используется `BigDecimal`, а не `double`
- [ ] Для дат используется `OffsetDateTime`/`LocalDate`, а не `Date`
- [ ] Для enum в БД используется `@Enumerated(EnumType.STRING)`

### Repository
- [ ] Не возвращаем Entity из API — только DTO/проекции
- [ ] N+1 обнаружен и устранён через `JOIN FETCH` или `@EntityGraph`
- [ ] Массовые операции через `@Modifying @Query`, не через цикл

### Service
- [ ] `@Transactional` на уровне сервиса, не контроллера
- [ ] `readOnly = true` для read-методов
- [ ] Нет самовызовов с `@Transactional`
- [ ] DTO маппинг происходит внутри транзакции

### Конфигурация
- [ ] `open-in-view: false` в application.yml
- [ ] `ddl-auto: validate` или `none` в продакшене
- [ ] Пароли через environment переменные, не хардкод
- [ ] Flyway/Liquibase для миграций
- [ ] HikariCP настроен явно

---

> **От тех лида напоследок:**  
> Hibernate — мощный инструмент. Большинство проблем от того, что разработчик  
> не видит генерируемый SQL. Включи `show_sql=true` на время обучения,  
> смотри что происходит в БД при каждом вызове,  
> и никогда не выключай это понимание — даже когда перейдёшь на уровень синьора.
