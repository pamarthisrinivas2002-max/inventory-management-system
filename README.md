# Inventory Management System (Java)

Week 1 – Project Planning and Architecture Design.

This repository contains the **code scaffolding** for a simple inventory management system for a small retail shop. It follows the layered architecture described in the Week 1 design document.

## Modules
- **Product Management** – `ProductService`
- **Stock Control** – `StockService` (with low-stock alerts)
- **Order Processing** – `OrderService`
- **Reporting** – `ReportService` + `ReportFactory`

## Design patterns used
Layered architecture, Repository, Builder, Observer, Factory, Strategy, Dependency Injection (constructor).

## Project structure
```
src/main/java/com/inventory
├── App.java          entry point – wires all objects together
├── model/            Product, Category, Supplier, Order, OrderItem, StockMovement
├── repository/       repository interfaces + in-memory implementations
├── service/          business logic for each module
├── observer/         low-stock listener (Observer pattern)
├── report/           reports (Factory + Strategy patterns)
├── exception/        custom exceptions
└── ui/               command-line menu and input validation
```

## How to compile and run
Requires JDK 17 or newer.
```
javac -d out $(find src -name "*.java")
java -cp out com.inventory.App
```
On Windows (Command Prompt):
```
dir /s /b src\*.java > sources.txt
javac -d out @sources.txt
java -cp out com.inventory.App
```

## Next steps
- Week 2: complete CRUD and input validation
- Week 3: JUnit tests
- Week 4: refactoring
- Week 5: packaging as a JAR and developer documentation
