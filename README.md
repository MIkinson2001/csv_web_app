# CSV Web App

## Описание проекта

CSV Web App — это веб-приложение для загрузки и просмотра CSV-файлов через браузер.

Приложение разработано на языке Python с использованием Flask и Pandas.

## Возможности

- Загрузка CSV-файлов
- Отображение таблицы в браузере
- Обработка данных с помощью Pandas
- Запуск через Flask
- Поддержка Docker

## Используемые технологии

- Python
- Flask
- Pandas
- HTML
- Docker
- GitHub
- Ollama (Llama 3)

## Структура проекта

text csv_web_app/ │ ├── app.py ├── requirements.txt ├── Dockerfile ├── README.md │ ├── templates/ │   └── index.html │ └── uploads/ 

## Установка и запуск

### Установка зависимостей

bash pip install -r requirements.txt 

### Запуск проекта

bash python app.py 

После запуска открой в браузере:

text http://127.0.0.1:5001 

## Запуск через Docker

Сборка контейнера:

bash docker build -t csv-viewer . 

Запуск контейнера:

bash docker run -p 5001:5001 csv-viewer 

## Авторы

- Мирзоев Павел
- Антонова София
- Кулешова Кристина

## Преподаватель

Дюдин М.С.