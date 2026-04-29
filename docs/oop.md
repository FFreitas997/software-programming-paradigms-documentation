# Object-Oriented Programming (OOP)

## 1. Definition

**Object-Oriented Programming (OOP)** is a paradigm that structures software around **objects** — self-contained units that combine **data** (attributes / fields) and **behaviour** (methods).

Objects communicate by sending **messages** to each other (i.e., calling methods). The real world is naturally modelled this way: a `Car` has attributes (speed, colour) and behaviours (accelerate, brake).

OOP was pioneered by Simula (1960s), popularised by Smalltalk, and is central to Java, C++, C#, Python, and many other mainstream languages.

---

## 2. Core Concepts

### 2.1 Class and Object

A **class** is a blueprint (template) that defines the structure and behaviour shared by all objects of that type.
An **object** is a concrete **instance** of a class, created at runtime.

```java
// Class — blueprint
class Dog {
    String name;
    String breed;

    void bark() {
        System.out.println(name + " says: Woof!");
    }
}

// Object — instance
Dog d = new Dog();
d.name  = "Rex";
d.breed = "Labrador";
d.bark();   // Rex says: Woof!
```

### 2.2 Encapsulation

**Encapsulation** means bundling data and the methods that operate on it into a single unit (the class), and **hiding** the internal details from the outside world.

- Use `private` fields + `public` getters/setters.
- Prevents invalid state by controlling access through a well-defined API.

```java
class BankAccount {
    private double balance;  // hidden from outside

    public void deposit(double amount) {
        if (amount > 0) balance += amount;
    }

    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) balance -= amount;
    }

    public double getBalance() { return balance; }
}
```

### 2.3 Inheritance

**Inheritance** allows a class (**subclass / child**) to acquire fields and methods from another class (**superclass / parent**), enabling **code reuse** and an **"is-a"** relationship.

```java
class Animal {
    String name;
    void eat() { System.out.println(name + " is eating."); }
}

class Cat extends Animal {
    void meow() { System.out.println(name + " says: Meow!"); }
}

Cat c = new Cat();
c.name = "Whiskers";
c.eat();    // inherited from Animal
c.meow();   // defined in Cat
```

### 2.4 Polymorphism

**Polymorphism** ("many forms") allows the same operation to behave differently depending on the actual type of the object.

**Compile-time polymorphism — method overloading:**
```java
class Printer {
    void print(int n)    { System.out.println("int: " + n); }
    void print(String s) { System.out.println("String: " + s); }
    void print(double d) { System.out.println("double: " + d); }
}
```

**Runtime polymorphism — method overriding:**
```java
class Shape {
    double area() { return 0; }
}

class Circle extends Shape {
    double radius;
    Circle(double r) { radius = r; }

    @Override
    double area() { return Math.PI * radius * radius; }
}

class Rectangle extends Shape {
    double width, height;
    Rectangle(double w, double h) { width = w; height = h; }

    @Override
    double area() { return width * height; }
}

// Polymorphic call — the JVM decides which area() to call at runtime
Shape s1 = new Circle(5);
Shape s2 = new Rectangle(4, 6);
System.out.println(s1.area()); // 78.54
System.out.println(s2.area()); // 24.0
```

### 2.5 Abstraction

**Abstraction** means exposing only the essential characteristics of an object and hiding the implementation details.

Implemented via **abstract classes** and **interfaces**:

```java
// Abstract class — partial implementation
abstract class Vehicle {
    abstract void startEngine();  // subclasses must implement
    void stopEngine() { System.out.println("Engine stopped."); }
}

// Interface — pure contract
interface Flyable {
    void fly();
    default void land() { System.out.println("Landing..."); }
}

class Airplane extends Vehicle implements Flyable {
    @Override
    public void startEngine() { System.out.println("Jet engine started."); }

    @Override
    public void fly() { System.out.println("Airplane is flying."); }
}
```

### 2.6 Interface

An **interface** defines a **contract** — a set of method signatures that implementing classes must provide.
Since Java 8, interfaces can also have `default` and `static` methods.

