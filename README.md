# Zoo Animal — OOP Polymorphism & Interfaces

A Java object-oriented programming project demonstrating inheritance hierarchies, abstract classes, and capability interfaces (Flyable, Swimable).

## Class Hierarchy

- **Base Class**: Animal
- **Subclasses**: Bird (Eagle, Penguin), Mamal (Lion, Dolphin)
- **Interfaces**: Flyable, Swimable

## Project Structure

```text
Zoo_animal/
├── Zoo.java
└── Lib/
    ├── Animal.java
    ├── Bird.java
    ├── Dolphin.java
    ├── Eagle.java
    ├── Flyable.java
    ├── Lion.java
    ├── Mamal.java
    ├── Penguin.java
    └── Swimable.java
```

## How to Run

```bash
javac Zoo.java Lib/*.java
java Zoo
```