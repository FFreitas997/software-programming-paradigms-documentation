# Functional Programming

## 1. Definition

**Functional programming (FP)** is a paradigm that treats computation as the evaluation of **mathematical functions** and avoids changing state or mutable data.

In FP you describe **what** to compute (using expressions and function composition), rather than **how** to compute it step by step. The word "functional" comes from mathematics: a function maps inputs to outputs without any side effects.

Java has had growing functional support since **Java 8** (lambdas, streams, `Optional`, method references, `java.util.function.*`).

---

## 2. Core Concepts

### 2.1 Pure Functions

A **pure function** always returns the same output for the same input and has **no side effects** (does not modify external state, does not read from files, does not print to console, etc.).

```java
// Pure — depends only on its arguments
static int add(int a, int b) { return a + b; }

// Impure — reads from external state
static int total = 0;
static void addToTotal(int n) { total += n; } // side effect!
```

### 2.2 Immutability

FP prefers **immutable data** — once created, a value is never modified. Instead of modifying, you create new values.

```java
// Mutable (imperative style)
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
list.add(4); // mutates the list

// Immutable (functional style) — creates a new list
List<Integer> newList = new ArrayList<>(list);
newList.add(4);
// "list" is unchanged
```

In Java, use `final`, `List.of(...)`, `Collections.unmodifiableList(...)`, or records for immutability.

### 2.3 First-Class and Higher-Order Functions

**First-class functions** can be assigned to variables, passed as arguments, and returned from other functions.

A **higher-order function** is a function that takes another function as a parameter, or returns a function.

```java
import java.util.function.Function;

// First-class: assign to a variable
Function<Integer, Integer> square = x -> x * x;

// Higher-order: accepts a function parameter
static <T, R> List<R> map(List<T> list, Function<T, R> f) {
    List<R> result = new ArrayList<>();
    for (T elem : list) result.add(f.apply(elem));
    return result;
}

List<Integer> squares = map(List.of(1, 2, 3, 4), square);
// [1, 4, 9, 16]
```

### 2.4 Lambda Expressions

A **lambda** is an anonymous function — a concise way to pass behaviour.

```java
// Full anonymous class (pre-Java 8)
Comparator<String> byLength = new Comparator<>() {
    @Override
    public int compare(String a, String b) { return a.length() - b.length(); }
};

// Lambda (Java 8+)
Comparator<String> byLength = (a, b) -> a.length() - b.length();
```

### 2.5 Method References

A shorthand for lambdas that call existing methods:

```java
List<String> names = List.of("Alice", "Bob", "Charlie");

// Lambda
names.forEach(name -> System.out.println(name));

// Method reference (equivalent)
names.forEach(System.out::println);
```

Types of method references:

| Type | Syntax | Example |
|---|---|---|
| Static method | `ClassName::methodName` | `Integer::parseInt` |
| Instance method (bound) | `instance::methodName` | `"hello"::toUpperCase` |
| Instance method (unbound) | `ClassName::methodName` | `String::toUpperCase` |
| Constructor | `ClassName::new` | `ArrayList::new` |

### 2.6 Function Composition

**Composing** functions means combining them so the output of one becomes the input of another.

```java
import java.util.function.Function;

Function<Integer, Integer> times2 = x -> x * 2;
Function<Integer, Integer> plus3  = x -> x + 3;

// andThen: first times2, then plus3
Function<Integer, Integer> times2ThenPlus3 = times2.andThen(plus3);

// compose: first plus3, then times2
Function<Integer, Integer> plus3ThenTimes2 = times2.compose(plus3);

System.out.println(times2ThenPlus3.apply(5)); // (5*2)+3 = 13
System.out.println(plus3ThenTimes2.apply(5)); // (5+3)*2 = 16
```

### 2.7 Closures

A **closure** is a function that captures variables from its enclosing scope.

```java
static Runnable makeCounter(int start) {
    // "count" is captured — but must be effectively final in Java
    int[] count = {start};
    return () -> System.out.println("Count: " + count[0]++);
}

Runnable c = makeCounter(0);
c.run(); // Count: 0
c.run(); // Count: 1
```

