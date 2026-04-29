# Reactive Programming

## 1. Definition

**Reactive programming** is a declarative, asynchronous paradigm centred on **data streams** and the **propagation of change**.

Instead of asking for data (pulling), you **subscribe** to a stream of data that pushes events to you as they occur. Reactive programs model everything — user events, database results, HTTP responses, timers — as observable streams that can be combined, filtered, and transformed.

The Reactive Manifesto (2013) describes reactive systems as being:
- **Responsive** — react to users (latency)
- **Resilient** — react to failure
- **Elastic** — react to load
- **Message-driven** — asynchronous message passing

In Java the main reactive libraries are **Project Reactor** (used by Spring WebFlux) and **RxJava**. Java 9 also introduced the `java.util.concurrent.Flow` API as a standard.

---

## 2. Core Concepts

### 2.1 Observable / Publisher

A **Publisher** is a source of data that emits items over time.

In Reactor:
- `Mono<T>` — emits **0 or 1** item then completes (or errors)
- `Flux<T>` — emits **0 to N** items then completes (or errors)

```java
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

Flux<Integer> numbers = Flux.just(1, 2, 3, 4, 5);
Mono<String>  name    = Mono.just("Alice");
```

### 2.2 Observer / Subscriber

A **Subscriber** consumes items emitted by a Publisher. It reacts to three signals:
- `onNext(T item)` — next item
- `onError(Throwable e)` — stream ended with error
- `onComplete()` — stream ended successfully

```java
numbers.subscribe(
    item  -> System.out.println("Next: " + item),
    error -> System.err.println("Error: " + error),
    ()    -> System.out.println("Completed!")
);
```

### 2.3 Subscription and Backpressure

When a Subscriber **subscribes**, the Publisher starts emitting.
**Backpressure** allows a Subscriber to signal to the Publisher how many items it can handle — preventing fast producers from overwhelming slow consumers.

```java
numbers.subscribe(new BaseSubscriber<>() {
    @Override
    protected void hookOnSubscribe(Subscription subscription) {
        request(2); // ask for 2 items initially
    }

    @Override
    protected void hookOnNext(Integer value) {
        System.out.println("Received: " + value);
        request(1); // ask for 1 more after each item
    }
});
```

### 2.4 Operators — Transforming Streams

Operators are pure-function transformations applied to a stream. They return a **new** stream without modifying the original.

Common operators:

| Operator | Purpose |
|---|---|
| `map` | Transform each element |
| `flatMap` | Map + flatten (async) |
| `filter` | Keep elements matching predicate |
| `reduce` | Aggregate to a single value |
| `merge` / `zip` | Combine multiple streams |
| `buffer` | Batch elements into lists |
| `window` | Create sub-streams of elements |
| `retry` | Re-subscribe on error |
| `timeout` | Error if no item within duration |
| `switchIfEmpty` | Fallback when stream is empty |
| `doOnNext` | Side effect without changing stream |
| `onErrorResume` | Fallback stream on error |
| `cache` | Cache items for late subscribers |
| `delayElements` | Delay each element by a duration |

### 2.5 Schedulers — Controlling Threading

Schedulers specify which thread pool a part of the pipeline runs on:

| Scheduler | Use case |
|---|---|
| `Schedulers.boundedElastic()` | Blocking I/O (DB, file, HTTP) |
| `Schedulers.parallel()` | CPU-intensive work |
| `Schedulers.single()` | Single-thread, ordered |
| `Schedulers.immediate()` | Current thread (synchronous) |

```java
Flux.range(1, 5)
    .publishOn(Schedulers.parallel())
    .map(i -> i * i)
    .subscribeOn(Schedulers.boundedElastic())
    .subscribe(System.out::println);
```

- `subscribeOn` — controls which thread the *source* runs on.
- `publishOn` — controls which thread downstream operators run on.

### 2.6 Cold vs. Hot Publishers

- **Cold** publisher: starts emitting from the beginning for each new subscriber (e.g., HTTP requests, file reads).
- **Hot** publisher: emits items regardless of subscribers; late subscribers miss past items (e.g., stock prices, mouse clicks).

