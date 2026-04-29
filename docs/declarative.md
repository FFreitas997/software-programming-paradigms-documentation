# Declarative Programming

## 1. Definition

**Declarative programming** is a paradigm where you describe **what** you want the result to be, rather than **how** to achieve it step by step.

You express the logic of a computation without specifying its control flow. The underlying engine or runtime figures out the steps to produce the desired result.

Well-known declarative languages / sublanguages include SQL, HTML, CSS, XSLT, regular expressions, and — within Java — the Streams API, Criteria API, and annotation-driven frameworks.

---

## 2. Core Concepts

### 2.1 What vs. How

| Style | Example | You specify |
|---|---|---|
| Imperative | `for` loops + mutations | *How* to iterate and filter |
| Declarative | SQL `SELECT … WHERE …` | *What* data you want |

```java
// Imperative — tells the machine HOW to find adults
List<String> adultNames = new ArrayList<>();
for (Person p : people) {
    if (p.getAge() >= 18) {
        adultNames.add(p.getName());
    }
}

// Declarative — tells the machine WHAT you want
List<String> adultNames = people.stream()
    .filter(p -> p.getAge() >= 18)
    .map(Person::getName)
    .collect(Collectors.toList());
```

### 2.2 Expressions over Statements

Declarative code tends to be built from **expressions** that return values, not **statements** that mutate state.

```java
// Statement-based (imperative)
int max;
if (a > b) {
    max = a;
} else {
    max = b;
}

// Expression-based (declarative — ternary)
int max = (a > b) ? a : b;
```

### 2.3 Referential Transparency

An expression is **referentially transparent** if it can be replaced by its value without changing the program's behaviour. This is a hallmark of declarative / functional styles.

```java
// Referentially transparent
int square(int x) { return x * x; }

// Not referentially transparent (depends on external state)
int counter = 0;
int nextId() { return counter++; }
```

### 2.4 DSLs — Domain-Specific Languages

Declarative APIs are often implemented as **internal DSLs** in Java — fluent builder APIs that read like a specification.

```java
// JPA Criteria API (declarative query)
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Employee> query = cb.createQuery(Employee.class);
Root<Employee> emp = query.from(Employee.class);

query.select(emp)
     .where(cb.greaterThan(emp.get("salary"), 50000))
     .orderBy(cb.asc(emp.get("lastName")));

List<Employee> result = em.createQuery(query).getResultList();
```

### 2.5 Annotations as Declarative Metadata

Java annotations let you declare *intent* without writing control flow:

```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    @NotNull
    @Size(min = 2, max = 50)
    private String name;
}
```

### 2.6 Lazy Evaluation

Declarative pipelines often support **laziness** — intermediate operations are not executed until a terminal operation is reached:

```java
Stream<Integer> stream = List.of(1, 2, 3, 4, 5).stream()
    .filter(n -> { System.out.println("filter " + n); return n > 2; })
    .map(n    -> { System.out.println("map "    + n); return n * 10; });

// Nothing printed yet — stream is lazy!
int first = stream.findFirst().orElse(-1);
// Only "filter 1", "filter 2", "filter 3", "map 3" are printed
```

### 2.7 Immutability

Declarative programs favour immutability — data flows from one transformation to the next without being modified in place.

### 2.8 Configuration as Code

Dependency injection frameworks like Spring treat bean configuration declaratively:

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return DataSourceBuilder.create()
            .url("jdbc:postgresql://localhost:5432/mydb")
            .username("admin")
            .password("secret")
            .build();
    }

    @Bean
    public UserService userService(UserRepository repo) {
        return new UserService(repo);
    }
}
```

---

## 3. Java Examples

### Example 1 — Streams as a declarative query language

```java
import java.util.*;
import java.util.stream.*;

record Product(String name, String category, double price) {}

public class DeclarativeQuery {