### 2.8 Streams (Lazy Functional Pipelines)

`java.util.stream.Stream` provides a **pipeline** of operations on collections in a functional style:

- **Intermediate operations** (lazy): `map`, `filter`, `flatMap`, `distinct`, `sorted`, `limit`, `peek`
- **Terminal operations** (eager): `collect`, `forEach`, `reduce`, `count`, `findFirst`, `anyMatch`

```java
import java.util.List;
import java.util.stream.Collectors;

List<String> names = List.of("Alice", "Bob", "Charlie", "Dave", "Eve");

List<String> result = names.stream()
    .filter(n -> n.length() > 3)         // keep names longer than 3 chars
    .map(String::toUpperCase)            // transform to upper case
    .sorted()                            // sort alphabetically
    .collect(Collectors.toList());       // terminate — collect to list

System.out.println(result); // [ALICE, CHARLIE, DAVE]
```

### 2.9 map, filter, reduce

These three operations form the backbone of functional data transformation:

```java
import java.util.List;
import java.util.stream.Collectors;

List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// map — transform each element
List<Integer> doubled = numbers.stream()
    .map(n -> n * 2)
    .collect(Collectors.toList());
// [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

// filter — keep elements matching a predicate
List<Integer> evens = numbers.stream()
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList());
// [2, 4, 6, 8, 10]

// reduce — aggregate all elements into one value
int sum = numbers.stream()
    .reduce(0, Integer::sum);
// 55
```

### 2.10 Optional — Avoiding null

`Optional<T>` is a container that may or may not hold a value, replacing the error-prone `null`.

```java
import java.util.Optional;

Optional<String> maybeName = Optional.of("Alice");
Optional<String> empty     = Optional.empty();

// Safe access
String upper = maybeName
    .map(String::toUpperCase)
    .orElse("unknown");
// "ALICE"

String fallback = empty
    .map(String::toUpperCase)
    .orElse("unknown");
// "unknown"
```

### 2.11 Currying and Partial Application

**Currying** transforms a function that takes multiple arguments into a chain of functions each taking one argument.

```java
import java.util.function.Function;

// Curried add: add(a)(b) == a + b
Function<Integer, Function<Integer, Integer>> add =
    a -> b -> a + b;

Function<Integer, Integer> add5 = add.apply(5); // partial application
System.out.println(add5.apply(3));  // 8
System.out.println(add5.apply(10)); // 15
```

### 2.12 Recursion over Iteration

FP prefers recursion to express repetition, because it avoids mutable loop variables.

```java
// Recursive sum (functional style)
static int sum(List<Integer> list) {
    if (list.isEmpty()) return 0;
    return list.get(0) + sum(list.subList(1, list.size()));
}
```

> ⚠️ Java does not optimise tail recursion. Use streams or iteration for large inputs to avoid stack overflow.

### 2.13 Functional Interfaces in java.util.function

| Interface | Signature | Description |
|---|---|---|
| `Function<T,R>` | `R apply(T t)` | Maps T → R |
| `BiFunction<T,U,R>` | `R apply(T t, U u)` | Maps (T, U) → R |
| `Predicate<T>` | `boolean test(T t)` | T → boolean |
| `Consumer<T>` | `void accept(T t)` | Consumes T, returns void |
| `Supplier<T>` | `T get()` | Provides T |
| `UnaryOperator<T>` | `T apply(T t)` | T → T (same type) |
| `BinaryOperator<T>` | `T apply(T t1, T t2)` | (T, T) → T |

---

## 3. Java Examples

### Example 1 — Processing a list of orders with streams

