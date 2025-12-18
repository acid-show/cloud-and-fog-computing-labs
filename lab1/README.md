# Системный монитор

Простое веб-приложение для мониторинга базовой системной статистики с использованием Flask и Redis.

## Технологии

- Python 3.9
- Flask - веб-фреймворк
- Redis - хранилище данных
- Docker - контейнеризация
- Docker Compose - оркестрация

## Запуск приложения (Docker Compose)

1. Запустите команду:
   ```bash
   docker-compose up -d
   ```

2. Остановка
    ```bash
    docker-compose down
    ```

## Запуск приложения (Docker Swarm)

1. Инициализируем Swarm (если первый раз)
    ```bash
    docker swarm init
    ```

2. Сборка образа
    ```bash
    docker build -t lab1-frontend:latest .
    ```

3. Запуск stack
    ```bash
    docker stack deploy -c stack.yml lab1stack
    ```

4. Проверка работоспособности
    ```bash
    docker stack services lab1stack
    ```

5. Тест на отказ
    ```bash
    docker kill <id>
    docker ps
    
    ```

6. Проверка масштабирования
    ```bash
    docker service scale lab1stack_frontend=5
    docker service scale lab1stack_redis=5
    ```

7. Остановка
    ```bash
    docker stack rm lab1stack
    ``` 

### Приложение будет доступно по адресу: http://localhost:15000

## Доступные эндпоинты

- `GET /` - главная страница с системной статистикой
- `GET /health` - проверка работоспособности приложения

## Структура проекта

```
project/
├── app.py              # Основной код приложения
├── requirements.txt    # Зависимости Python
├── Dockerfile          # Конфигурация Docker
├── docker-compose.yml  # Конфигурация Docker Compose
├── README.md           # Документация
└── stack.yml           # Конфигурация файл для Docker Swarm
```

docker service ps lab1stack_frontend