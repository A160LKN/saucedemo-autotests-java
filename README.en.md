# SauceDemo Autotests (Java)

> **This project has moved.** The Java and Python suites now live together: [saucedemo-autotests](https://github.com/A160LKN/saucedemo-autotests), folder [`java`](https://github.com/A160LKN/saucedemo-autotests/tree/main/java). This repository is archived.

[![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[RU](README.md)

A training UI test suite for the [saucedemo.com](https://www.saucedemo.com/) demo shop.

The same project in Python: [saucedemo-autotests-python](https://github.com/A160LKN/saucedemo-autotests-python).

## About

- **Purpose:** A training UI test suite for a demo shop, in Java.
- **Problem it solves:** Show the same suite in two languages to compare the approaches.
- **Who it is for:** Engineers starting out in test automation.
- **Status:** Training project, complete.

## Stack

- Java 17
- Maven
- Selenium WebDriver 4
- JUnit 5
- Allure Report

## What is tested

**Login**
- successful login with valid credentials;
- negative scenarios (parameterised test): wrong password, locked-out user, empty username, empty password.

**Cart**
- adding a product to the cart;
- removing a product from the cart.

## Highlights

- **Page Object** pattern with a `BasePage` base class;
- **explicit waits** (`WebDriverWait`) instead of `Thread.sleep`;
- **parameterised tests** (`@ParameterizedTest` + `@CsvSource`);
- **Allure report** with steps (`@Step`), sections (`@Epic`, `@Feature`) and severity (`@Severity`);
- a **screenshot on failure** is attached to the report automatically;
- test data lives in a separate `TestData` class.

## Structure

```
src/test/java
├── pages     — Page Objects: site pages and actions on them
├── tests     — tests and the BaseTest base class
└── utils     — test data and the screenshot extension
```

## Running

Requirements: JDK 17+, Maven, Google Chrome. Selenium downloads the matching browser driver itself.

```bash
# run all tests
mvn clean test

# headless — how the tests run in CI (GitHub Actions, on every push and daily)
HEADLESS=1 mvn clean test

# open the Allure report in a browser
mvn allure:serve
```

## Authorship and license

© 2026 Aibol Kazbayev. The source code is available under the MIT License ([LICENSE](LICENSE)): you may use, modify and distribute it provided the copyright notice is kept. The project name and visual identity are not licensed.

Questions and suggestions — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Vulnerabilities — see the [security policy](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
