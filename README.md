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

## Repository layout

```
assignments/   Five graded assignments, one project each, in course order
labs/          Ten weekly labs (lab3 and lab4 are split into parts 1 and 2)
docs/          Course syllabus
Directory.Build.props   Shared build settings (net8.0, implicit usings)
```

Each folder is a self-contained console project with its own `.csproj`.

## Run it

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet run --project assignments/01-tax-calculator
dotnet run --project assignments/05-twelve-hour-clock
dotnet run --project labs/lab10
```

## Highlights

- **[Tax calculator](assignments/01-tax-calculator)**: bracket-based tax with a flat fee. `TaxCalculator` keeps its state private and exposes properties. `Program` handles input errors.
- **[12-hour clock](assignments/05-twelve-hour-clock)**: a `Clock` type with validated properties, `+` for adding times, `<`/`>` comparison, and 12/24-hour conversion.
- **[Seat reservations](assignments/04-seat-reservations)** and **[credit card](assignments/03-credit-card)**: menu-driven programs built from small single-purpose methods.
- **[Vehicles](labs/lab10)**: an abstract `Vehicle` base class with `Car`, `Boat` and `Plane` subclasses.

## Technical decisions

- **One project per program.** Every program has its own `Main`, so separate projects avoid entry-point conflicts and let you run any of them on its own.
- **Validation in property setters.** `Clock` checks hours, minutes and AM/PM in the setters, so the constructors and the demo share the same rules.
- **Shared build settings in one file.** `Directory.Build.props` keeps the `.csproj` files minimal.

## Known limitations

Documented here rather than hidden:

- No automated tests; programs are checked by running them.
- Some demos call `Convert.ToInt32(Console.ReadLine())` without a `try`/`catch`, so non-numeric input crashes them.
- Assignment 1's top-level income bracket applies the 5% surcharge to *all* income rather than only the portion above $200,000, which doesn't match the spec in its own header.
- `Clock.ToString()` doesn't zero-pad minutes (`6:5A` instead of `6:05A`).

## Author

**Onur Onel**: sole author of all code. The course is introductory, so the programs are small and self-contained.

## License

[MIT](LICENSE). The syllabus in `docs/` belongs to its original authors and isn't covered by this license.
