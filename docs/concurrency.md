# Concurrency

## 1. Definition

**Concurrency** is the ability of a program to manage multiple tasks that *overlap in time*.

A concurrent program structures its work so that different parts can be **in progress simultaneously**, even on a single CPU core (through interleaving). If multiple CPU cores are available, some tasks may truly execute in **parallel**.

Concurrency is not the same as parallelism:
- **Concurrency** — dealing with many things at once (structure / design).
- **Parallelism** — doing many things at once (execution / hardware).

Java has first-class concurrency support through `java.lang` (threads), `java.util.concurrent`, and (since Java 21) virtual threads.

---

## 2. Core Concepts

### 2.1 Thread

A **thread** is the smallest unit of execution scheduled by the operating system.
Every Java program has at least one thread: the **main thread**.

```java
// Creating a thread by extending Thread
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running in: " + Thread.currentThread().getName());
    }
}

new MyThread().start(); // starts the thread
```

```java
// Creating a thread with a Runnable (preferred — separates task from thread)
Thread t = new Thread(() -> System.out.println("Runnable thread"));
t.start();
```

### 2.2 Thread Lifecycle

```
NEW → RUNNABLE → RUNNING → BLOCKED/WAITING/TIMED_WAITING → TERMINATED
```

| State | Description |
|---|---|
| `NEW` | Thread created, not yet started |
| `RUNNABLE` | Ready to run (may or may not be on CPU) |
| `BLOCKED` | Waiting to acquire a monitor lock |
| `WAITING` | Indefinitely waiting (e.g., `Object.wait()`) |
| `TIMED_WAITING` | Waiting for a specified time (`Thread.sleep()`) |
| `TERMINATED` | Finished execution |

### 2.3 Race Condition

A **race condition** occurs when two or more threads access shared mutable data concurrently and at least one access is a write. The result depends on the order of execution, leading to **non-deterministic bugs**.

```java
class Counter {
    private int count = 0;
    void increment() { count++; } // NOT thread-safe: read-modify-write is not atomic
    int get()        { return count; }
}
```

### 2.4 Synchronisation

Java uses the `synchronized` keyword to ensure only one thread executes a block at a time (mutual exclusion via **monitor locks**).

```java
class SafeCounter {
    private int count = 0;

    synchronized void increment() { count++; } // only one thread at a time
    synchronized int get()        { return count; }
}
```

### 2.5 Visibility — volatile

The `volatile` keyword guarantees that writes to a variable are immediately visible to all threads (without full synchronisation overhead).

```java
class FlagExample {
    private volatile boolean running = true;

    void stop() { running = false; }

    void run() {
        while (running) {
            // work...
        }
    }
}
```

### 2.6 Deadlock

A **deadlock** occurs when two or more threads are each waiting for a lock held by the other — they block each other forever.

```java
Object lockA = new Object();
Object lockB = new Object();

Thread t1 = new Thread(() -> {
    synchronized (lockA) {
        synchronized (lockB) { /* work */ }   // waits for lockB
    }
});

Thread t2 = new Thread(() -> {
    synchronized (lockB) {
        synchronized (lockA) { /* work */ }   // waits for lockA
    }
});
// t1 holds A, waits for B; t2 holds B, waits for A → DEADLOCK
```

**Prevention**: always acquire locks in the same global order.

### 2.7 Livelock and Starvation

- **Livelock**: threads are not blocked but continuously change state in response to each other without making progress.
- **Starvation**: a thread never gets CPU time because higher-priority threads always run first.

### 2.8 Atomic Operations

`java.util.concurrent.atomic` provides **lock-free** thread-safe primitives using CPU compare-and-swap (CAS) instructions.

```java
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet(); // thread-safe, no locking
```

### 2.9 Executor Framework

Instead of managing raw threads, use the **Executor** framework for thread pooling:

```java
import java.util.concurrent.*;

ExecutorService executor = Executors.newFixedThreadPool(4);

executor.submit(() -> System.out.println("Task 1"));
executor.submit(() -> System.out.println("Task 2"));

executor.shutdown();
executor.awaitTermination(10, TimeUnit.SECONDS);
```

Types of executors:
| Factory method | Pool type |
|---|---|
| `newSingleThreadExecutor()` | One thread, tasks queued |
| `newFixedThreadPool(n)` | Fixed n threads |
| `newCachedThreadPool()` | Grows and shrinks on demand |
| `newScheduledThreadPool(n)` | Delayed / periodic tasks |
| `newVirtualThreadPerTaskExecutor()` | Virtual threads (Java 21+) |