```java
interface Drawable {
    void draw();
    default String description() { return "A drawable shape"; }
}

class Triangle implements Drawable {
    @Override
    public void draw() { System.out.println("Drawing a triangle"); }
}
```

### 2.7 Constructor

A **constructor** is a special method called when an object is created. It initialises the object's fields.

```java
class Point {
    double x, y;

    Point(double x, double y) {   // constructor
        this.x = x;
        this.y = y;
    }

    double distanceTo(Point other) {
        double dx = this.x - other.x;
        double dy = this.y - other.y;
        return Math.sqrt(dx * dx + dy * dy);
    }
}

Point p1 = new Point(0, 0);
Point p2 = new Point(3, 4);
System.out.println(p1.distanceTo(p2)); // 5.0
```

### 2.8 this and super

- `this` refers to the current object instance.
- `super` refers to the parent class.

```java
class Animal {
    String sound = "...";
    void speak() { System.out.println(sound); }
}

class Dog extends Animal {
    Dog() {
        super();              // calls Animal's constructor
        this.sound = "Woof";  // overrides inherited field
    }

    @Override
    void speak() {
        super.speak();             // calls Animal.speak()
        System.out.println("(Dog is speaking)");
    }
}
```

### 2.9 Static Members

`static` fields and methods belong to the **class**, not to any individual instance.

```java
class Counter {
    private static int count = 0;  // shared across all instances

    Counter() { count++; }

    static int getCount() { return count; }
}

new Counter();
new Counter();
new Counter();
System.out.println(Counter.getCount()); // 3
```

### 2.10 Object Composition ("has-a")

An object can contain references to other objects — this is called **composition**. It is often preferred over inheritance for flexible designs.

```java
class Engine {
    void start() { System.out.println("Engine started"); }
}

class Car {
    private final Engine engine = new Engine();  // has-a relationship
    private String model;

    Car(String model) { this.model = model; }

    void drive() {
        engine.start();
        System.out.println(model + " is driving.");
    }
}
```

### 2.11 SOLID Principles

| Principle | Description |
|---|---|
| **S**ingle Responsibility | A class should have only one reason to change |
| **O**pen/Closed | Open for extension, closed for modification |
| **L**iskov Substitution | Subtypes must be substitutable for their base types |
| **I**nterface Segregation | Many specific interfaces are better than one large one |
| **D**ependency Inversion | Depend on abstractions, not on concrete implementations |

### 2.12 Design Patterns (brief overview)

OOP naturally leads to reusable **design patterns**. Common ones include:

| Category | Pattern | Purpose |
|---|---|---|
| Creational | Singleton | Ensures only one instance exists |
| Creational | Factory Method | Delegates instantiation to subclasses |
| Creational | Builder | Constructs complex objects step by step |
| Structural | Decorator | Adds responsibilities to objects dynamically |
| Structural | Adapter | Makes incompatible interfaces work together |
| Behavioural | Strategy | Encapsulates interchangeable algorithms |
| Behavioural | Observer | Notifies dependents of state changes |

---

## 3. Java Examples

### Example 1 — Full class hierarchy: shapes

```java
abstract class Shape {
    private String colour;

    Shape(String colour) { this.colour = colour; }

    public String getColour() { return colour; }

    public abstract double area();
    public abstract double perimeter();

    @Override
    public String toString() {
        return String.format("%s[colour=%s, area=%.2f, perimeter=%.2f]",
                getClass().getSimpleName(), colour, area(), perimeter());
    }
}

class Circle extends Shape {
    private final double radius;

    Circle(String colour, double radius) {
        super(colour);
        this.radius = radius;
    }

    @Override public double area()      { return Math.PI * radius * radius; }
    @Override public double perimeter() { return 2 * Math.PI * radius; }
}

class Rectangle extends Shape {
    private final double width, height;

    Rectangle(String colour, double width, double height) {
        super(colour);
        this.width = width; this.height = height;
    }

    @Override public double area()      { return width * height; }
    @Override public double perimeter() { return 2 * (width + height); }
}

// Usage
Shape[] shapes = {
    new Circle("red", 7),
    new Rectangle("blue", 4, 5)
};
for (Shape s : shapes) {
    System.out.println(s);
}
```