```java
// Hot publisher
Sinks.Many<String> sink = Sinks.many().multicast().onBackpressureBuffer();
Flux<String> hotFlux = sink.asFlux();

hotFlux.subscribe(s -> System.out.println("Sub 1: " + s));
sink.tryEmitNext("a");
sink.tryEmitNext("b");

hotFlux.subscribe(s -> System.out.println("Sub 2: " + s)); // misses "a" and "b"
sink.tryEmitNext("c"); // both subscribers receive "c"
```

### 2.7 Error Handling

Reactive pipelines treat errors as first-class stream events:

```java
Flux.just("a", "b", "c")
    .map(s -> {
        if (s.equals("b")) throw new RuntimeException("Bad element");
        return s.toUpperCase();
    })
    .onErrorResume(ex -> Flux.just("FALLBACK"))   // replace stream on error
    .subscribe(System.out::println);
// A
// FALLBACK
```

Other error operators: `onErrorReturn`, `onErrorContinue`, `retry`, `retryWhen`.

### 2.8 Combining Streams

```java
Flux<String> flux1 = Flux.just("A", "B", "C");
Flux<String> flux2 = Flux.just("1", "2", "3");

// zip — pair corresponding elements
Flux.zip(flux1, flux2, (a, b) -> a + b)
    .subscribe(System.out::println); // A1, B2, C3

// merge — interleave two streams
Flux.merge(flux1, flux2)
    .subscribe(System.out::println); // A, B, C, 1, 2, 3 (order may vary)

// concat — sequential, one after the other
Flux.concat(flux1, flux2)
    .subscribe(System.out::println); // A, B, C, 1, 2, 3 (order guaranteed)
```

### 2.9 Context

Reactor's `Context` is an immutable map that flows **upstream** through the pipeline — similar to ThreadLocal but for reactive chains.

```java
Mono.deferContextual(ctx -> {
    String userId = ctx.get("userId");
    return Mono.just("Hello, " + userId);
})
.contextWrite(Context.of("userId", "Alice"))
.subscribe(System.out::println); // Hello, Alice
```

### 2.10 The Reactive Streams Specification

Java 9 standardised reactive streams via `java.util.concurrent.Flow`:

```java
import java.util.concurrent.Flow.*;

// Publisher<T>  — produces items
// Subscriber<T> — consumes items
// Subscription  — link between publisher and subscriber
// Processor<T,R>— is both Publisher and Subscriber
```

Project Reactor, RxJava, and Spring WebFlux all implement this spec.

---

## 3. Java Examples

### Example 1 — Basic Flux pipeline (Project Reactor)

```java
import reactor.core.publisher.Flux;

public class BasicFlux {
    public static void main(String[] args) {
        Flux.range(1, 10)
            .filter(n -> n % 2 == 0)        // keep even numbers
            .map(n -> n * n)                // square them
            .take(3)                        // take first 3
            .doOnNext(n -> System.out.println("Processing: " + n))
            .subscribe(
                n  -> System.out.println("Result: " + n),
                err-> System.err.println("Error: " + err),
                () -> System.out.println("Done!")
            );
        // Processing: 4  → Result: 4
        // Processing: 16 → Result: 16
        // Processing: 36 → Result: 36
        // Done!
    }
}
```

### Example 2 — Simulating async HTTP calls with Mono

```java
import reactor.core.publisher.Mono;
import reactor.core.scheduler.Schedulers;
import java.time.Duration;

public class AsyncHttp {

    static Mono<String> fetchUser(int id) {
        return Mono.fromCallable(() -> {
            Thread.sleep(100); // simulate latency
            return "{\"id\":" + id + ",\"name\":\"User" + id + "\"}";
        }).subscribeOn(Schedulers.boundedElastic());
    }

    static Mono<String> fetchOrders(String user) {
        return Mono.fromCallable(() -> {
            Thread.sleep(150);
            return "[order1, order2]";
        }).subscribeOn(Schedulers.boundedElastic());
    }

    public static void main(String[] args) throws InterruptedException {
        fetchUser(42)
            .flatMap(user -> fetchOrders(user).map(orders -> user + " orders: " + orders))
            .timeout(Duration.ofSeconds(5))
            .onErrorReturn("Error: timeout or other failure")
            .subscribe(System.out::println);

        Thread.sleep(1000); // wait for async work
    }
}
```

### Example 3 — Aggregating parallel calls with zip

