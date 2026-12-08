# QazTel Pro — портал телеком-оператора (Spring Boot + PostgreSQL)

Веб-приложение мобильного оператора: личный кабинет абонента и панель администратора.
Бэкенд — **Spring Boot 3.2** (REST API, `JdbcTemplate`), фронтенд — один файл `index.html`, база — **PostgreSQL** (pgAdmin 4).

## Возможности
- Регистрация и вход (абонент / администратор)
- Тарифы и пакеты услуг, смена тарифа, покупка пакетов
- Пополнение баланса, платежи, счета
- История звонков, SMS и интернет-трафика
- Блокировка / разблокировка SIM
- Жалобы абонентов, филиалы
- Админ: статусы жалоб, добавление сотрудников, аналитика

## Структура
```
├── pom.xml
├── src/main/java/com/qaztel/
│   ├── QazTelApplication.java            # запуск, открывает браузер, сбрасывает тестовые пароли
│   └── controller/TelecomController.java # весь REST API (/api/...)
├── src/main/resources/
│   ├── application.properties            # настройки подключения к БД
│   └── static/index.html                 # фронтенд
└── database/                             # SQL-скрипт базы telecom_db
```

## Что нужно
- JDK 17+, Maven (или IntelliJ IDEA)
- PostgreSQL + pgAdmin 4

## Запуск
1. В pgAdmin создай базу **`telecom_db`** и выполни в ней SQL-скрипт из папки `database/`.
2. Проверь подключение в `src/main/resources/application.properties` (по умолчанию порт **5433**, пользователь `postgres`, пароль `1234`). Можно не править файл, а задать переменные окружения `DB_URL`, `DB_USER`, `DB_PASSWORD`.
3. Запусти:
   - **IntelliJ:** открой `QazTelApplication.java` → ▶ Run
   - **Терминал:** `mvn spring-boot:run`
4. Откроется http://localhost:8080.

## Как это работает
1. `index.html` отдаётся Spring Boot как статический файл.
2. Страница обращается к REST API `/api/...` (`fetch`): `/api/public/info`, `/api/login`, `/api/register`, `/api/subscriber/{id}`, `/api/balance/topup`, `/api/tariff/change`, `/api/package/buy`, `/api/sim/toggle`, `/api/admin/...`.
3. `TelecomController` выполняет SQL-запросы к PostgreSQL через `JdbcTemplate`.
4. При старте `QazTelApplication` ставит тестовые данные входа: администратор `admin` / `1234`, пароль всех абонентов `1234`.

## Тестовый вход
- Админ: `admin` / `1234`
- Абонент: email любого абонента из таблицы `subscribers` / `1234`

## Важно (безопасность)
Учебный проект: пароли хранятся открытым текстом, а при каждом запуске сбрасываются на `1234`. В реальной системе так делать нельзя.
