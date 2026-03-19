# C# Fundamentals – TDD Approach

This module contains implementations of programming fundamentals in **C#**, using:

- Test-Driven Development (TDD)
- Clean Code principles
- xUnit for testing

---

## 📌 Purpose

This is not a simple collection of examples.

Each concept is designed to demonstrate:
- How to think about problems
- How to write tests first
- How to evolve code through refactoring

---

## 🏗️ Structure

```
csharp/
├── src/
│   └── EngineeringFundamentalsLab/
├── tests/
│   └── EngineeringFundamentalsLab.Tests/
```

---

## 🚀 Getting Started

### Prerequisites
- .NET SDK 8+

### Run the project

```bash
dotnet restore
dotnet build
dotnet test
```

---

## 🧪 TDD Workflow

Each module follows:

1. Write a failing test (RED)
2. Implement minimal code (GREEN)
3. Refactor for clarity (REFACTOR)

---

## 📚 Modules

- [ ] Variables and Types  
- [ ] Conditionals  
- [ ] Collections  
- [ ] Methods  
- [ ] Object-Oriented Programming  
- [ ] Error Handling  

---

## 🧠 Example

```csharp
[Fact]
public void Should_Store_Integer_Value_Correctly()
```

Tests describe **behavior**, not implementation.

---

## 🧑‍🎓 For Students

- Start by reading the tests
- Try solving before checking implementation
- Focus on understanding *why*, not just *how*

---

## 🧑‍💻 For Engineers

- Use this as a TDD practice lab
- Extend with new edge cases
- Refactor existing implementations

---

## 🔗 Related

Return to the main project:
👉 ../README.md