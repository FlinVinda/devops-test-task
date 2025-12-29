# Тестовое задание DevOps-инженера

## Окружение
- ОС: Ubuntu Server 22.04
- Docker
- Docker Compose (plugin)
- Bash
- Git

Все команды выполняются из терминала. Проверка доступности веб-сервиса выполняется с помощью `curl`.

---

## Docker — сборка и запуск приложения

### Сборка Docker-образа
```bash
docker build -t my-web-app:latest .
```

### Запуск контейнера
```bash
docker run -d --name my-web-app -p 8080:80 my-web-app:latest
```

### Проверка работы
```bash
curl http://localhost:8080
```

### Остановка и удаление контейнера
```bash
docker stop my-web-app
docker rm my-web-app
```

---

## Docker Compose — сборка и запуск приложения

### Сборка и запуск сервиса
```bash
docker compose up -d --build
```

### Проверка работы
```bash
curl http://localhost:8080
```

### Остановка и удаление сервиса
```bash
docker compose down
```

---

## Обновление index.html без пересборки Docker-образа

Для обновления файла `index.html` без пересборки Docker-образа используется bind mount (volume), позволяющий nginx читать файл напрямую с хоста.

Пример конфигурации для `docker-compose.yml`:
```yaml
volumes:
  - ./index.html:/usr/share/nginx/html/index.html:ro
```

---

## Bash-скрипт clean_old_logs.sh

### Назначение
Скрипт предназначен для поиска и удаления файлов с расширением `.log`, которые старше указанного количества дней.  
Удаление выполняется только после подтверждения пользователя.

---

### Подготовка к запуску
```bash
chmod +x clean_old_logs.sh
```

---

### Формат запуска
```bash
./clean_old_logs.sh <путь_к_директории> <N_дней>
```

---

### Примеры использования

Найти и удалить лог-файлы старше 7 дней:
```bash
./clean_old_logs.sh /var/log/myapp 7
```

Найти лог-файлы старше 30 дней:
```bash
./clean_old_logs.sh /opt/app/logs 30
```

---

### Поведение скрипта
- проверяет корректность переданных аргументов
- проверяет существование указанной директории
- ищет файлы `*.log`, старше N дней
- выводит список найденных файлов
- запрашивает подтверждение на удаление (`y/n`)
- удаляет файлы только при подтверждении
- корректно обрабатывает отсутствие файлов и ошибки

---

## Структура репозитория

```
.
├── Dockerfile
├── index.html
├── docker-compose.yml
├── clean_old_logs.sh
└── README.md
```
