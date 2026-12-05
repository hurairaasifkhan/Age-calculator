# Advanced Age Calculator

A Java Swing-based desktop application that calculates your exact age in Years, Months, Days and Zodiac Sign from Date of Birth, with strict validation, custom exception handling and Light/Dark Mode. Built with OOP, Java 17 and NetBeans.

## Features
- Exact Age in Years, Months, Days
- Zodiac Sign from Date of Birth
- Strict Date Validation (DD/MM/YYYY)
- Custom Exception Handling
- Light / Dark Mode
- CLEAR Button + Enter Key Support

## Tech Stack
- Java 17
- Java Swing
- java.time API
- Apache NetBeans / VS Code

## OOP Concepts Used
- Abstraction - `CalculatorBase` abstract class
- Inheritance - `AgeCalculatorLogic extends CalculatorBase`
- Polymorphism - Overridden `calculateAge()` method
- Encapsulation - Private UI components
- Exception Handling - `InvalidBirthDateException`

## How to Run
```bash
javac AgeCalculator.java
java AgeCalculator