### Example 2 — Strategy pattern

```java
interface SortStrategy {
    void sort(int[] arr);
}

class BubbleSortStrategy implements SortStrategy {
    @Override
    public void sort(int[] arr) {
        // ... bubble sort implementation
        System.out.println("Sorted with BubbleSort");
    }
}

class QuickSortStrategy implements SortStrategy {
    @Override
    public void sort(int[] arr) {
        // ... quick sort implementation
        System.out.println("Sorted with QuickSort");
    }
}

class Sorter {
    private SortStrategy strategy;

    Sorter(SortStrategy strategy) { this.strategy = strategy; }

    void setStrategy(SortStrategy strategy) { this.strategy = strategy; }

    void sort(int[] arr) { strategy.sort(arr); }
}

// Usage
Sorter sorter = new Sorter(new BubbleSortStrategy());
sorter.sort(new int[]{5, 2, 8, 1});

sorter.setStrategy(new QuickSortStrategy());
sorter.sort(new int[]{5, 2, 8, 1});
```

### Example 3 — Builder pattern

```java
class Pizza {
    private final String size;
    private final boolean cheese;
    private final boolean pepperoni;
    private final boolean mushrooms;

    private Pizza(Builder builder) {
        this.size       = builder.size;
        this.cheese     = builder.cheese;
        this.pepperoni  = builder.pepperoni;
        this.mushrooms  = builder.mushrooms;
    }

    @Override
    public String toString() {
        return String.format("Pizza[size=%s, cheese=%b, pepperoni=%b, mushrooms=%b]",
                size, cheese, pepperoni, mushrooms);
    }

    static class Builder {
        private final String size;
        private boolean cheese     = false;
        private boolean pepperoni  = false;
        private boolean mushrooms  = false;

        Builder(String size) { this.size = size; }

        Builder cheese()    { this.cheese    = true; return this; }
        Builder pepperoni() { this.pepperoni = true; return this; }
        Builder mushrooms() { this.mushrooms = true; return this; }

        Pizza build() { return new Pizza(this); }
    }
}

// Usage
Pizza pizza = new Pizza.Builder("Large")
        .cheese()
        .pepperoni()
        .build();
System.out.println(pizza);
```

### Example 4 — Observer pattern

```java
import java.util.ArrayList;
import java.util.List;

interface Observer {
    void update(String event);
}

class EventBus {
    private final List<Observer> observers = new ArrayList<>();

    void subscribe(Observer o)   { observers.add(o); }
    void unsubscribe(Observer o) { observers.remove(o); }

    void publish(String event) {
        for (Observer o : observers) o.update(event);
    }
}

class Logger implements Observer {
    @Override
    public void update(String event) {
        System.out.println("[LOG] Event received: " + event);
    }
}

class AlertService implements Observer {
    @Override
    public void update(String event) {
        if (event.startsWith("ERROR")) {
            System.out.println("[ALERT] Sending alert for: " + event);
        }
    }
}

// Usage
EventBus bus = new EventBus();
bus.subscribe(new Logger());
bus.subscribe(new AlertService());

bus.publish("USER_LOGIN");
bus.publish("ERROR_404");
```

---

## 4. Advantages & Trade-offs

| ✅ Advantages | ⚠️ Trade-offs |
|---|---|
| Models real-world domains naturally | Verbose boilerplate (constructors, getters, setters) |
| Encapsulation protects invariants | Deep inheritance hierarchies can be fragile |
| Polymorphism enables extensibility | Object graphs can complicate memory management |
| Code reuse through inheritance & composition | Concurrency is harder because objects hold mutable state |
| Rich ecosystem of design patterns | Over-engineering risk with excessive abstraction |

---

## 5. Relationship to Other Paradigms

- OOP is built on top of **imperative / procedural** programming.
- **Functional** programming can be applied inside OOP (Java lambdas, streams).
- **Concurrent** Java programs commonly use OOP (thread classes, executor services).

---

*Back to [README](../README.md)*
