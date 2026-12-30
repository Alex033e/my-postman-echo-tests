# Postman Echo API Tests

Автоматизированные тесты REST API для сервиса [Postman Echo](https://postman-echo.com) на Python.

## Стек технологий
* **Python 3.x**
* **Pytest** — фреймворк запуска тестов и проверок
* **Requests** — отправка HTTP-запросов
* **GitHub Actions** — автоматический прогон тестов в CI

## Что проверяется
* Обработка `GET`, `POST`, `PUT`, `DELETE` запросов
* Валидация HTTP статус-кодов и заголовков
* Передача query-параметров, JSON-тела запроса и авторизации

## Локальный запуск
1. Клонируйте репозиторий и перейдите в папку проекта:
   ```bash
   git clone https://github.com/Alex033e/my-postman-echo-tests/tree/main
   cd my-postman-echo-tests
   ```
2. Установите зависимости:
   ```bash
   pip install -r requirements.txt
   ```
3. Запустите тесты:
   ```bash
   pytest -v
   ```
