# C# Fundamentals: Console Programs in C# / .NET

A collection of 17 runnable C# console programs (about 2,000 lines) I wrote for **COIS-1020H, Programming for Computer Science** (Trent University, Fall 2024). They progress from "Hello World" to object-oriented design with operator overloading, inheritance and polymorphism.

> **Scope:** these are coursework projects, not production software. The aim is to show clean fundamentals, consistent documentation habits and a steady progression in complexity.

## What this shows

| Skill | Where to look |
|---|---|
| Classes, encapsulation, properties, constructors | [Tax calculator](assignments/01-tax-calculator), [Circle](labs/lab9) |
| Operator overloading (`+`, `<`, `>`), input validation | [12-hour clock](assignments/05-twelve-hour-clock) |
| Inheritance, abstract classes, polymorphism | [Vehicles](labs/lab10) |
| Control flow and loops: menu-driven programs, sentinel loops | [Credit card](assignments/03-credit-card), [Seat reservations](assignments/04-seat-reservations) |
| Arrays and decomposition into methods (`ref`, parameters, return values) | [Lab 7](labs/lab7), [Lab 8](labs/lab8), [Lab 6](labs/lab6) |
| Defensive input handling (`try`/`catch`, range checks) | [Tax calculator](assignments/01-tax-calculator), [Regional temperatures](assignments/02-regional-temperatures) |
| Documentation habits: file headers, data dictionaries, comments | Every assignment |


## Highlights

- **[Tax calculator](assignments/01-tax-calculator)**: bracket-based tax with a flat fee. `TaxCalculator` keeps its state private and exposes properties. `Program` handles input errors.
- **[12-hour clock](assignments/05-twelve-hour-clock)**: a `Clock` type with validated properties, `+` for adding times, `<`/`>` comparison, and 12/24-hour conversion.
- **[Seat reservations](assignments/04-seat-reservations)** and **[credit card](assignments/03-credit-card)**: menu-driven programs built from small single-purpose methods.
- **[Vehicles](labs/lab10)**: an abstract `Vehicle` base class with `Car`, `Boat` and `Plane` subclasses.


## Author

**Onur Onel**: sole author of all code. The course is introductory, so the programs are small and self-contained.

## License

[MIT](LICENSE). The syllabus in `docs/` belongs to its original authors and isn't covered by this license.
