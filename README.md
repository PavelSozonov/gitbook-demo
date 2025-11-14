# GitBook Demo Project

Демонстрационный проект с GitBook, запускаемый через Docker Compose.

## Описание

Этот проект содержит минимальную настройку GitBook с несколькими демо-страницами, готовую к запуску в Docker контейнере.

## Требования

- Docker (версия 20.10 или выше)
- Docker Compose (версия 1.29 или выше)

## Быстрый старт

1. Клонируйте или скачайте проект

2. Запустите Docker Compose:
   ```bash
   docker-compose up
   ```

3. Откройте браузер и перейдите по адресу:
   ```
   http://localhost:4000
   ```

## Структура проекта

```
gitbook-demo/
├── docker-compose.yml    # Конфигурация Docker Compose
├── book/                 # Директория с документацией GitBook
│   ├── README.md        # Главная страница
│   ├── SUMMARY.md       # Оглавление
│   ├── book.json        # Конфигурация GitBook
│   ├── getting-started.md
│   ├── examples.md
│   └── additional-info.md
└── README.md            # Этот файл
```

## Команды

### Запуск сервера

```bash
docker-compose up
```

Запуск в фоновом режиме:
```bash
docker-compose up -d
```

### Остановка сервера

```bash
docker-compose down
```

### Просмотр логов

```bash
docker-compose logs -f
```

### Перезапуск

```bash
docker-compose restart
```

## Редактирование документации

Все файлы документации находятся в директории `book/`. После изменения файлов GitBook автоматически перезагрузит страницу в браузере (благодаря плагину livereload).

### Добавление новых страниц

1. Создайте новый `.md` файл в директории `book/`
2. Добавьте ссылку на него в `book/SUMMARY.md`

Пример:
```markdown
* [Новая страница](new-page.md)
```

## Настройка

Вы можете настроить GitBook, отредактировав файл `book/book.json`. Подробнее о настройках можно узнать в [официальной документации GitBook](https://github.com/GitbookIO/gitbook).

## Полезные ссылки

- [GitBook Documentation](https://github.com/GitbookIO/gitbook)
- [Markdown Guide](https://www.markdownguide.org/)
- [Docker Documentation](https://docs.docker.com/)

## Лицензия

Этот проект создан для демонстрационных целей.