    public static void main(String[] args) {
        List<Product> products = List.of(
            new Product("Laptop",    "Electronics", 999.99),
            new Product("Headphones","Electronics", 149.99),
            new Product("Desk",      "Furniture",   349.99),
            new Product("Chair",     "Furniture",   199.99),
            new Product("Notebook",  "Stationery",    4.99)
        );

        // "Give me the total value per category for categories with total > $300"
        Map<String, Double> totals = products.stream()
            .collect(Collectors.groupingBy(
                Product::category,
                Collectors.summingDouble(Product::price)
            ));

        totals.entrySet().stream()
            .filter(e -> e.getValue() > 300)
            .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
            .forEach(e -> System.out.printf("%-15s $%.2f%n",
                                            e.getKey(), e.getValue()));
    }
}
// Electronics   $1149.98
// Furniture      $549.98
```

### Example 2 — Declarative validation with Bean Validation (JSR 380)

```java
import jakarta.validation.constraints.*;

public class RegistrationForm {

    @NotBlank(message = "Name is required")
    @Size(min = 2, max = 100)
    private String name;

    @Email(message = "Must be a valid email")
    @NotBlank
    private String email;

    @Min(value = 18, message = "Must be at least 18 years old")
    @Max(value = 120)
    private int age;

    @Pattern(regexp = "^(?=.*[A-Z])(?=.*\\d).{8,}$",
             message = "Password must be 8+ chars, contain a digit and an uppercase letter")
    private String password;
}
```

### Example 3 — Declarative routing with Spring MVC

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping
    public List<UserDto> getAll() {
        return userService.findAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<UserDto> getById(@PathVariable Long id) {
        return userService.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public UserDto create(@Valid @RequestBody CreateUserRequest request) {
        return userService.create(request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        userService.delete(id);
    }
}
```

### Example 4 — Declarative pipeline vs. imperative equivalent

```java
import java.util.*;
import java.util.stream.*;

public class ImperativeVsDeclarative {

    record Employee(String name, String department, double salary) {}

    public static void main(String[] args) {
        List<Employee> employees = List.of(
            new Employee("Alice", "Engineering", 95000),
            new Employee("Bob",   "Marketing",   70000),
            new Employee("Carol", "Engineering", 105000),
            new Employee("Dave",  "Marketing",   80000),
            new Employee("Eve",   "Engineering",  85000)
        );

        // --- Imperative ---
        Map<String, Double> imperativeAvg = new HashMap<>();
        Map<String, List<Double>> grouped = new HashMap<>();
        for (Employee e : employees) {
            grouped.computeIfAbsent(e.department(), k -> new ArrayList<>())
                   .add(e.salary());
        }
        for (Map.Entry<String, List<Double>> entry : grouped.entrySet()) {
            double avg = 0;
            for (double s : entry.getValue()) avg += s;
            avg /= entry.getValue().size();
            imperativeAvg.put(entry.getKey(), avg);
        }
        System.out.println("Imperative: " + imperativeAvg);

        // --- Declarative ---
        Map<String, Double> declarativeAvg = employees.stream()
            .collect(Collectors.groupingBy(
                Employee::department,
                Collectors.averagingDouble(Employee::salary)
            ));
        System.out.println("Declarative: " + declarativeAvg);
    }
}
```

---

## 4. Advantages & Trade-offs

| ✅ Advantages | ⚠️ Trade-offs |
|---|---|
| More readable — closer to natural language | Can be harder to debug (less control over execution) |
| Less boilerplate | Performance depends on the underlying engine |
| Easier to optimise (runtime can choose best strategy) | Requires learning the DSL / API |
| Naturally composable | Not all problems map cleanly to a declarative style |

---

## 5. Relationship to Other Paradigms

- **Functional** programming is a subset of declarative programming.
- **Reactive** programming is also declarative — you declare data flows, not imperative steps.
- Most Java applications combine **imperative OOP** structure with **declarative** inner expressions (streams, annotations).

---

*Back to [README](../README.md)*