```java
import reactor.core.publisher.Mono;
import reactor.core.scheduler.Schedulers;

public class ParallelCalls {

    record UserProfile(String name, String email) {}
    record UserOrders(int count) {}
    record UserDashboard(UserProfile profile, UserOrders orders) {}

    static Mono<UserProfile> getProfile(int id) {
        return Mono.fromCallable(() -> new UserProfile("Alice", "alice@example.com"))
                   .subscribeOn(Schedulers.boundedElastic());
    }

    static Mono<UserOrders> getOrders(int id) {
        return Mono.fromCallable(() -> new UserOrders(5))
                   .subscribeOn(Schedulers.boundedElastic());
    }

    public static void main(String[] args) throws InterruptedException {
        // Both calls happen in PARALLEL
        Mono.zip(getProfile(1), getOrders(1))
            .map(tuple -> new UserDashboard(tuple.getT1(), tuple.getT2()))
            .subscribe(d -> System.out.println(
                "Dashboard: " + d.profile().name() + " has " + d.orders().count() + " orders"));

        Thread.sleep(500);
    }
}
```

### Example 4 — Reactive retry with backoff

```java
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;
import java.time.Duration;
import java.util.concurrent.atomic.AtomicInteger;

public class RetryExample {

    static AtomicInteger attempts = new AtomicInteger(0);

    static Mono<String> unreliableService() {
        return Mono.fromCallable(() -> {
            int attempt = attempts.incrementAndGet();
            System.out.println("Attempt " + attempt);
            if (attempt < 3) throw new RuntimeException("Service unavailable");
            return "Success on attempt " + attempt;
        });
    }

    public static void main(String[] args) throws InterruptedException {
        unreliableService()
            .retryWhen(Retry.backoff(3, Duration.ofMillis(100)))
            .onErrorResume(ex -> Mono.just("Fallback after retries"))
            .subscribe(System.out::println);

        Thread.sleep(2000);
        // Attempt 1
        // Attempt 2
        // Attempt 3
        // Success on attempt 3
    }
}
```

### Example 5 — Java 9 Flow API (no external library)

```java
import java.util.concurrent.*;

public class FlowExample {

    public static void main(String[] args) throws InterruptedException {
        SubmissionPublisher<Integer> publisher = new SubmissionPublisher<>();

        Flow.Subscriber<Integer> subscriber = new Flow.Subscriber<>() {
            Flow.Subscription subscription;

            @Override public void onSubscribe(Flow.Subscription s) {
                subscription = s;
                s.request(Long.MAX_VALUE); // request all items
            }

            @Override public void onNext(Integer item) {
                System.out.println("Received: " + item);
            }

            @Override public void onError(Throwable t) {
                System.err.println("Error: " + t.getMessage());
            }

            @Override public void onComplete() {
                System.out.println("Stream completed.");
            }
        };

        publisher.subscribe(subscriber);

        for (int i = 1; i <= 5; i++) {
            publisher.submit(i);
        }

        publisher.close();
        Thread.sleep(100); // allow async delivery
    }
}
```

---

## 4. Advantages & Trade-offs

| ✅ Advantages | ⚠️ Trade-offs |
|---|---|
| Non-blocking I/O — efficient under high load | Steep learning curve (new mental model) |
| Built-in backpressure handles fast producers | Stack traces are hard to read |
| Composable pipelines for complex async flows | Debugging is difficult (events happen asynchronously) |
| Resilience patterns (retry, timeout, fallback) built in | Libraries like Reactor add dependencies |
| Works well with microservices and event-driven architecture | Not always the right tool (simple CRUD may not need it) |

---

## 5. Relationship to Other Paradigms

- Reactive is built on top of **functional** programming (immutable streams, pure transformations).
- It is a specialisation of **declarative** programming (you declare the pipeline, not the loop).
- It provides a high-level abstraction over Java's low-level **concurrency** primitives.

---

## 6. Key Libraries in the Java Ecosystem

| Library | Description |
|---|---|
| [Project Reactor](https://projectreactor.io) | `Mono` / `Flux`; used by Spring WebFlux |
| [RxJava](https://github.com/ReactiveX/RxJava) | `Observable` / `Single` / `Flowable` |
| [Mutiny](https://smallrye.io/smallrye-mutiny/) | Quarkus reactive library |
| `java.util.concurrent.Flow` | Standard Java 9 reactive-streams API |

---

*Back to [README](../README.md)*
