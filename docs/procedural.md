# Procedural Programming

## 1. Definition

**Procedural programming** is a refinement of imperative programming that organises code into **procedures** (also called *functions*, *subroutines*, or *methods*).

Instead of writing one long stream of commands, you break the program into named, reusable blocks of code. Each procedure has a single, well-defined purpose. The program then *calls* these procedures in the right order.

FORTRAN (1957), ALGOL (1958), Pascal, C, and early Java are examples of languages that strongly support procedural programming.

---

## 2. Core Concepts

### 2.1 Procedures / Functions / Methods

A **procedure** is a named, reusable block of code.
In Java, procedures are called **methods** (inside a class, but can be `static` to behave like plain functions).

```java
static int add(int a, int b) {
    return a + b;
}
```

### 2.2 Parameters and Arguments

**Parameters** are the variables declared in a procedure's signature.
**Arguments** are the actual values passed when calling the procedure.

```java
// "a" and "b" are parameters
static double circleArea(double radius) {
    return Math.PI * radius * radius;
}

// 5.0 is the argument
double area = circleArea(5.0);
```

### 2.3 Return Values

A procedure can return a computed value to its caller:

```java
static boolean isEven(int n) {
    return n % 2 == 0;
}
```

### 2.4 Local Scope

Variables declared inside a procedure are **local** — they exist only during that procedure's execution.

```java
static int square(int x) {
    int result = x * x;  // "result" is local
    return result;
}
// "result" is not visible here
```

### 2.5 Call Stack

When a procedure calls another procedure, Java pushes a **stack frame** for each call. When the procedure returns, its frame is popped. This stack grows with recursive calls.

```
main() → readInput() → parseNumber() → Integer.parseInt()
```

### 2.6 Modularisation

Procedures allow you to **decompose** a complex problem into smaller, manageable sub-problems:

```
computeTax()
├── calculateGrossIncome()
├── applyDeductions()
└── applyTaxBracket()
```

### 2.7 Code Reuse

Once a procedure is defined, it can be called many times from different places — avoiding code duplication.

### 2.8 Recursion

A procedure can call **itself**. Each recursive call gets its own stack frame.

```java
static long fibonacci(int n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}
```

### 2.9 Top-Down Design (Stepwise Refinement)

A design strategy where you start with a high-level description and progressively break it into smaller procedures:

```
processOrder()
├── validateOrder()
├── calculatePrice()
├── chargePayment()
└── sendConfirmation()
```

---

## 3. Java Examples

### Example 1 — Reusable math utilities

```java
public class MathUtils {

    static int gcd(int a, int b) {
        while (b != 0) {
            int temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }

    static int lcm(int a, int b) {
        return a / gcd(a, b) * b;  // reuses gcd()
    }

    static boolean isPrime(int n) {
        if (n < 2) return false;
        for (int i = 2; i * i <= n; i++) {
            if (n % i == 0) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println("GCD(48,18) = " + gcd(48, 18));  // 6
        System.out.println("LCM(4,6)   = " + lcm(4, 6));    // 12
        System.out.println("isPrime(17)= " + isPrime(17));   // true
    }
}
```

### Example 2 — Procedural decomposition of a student grading system

```java
import java.util.Scanner;

public class GradingSystem {

    static double average(int[] scores) {
        int total = 0;
        for (int s : scores) total += s;
        return (double) total / scores.length;
    }

    static String letterGrade(double avg) {
        if (avg >= 90) return "A";
        if (avg >= 80) return "B";
        if (avg >= 70) return "C";
        if (avg >= 60) return "D";
        return "F";
    }

    static void printReport(String name, int[] scores) {
        double avg = average(scores);
        String grade = letterGrade(avg);
        System.out.printf("Student : %s%n", name);
        System.out.printf("Average : %.2f%n", avg);
        System.out.printf("Grade   : %s%n", grade);
    }

    public static void main(String[] args) {
        printReport("Alice", new int[]{95, 88, 92, 85, 90});
        printReport("Bob",   new int[]{72, 68, 74, 70, 65});
    }
}
```

### Example 3 — Recursive quick-sort

```java
public class QuickSort {

    static void sort(int[] arr, int low, int high) {
        if (low < high) {
            int pivotIndex = partition(arr, low, high);
            sort(arr, low, pivotIndex - 1);   // recursion left
            sort(arr, pivotIndex + 1, high);  // recursion right
        }
    }

    static int partition(int[] arr, int low, int high) {
        int pivot = arr[high];
        int i = low - 1;
        for (int j = low; j < high; j++) {
            if (arr[j] <= pivot) {
                i++;
                int temp = arr[i]; arr[i] = arr[j]; arr[j] = temp;
            }
        }
        int temp = arr[i + 1]; arr[i + 1] = arr[high]; arr[high] = temp;
        return i + 1;
    }

    public static void main(String[] args) {
        int[] data = {10, 7, 8, 9, 1, 5};
        sort(data, 0, data.length - 1);
        System.out.println(java.util.Arrays.toString(data));
        // [1, 5, 7, 8, 9, 10]
    }
}
```

### Example 4 — Top-down design: bank transfer

```java
public class BankTransfer {

    static double balance = 1000.0;

    static boolean hasEnoughFunds(double amount) {
        return balance >= amount;
    }

    static void debit(double amount) {
        balance -= amount;
    }

    static void credit(double amount) {
        balance += amount;
    }

    static void logTransaction(String type, double amount) {
        System.out.printf("[LOG] %s of %.2f | New balance: %.2f%n",
                          type, amount, balance);
    }

    static void transfer(double amount) {
        if (!hasEnoughFunds(amount)) {
            System.out.println("Transfer failed: insufficient funds.");
            return;
        }
        debit(amount);
        logTransaction("Debit", amount);
        credit(amount * 0.98); // 2% fee retained
        logTransaction("Credit (after fee)", amount * 0.98);
    }

    public static void main(String[] args) {
        transfer(200.0);
        transfer(900.0);  // should fail
    }
}
```

---

## 4. Advantages & Trade-offs

| ✅ Advantages | ⚠️ Trade-offs |
|---|---|
| Easy to understand and follow | Global state is still shared across procedures |
| Encourages code reuse | Harder to scale to very large codebases |
| Simplifies debugging (isolate a procedure) | No encapsulation of data with behaviour (→ OOP solves this) |
| Natural top-down design | Procedures can still have hidden side effects |

---

## 5. Relationship to Other Paradigms

- Procedural is a *structured* subset of **imperative** programming.
- **OOP** can be seen as procedural programming where procedures (methods) are bundled with the data they operate on (objects).
- **Functional** programming uses functions too, but they must be *pure* (no side effects).

---

*Back to [README](../README.md)*