```java
import java.util.*;
import java.util.stream.*;

record Order(String product, int quantity, double unitPrice) {
    double total() { return quantity * unitPrice; }
}

public class OrderProcessing {

    public static void main(String[] args) {
        List<Order> orders = List.of(
            new Order("Laptop",  2, 999.99),
            new Order("Mouse",   5,  29.99),
            new Order("Monitor", 1, 349.99),
            new Order("Keyboard",3,  79.99)
        );

        // Total revenue
        double revenue = orders.stream()
            .mapToDouble(Order::total)
            .sum();
        System.out.printf("Total revenue: $%.2f%n", revenue);

        // Most expensive single product
        orders.stream()
            .max(Comparator.comparingDouble(Order::unitPrice))
            .ifPresent(o -> System.out.println("Most expensive: " + o.product()));

        // Products costing more than $100
        List<String> expensive = orders.stream()
            .filter(o -> o.unitPrice() > 100)
            .map(Order::product)
            .sorted()
            .collect(Collectors.toList());
        System.out.println("Expensive products: " + expensive);
    }
}
```

### Example 2 — Function composition pipeline

```java
import java.util.function.*;

public class TextPipeline {

    public static void main(String[] args) {
        Function<String, String> trim       = String::trim;
        Function<String, String> toUpper    = String::toUpperCase;
        Function<String, String> addBrackets = s -> "[" + s + "]";

        Function<String, String> pipeline = trim
            .andThen(toUpper)
            .andThen(addBrackets);

        List.of("  hello ", " world", "  java  ").stream()
            .map(pipeline)
            .forEach(System.out::println);
        // [HELLO]
        // [WORLD]
        // [JAVA]
    }
}
```

### Example 3 — Custom functional pipeline (map / filter / reduce from scratch)

```java
import java.util.*;
import java.util.function.*;

public class FunctionalUtils {

    static <T, R> List<R> map(List<T> list, Function<T, R> f) {
        List<R> result = new ArrayList<>();
        for (T elem : list) result.add(f.apply(elem));
        return Collections.unmodifiableList(result);
    }

    static <T> List<T> filter(List<T> list, Predicate<T> p) {
        List<T> result = new ArrayList<>();
        for (T elem : list) if (p.test(elem)) result.add(elem);
        return Collections.unmodifiableList(result);
    }

    static <T> T reduce(List<T> list, T identity, BinaryOperator<T> op) {
        T result = identity;
        for (T elem : list) result = op.apply(result, elem);
        return result;
    }

    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6);

        List<Integer> evens = filter(numbers, n -> n % 2 == 0);
        List<Integer> doubled = map(evens, n -> n * 2);
        int total = reduce(doubled, 0, Integer::sum);

        System.out.println("Evens doubled and summed: " + total); // 24
    }
}
```

### Example 4 — Memoisation (caching pure function results)

```java
import java.util.*;
import java.util.function.*;

public class Memoize {

    static <T, R> Function<T, R> memoize(Function<T, R> fn) {
        Map<T, R> cache = new HashMap<>();
        return input -> cache.computeIfAbsent(input, fn);
    }

    public static void main(String[] args) {
        Function<Integer, Long> fib = null;

        // Use array trick to allow self-reference in lambda
        Function<Integer, Long>[] fibRef = new Function[1];
        fibRef[0] = memoize(n -> {
            if (n <= 1) return (long) n;
            return fibRef[0].apply(n - 1) + fibRef[0].apply(n - 2);
        });

        System.out.println(fibRef[0].apply(40)); // 102334155 (fast!)
    }
}
```

---

## 4. Advantages & Trade-offs

| ✅ Advantages | ⚠️ Trade-offs |
|---|---|
| Pure functions are easy to test (no mocks needed) | Steeper learning curve |
| Immutability eliminates many concurrency bugs | More memory allocations (new objects instead of mutation) |
| Composability — build complex pipelines from small parts | Java is not a pure FP language (verbose boilerplate) |
| Predictable and easy to reason about | Deep recursion can cause stack overflows in Java |
| Lazy evaluation (streams) improves efficiency | Debugging pipelines can be harder than step-by-step code |

---

## 5. Relationship to Other Paradigms

- Functional and **imperative** programming are often considered opposites.
- Java enables a **mixed** style: OOP structure with FP inside methods (streams, lambdas).
- **Reactive** programming is built on top of FP concepts (data streams, immutability).

---

*Back to [README](../README.md)*
