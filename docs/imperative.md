# Imperative Programming

## 1. Definition

**Imperative programming** is the oldest and most fundamental programming paradigm.
A program written in the imperative style consists of an ordered sequence of **statements** that tell the computer *how* to perform a task by explicitly changing the **program state** step by step.

The name comes from the Latin *imperare* ("to command") — you give the machine a series of commands, and it executes them in order.

Most mainstream languages (C, Java, Python, C#, …) are imperative at their core.

---

## 2. Core Concepts

### 2.1 State and Variables

**State** is any information that a program remembers between steps.
Variables are the primary containers of state.

```java
int counter = 0;   // initial state
counter = counter + 1;  // state mutation
```

### 2.2 Statements

A **statement** is a complete unit of execution that produces a side-effect (changes state, prints output, writes to a file, …).

Types of statements:
- **Assignment** — `x = 5;`
- **Method call** — `System.out.println("Hello");`
- **Control flow** — `if`, `for`, `while`, `switch`
- **Return** — `return result;`

### 2.3 Sequential Execution

Statements are executed **one after another** in the order they appear unless a control-flow construct changes that.

```java
int a = 10;        // step 1
int b = 20;        // step 2
int sum = a + b;   // step 3 — depends on steps 1 and 2
System.out.println(sum); // step 4
```

### 2.4 Control Flow

Control-flow constructs alter the default top-to-bottom order:

| Construct | Purpose |
|---|---|
| `if / else` | conditional branching |
| `switch` | multi-way branching |
| `for` | counted iteration |
| `while` | condition-controlled iteration |
| `do-while` | post-condition iteration |
| `break / continue` | early exit / skip iteration |
| `return` | exit a method |

### 2.5 Mutation

**Mutable state** means that variables can be overwritten after they are created.
This is what makes imperative programming powerful — and also what makes it error-prone in concurrent settings.

```java
int[] scores = {70, 85, 90};
scores[1] = 95; // mutation: element at index 1 changed in place
```

### 2.6 Loops

Loops allow a block of code to be repeated:

```java
// counted loop
for (int i = 0; i < 5; i++) {
    System.out.println("Iteration " + i);
}

// condition-controlled loop
int n = 1;
while (n <= 100) {
    n *= 2;
}
```

### 2.7 Side Effects

A **side effect** is anything a statement does beyond computing a return value — writing to a variable, printing output, sending a network request, etc.
Imperative programs are built almost entirely around side effects.

---

## 3. Java Examples

### Example 1 — Computing the factorial imperatively

```java
public class Factorial {

    public static long factorial(int n) {
        long result = 1;           // mutable accumulator
        for (int i = 2; i <= n; i++) {  // counted loop
            result *= i;           // state mutation
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(factorial(10)); // 3628800
    }
}
```

### Example 2 — Bubble Sort (explicit step-by-step algorithm)

```java
public class BubbleSort {

    public static void sort(int[] arr) {
        int n = arr.length;
        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < n - 1 - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    // swap
                    int temp = arr[j];
                    arr[j]   = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }
    }

    public static void main(String[] args) {
        int[] data = {64, 34, 25, 12, 22, 11, 90};
        sort(data);
        System.out.println(java.util.Arrays.toString(data));
        // [11, 12, 22, 25, 34, 64, 90]
    }
}
```

### Example 3 — Reading user input imperatively

```java
import java.util.Scanner;

public class UserInput {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter your name: ");
        String name = scanner.nextLine();   // state: name

        System.out.print("Enter your age: ");
        int age = scanner.nextInt();        // state: age

        if (age >= 18) {
            System.out.println(name + " is an adult.");
        } else {
            System.out.println(name + " is a minor.");
        }

        scanner.close();
    }
}
```

---

## 4. Advantages & Trade-offs

| ✅ Advantages | ⚠️ Trade-offs |
|---|---|
| Intuitive — matches how CPUs actually work | Mutable state is hard to reason about in large programs |
| Full control over execution order | Prone to bugs caused by unexpected state changes |
| Highly performant when fine-tuned | Poor composability compared to functional style |
| Universally supported | Hard to test in isolation when functions have side effects |

---

## 5. Relationship to Other Paradigms

- **Procedural** programming is a *structured* form of imperative programming that organises code into procedures.
- **OOP** adds the concept of *objects* to imperative code, keeping state encapsulated.
- **Functional** programming is largely a reaction against mutable state, preferring immutable values and expressions over statements.

---

*Back to [README](../README.md)*