### 2.10 Future and Callable

`Future<T>` represents the result of an asynchronous computation.
`Callable<T>` is like `Runnable` but can return a value and throw checked exceptions.

```java
ExecutorService exec = Executors.newFixedThreadPool(2);

Future<Integer> future = exec.submit(() -> {
    Thread.sleep(1000);
    return 42;
});

// Do other work here...

int result = future.get(); // blocks until done
System.out.println("Result: " + result); // 42
exec.shutdown();
```

### 2.11 CompletableFuture

`CompletableFuture<T>` (Java 8+) is a powerful non-blocking, composable future:

```java
import java.util.concurrent.CompletableFuture;

CompletableFuture<String> cf = CompletableFuture
    .supplyAsync(() -> fetchUserFromDB(1))         // async step 1
    .thenApply(user -> enrichWithProfile(user))    // async step 2
    .thenApply(user -> user.getName().toUpperCase())
    .exceptionally(ex -> "UNKNOWN");              // error handling

cf.thenAccept(System.out::println).join();
```

### 2.12 Locks (java.util.concurrent.locks)

`ReentrantLock` offers more flexibility than `synchronized` (try-lock, timed lock, interruptible lock):

```java
import java.util.concurrent.locks.ReentrantLock;

class SafeAccount {
    private double balance;
    private final ReentrantLock lock = new ReentrantLock();

    void deposit(double amount) {
        lock.lock();
        try {
            balance += amount;
        } finally {
            lock.unlock(); // always release in finally
        }
    }
}
```

`ReadWriteLock` allows multiple concurrent readers but exclusive writers:

```java
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

ReadWriteLock rwLock = new ReentrantReadWriteLock();

// Reader (multiple can proceed simultaneously)
rwLock.readLock().lock();
try { /* read shared data */ }
finally { rwLock.readLock().unlock(); }

// Writer (exclusive)
rwLock.writeLock().lock();
try { /* write shared data */ }
finally { rwLock.writeLock().unlock(); }
```

### 2.13 Thread-Safe Collections

`java.util.concurrent` provides thread-safe collection implementations:

| Class | Description |
|---|---|
| `ConcurrentHashMap` | Thread-safe map, high-concurrency |
| `CopyOnWriteArrayList` | Safe for frequent reads, occasional writes |
| `BlockingQueue` | Producer–consumer queue with blocking |
| `ConcurrentLinkedQueue` | Lock-free linked queue |

### 2.14 Semaphore, CountDownLatch, CyclicBarrier

```java
// Semaphore — limits concurrent access to a resource
Semaphore semaphore = new Semaphore(3); // allow 3 concurrent threads
semaphore.acquire();
try { /* use resource */ }
finally { semaphore.release(); }

// CountDownLatch — wait for N events to happen
CountDownLatch latch = new CountDownLatch(3);
// Each worker calls latch.countDown() when done
latch.await(); // main thread waits until count reaches 0

// CyclicBarrier — wait for N threads to reach the same point
CyclicBarrier barrier = new CyclicBarrier(3, () -> System.out.println("All arrived!"));
// Each thread calls barrier.await()
```

### 2.15 Virtual Threads (Java 21+)

**Virtual threads** are lightweight threads managed by the JVM (not the OS). They allow millions of concurrent tasks without the overhead of OS threads.

```java
// Java 21+
Thread vt = Thread.ofVirtual().start(() -> {
    System.out.println("Virtual thread: " + Thread.currentThread().isVirtual());
});

// With executor
try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) {
        exec.submit(() -> doWork());
    }
}
```

---

## 3. Java Examples

### Example 1 — Producer–Consumer with BlockingQueue

```java
import java.util.concurrent.*;

public class ProducerConsumer {

    static final BlockingQueue<Integer> queue = new LinkedBlockingQueue<>(10);

    static class Producer implements Runnable {
        @Override
        public void run() {
            for (int i = 0; i < 20; i++) {
                try {
                    queue.put(i);
                    System.out.println("Produced: " + i);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }
        }
    }

    static class Consumer implements Runnable {
        @Override
        public void run() {
            int received = 0;
            while (received < 20) {
                try {
                    int item = queue.take();
                    System.out.println("Consumed: " + item);
                    received++;
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread producer = new Thread(new Producer());
        Thread consumer = new Thread(new Consumer());
        producer.start();
        consumer.start();
        producer.join();
        consumer.join();
    }
}
```

