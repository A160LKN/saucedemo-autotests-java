# SauceDemo Autotests (Java)

> **Проект переехал.** Тесты на Java и Python теперь вместе: [saucedemo-autotests](https://github.com/A160LKN/saucedemo-autotests), папка [`java`](https://github.com/A160LKN/saucedemo-autotests/tree/main/java). Этот репозиторий в архиве.

[![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[EN](README.en.md)

Учебный проект UI-автотестов для демо-магазина [saucedemo.com](https://www.saucedemo.com/).

Этот же проект на Python: [saucedemo-autotests-python](https://github.com/A160LKN/saucedemo-autotests-python).

## О проекте

- **Назначение:** учебный набор UI-автотестов для демо-магазина на Java.
- **Какую задачу решает:** показать один и тот же набор тестов на двух языках, чтобы сравнить подходы.
- **Для кого:** начинающие инженеры по автоматизации тестирования.
- **Статус:** учебный проект, завершён.

## Стек

- Java 17
- Maven
- Selenium WebDriver 4
- JUnit 5
- Allure Report

## Что проверяется

**Авторизация**
- успешный вход с верными данными;
- негативные сценарии (параметризованный тест): неверный пароль, заблокированный пользователь, пустой логин, пустой пароль.

**Корзина**
- добавление товара в корзину;
- удаление товара из корзины.

## Особенности проекта

- паттерн **Page Object** с базовым классом `BasePage`;
- **явные ожидания** (`WebDriverWait`) вместо `Thread.sleep`;
- **параметризованные тесты** (`@ParameterizedTest` + `@CsvSource`);
- **Allure-отчёт** с шагами (`@Step`), разделами (`@Epic`, `@Feature`) и важностью тестов (`@Severity`);
- **скриншот при падении** теста автоматически прикрепляется к отчёту;
- тестовые данные вынесены в отдельный класс `TestData`.

## Структура

```
src/test/java
├── pages     — Page Object: страницы сайта и действия на них
├── tests     — тесты и базовый класс BaseTest
└── utils     — тестовые данные и расширение для скриншотов
```

## Запуск

Требования: JDK 17+, Maven, Google Chrome. Драйвер браузера нужной версии Selenium скачивает сам.

```bash
# запустить все тесты
mvn clean test

# без окна браузера — так тесты идут в CI (GitHub Actions, каждый push и раз в сутки)
HEADLESS=1 mvn clean test

# открыть Allure-отчёт в браузере
mvn allure:serve
```

## Авторство и лицензия

© 2026 Айбол Казбаев. Исходный код открыт по лицензии MIT ([LICENSE](LICENSE)): его можно использовать, изменять и распространять при сохранении уведомления об авторских правах. Название проекта и его оформление лицензией не передаются.

Вопросы и предложения — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Об уязвимостях — по [политике безопасности](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