### Example 2 — CompletableFuture pipeline

```java
import java.util.concurrent.*;

public class AsyncPipeline {

    static String fetchUser(int id) throws InterruptedException {
        Thread.sleep(200); // simulate DB call
        return "User#" + id;
    }

    static String fetchOrders(String user) throws InterruptedException {
        Thread.sleep(300); // simulate HTTP call
        return user + " has 3 orders";
    }

    public static void main(String[] args) throws Exception {
        CompletableFuture<String> result = CompletableFuture
            .supplyAsync(() -> {
                try { return fetchUser(42); }
                catch (InterruptedException e) { throw new RuntimeException(e); }
            })
            .thenApplyAsync(user -> {
                try { return fetchOrders(user); }
                catch (InterruptedException e) { throw new RuntimeException(e); }
            })
            .thenApply(String::toUpperCase)
            .exceptionally(ex -> "Error: " + ex.getMessage());

        System.out.println(result.get()); // USER#42 HAS 3 ORDERS
    }
}
```

### Example 3 — Thread-safe bank account with ReentrantLock

```java
import java.util.concurrent.locks.ReentrantLock;

public class BankAccount {
    private double balance;
    private final ReentrantLock lock = new ReentrantLock();

    BankAccount(double initialBalance) {
        this.balance = initialBalance;
    }

    void deposit(double amount) {
        lock.lock();
        try {
            if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
            balance += amount;
        } finally {
            lock.unlock();
        }
    }

    boolean withdraw(double amount) {
        lock.lock();
        try {
            if (amount <= 0 || amount > balance) return false;
            balance -= amount;
            return true;
        } finally {
            lock.unlock();
        }
    }

    double getBalance() {
        lock.lock();
        try { return balance; }
        finally { lock.unlock(); }
    }

    public static void main(String[] args) throws InterruptedException {
        BankAccount account = new BankAccount(1000);
        ExecutorService exec = Executors.newFixedThreadPool(10);

        for (int i = 0; i < 100; i++) {
            exec.submit(() -> account.deposit(10));
            exec.submit(() -> account.withdraw(5));
        }

        exec.shutdown();
        exec.awaitTermination(10, java.util.concurrent.TimeUnit.SECONDS);
        System.out.println("Final balance: " + account.getBalance()); // 1500.0
    }
}
```

### Example 4 — ForkJoinPool for parallel computation

```java
import java.util.concurrent.*;

public class ParallelSum extends RecursiveTask<Long> {

    private static final int THRESHOLD = 1000;
    private final long[] array;
    private final int from, to;

    ParallelSum(long[] array, int from, int to) {
        this.array = array; this.from = from; this.to = to;
    }

    @Override
    protected Long compute() {
        if (to - from <= THRESHOLD) {
            long sum = 0;
            for (int i = from; i < to; i++) sum += array[i];
            return sum;
        }
        int mid = (from + to) / 2;
        ParallelSum left  = new ParallelSum(array, from, mid);
        ParallelSum right = new ParallelSum(array, mid,  to);
        left.fork();
        return right.compute() + left.join();
    }

    public static void main(String[] args) {
        long[] data = new long[10_000_000];
        for (int i = 0; i < data.length; i++) data[i] = i + 1;

        ForkJoinPool pool = new ForkJoinPool();
        long sum = pool.invoke(new ParallelSum(data, 0, data.length));
        System.out.println("Sum: " + sum); // 50000005000000
    }
}
```

---

## 4. Advantages & Trade-offs

| ✅ Advantages | ⚠️ Trade-offs |
|---|---|
| Better resource utilisation (especially I/O-bound tasks) | Race conditions, deadlocks are hard to debug |
| Improved responsiveness (UI stays alive) | Synchronisation overhead can reduce throughput |
| True parallelism on multi-core hardware | Increased complexity and cognitive load |
| Modern virtual threads enable massive concurrency | Testing concurrent code is inherently non-deterministic |

---

## 5. Relationship to Other Paradigms

- Concurrency is largely an **imperative / OOP** concern in Java.
- **Functional** programming (immutability, pure functions) greatly simplifies concurrent code.
- **Reactive** programming is a higher-level abstraction over concurrency, built on async data streams.

---

*Back to [README](../README.md)*
