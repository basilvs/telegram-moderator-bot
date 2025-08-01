# 🤖 Telegram Moderator Bot

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Docker](https://img.shields.io/badge/Docker-20.10+-blue.svg)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-orange.svg)](CHANGELOG.md)

> Автоматический бот-модератор для Telegram с поддержкой PostgreSQL и Docker

## 📋 Содержание

- [О проекте](#-о-проекте)
- [Возможности](#-возможности)
- [Быстрый старт](#-быстрый-старт)
- [Установка](#-установка)
- [Docker](#-docker)
- [Конфигурация](#-конфигурация)
- [Использование](#-использование)
- [Устранение неполадок](#-устранение-неполадок)
- [Разработка](#-разработка)
- [Безопасность](#-безопасность)
- [Лицензия](#-лицензия)

## 🎯 О проекте

Telegram Moderator Bot - это автоматический бот для модерации чатов в Telegram. Бот автоматически удаляет сообщения с нецензурной лексикой и ведет подробный лог всех действий в базе данных PostgreSQL.

### Основные возможности:
- 🔍 **Автоматическое обнаружение** нецензурной лексики
- 🗑️ **Удаление** неприемлемых сообщений
- 📊 **Логирование** всех действий в PostgreSQL
- 🐳 **Docker** поддержка для легкого развертывания
- ⚡ **Асинхронная** работа с базой данных
- 🔒 **Безопасность** и шифрование данных

## ✨ Возможности

### 🤖 Модерация
- Автоматическое удаление сообщений с нецензурной лексикой
- Настраиваемый список запрещенных слов
- Предупреждения пользователям о нарушении правил
- Поддержка русского и английского языков

### 📊 Логирование
- Все действия бота записываются в PostgreSQL
- Детальная информация о пользователях и сообщениях
- Статистика модерации
- Аудит действий администраторов

### 🐳 Docker
- Полная поддержка Docker и Docker Compose
- Автоматическая сборка и развертывание
- Health checks для мониторинга
- Готовые конфигурации для продакшена

### ⚡ Производительность
- Асинхронная обработка сообщений
- Неблокирующие операции с базой данных
- Оптимизированные SQL запросы
- Эффективное использование ресурсов

## 🚀 Быстрый старт

### Требования
- Python 3.11+
- PostgreSQL 12+
- Docker (опционально)

### Быстрая установка с Docker

```bash
# 1. Клонировать репозиторий
git clone https://github.com/your-username/telegram-moderator-bot.git
cd telegram-moderator-bot

# 2. Создать .env файл
cp env.example .env
# Отредактировать .env с вашими настройками

# 3. Запустить с Docker
docker compose up -d

# 4. Проверить статус
docker compose ps
```

### Локальная установка

```bash
# 1. Клонировать репозиторий
git clone https://github.com/your-username/telegram-moderator-bot.git
cd telegram-moderator-bot

# 2. Создать виртуальное окружение
python -m venv venv
source venv/bin/activate  # Linux/Mac
# или
venv\Scripts\activate  # Windows

# 3. Установить зависимости
pip install -r requirements.txt

# 4. Создать .env файл
cp env.example .env
# Отредактировать .env

# 5. Создать таблицы БД
python create_tables.py

# 6. Запустить бота
python main.py
```

## 📦 Установка

### Подробная установка

1. **Клонирование репозитория**
```bash
git clone https://github.com/your-username/telegram-moderator-bot.git
cd telegram-moderator-bot
```

2. **Настройка окружения**
```bash
# Создать виртуальное окружение
python -m venv venv
source venv/bin/activate  # Linux/Mac
# или
venv\Scripts\activate  # Windows

# Установить зависимости
pip install -r requirements.txt
```

3. **Настройка базы данных**
```bash
# Создать PostgreSQL базу данных
createdb telegram_moderator_bot

# Создать таблицы
python create_tables.py
```

4. **Конфигурация**
```bash
# Скопировать пример конфигурации
cp env.example .env

# Отредактировать .env файл
nano .env  # или любой текстовый редактор
```

5. **Тестирование**
```bash
# Проверить подключение к БД
python test_db.py

# Проверить готовность бота
python check_bot.py
```

6. **Запуск**
```bash
python main.py
```

## 🐳 Docker

### Быстрый запуск с Docker

```bash
# Сборка и запуск
docker compose up -d

# Проверка статуса
docker compose ps

# Просмотр логов
docker compose logs -f

# Остановка
docker compose down
```

### Docker команды

```bash
# Сборка образа
docker compose build

# Запуск в фоновом режиме
docker compose up -d

# Просмотр логов
docker compose logs -f

# Остановка контейнеров
docker compose down

# Перезапуск
docker compose restart

# Проверка статуса
docker compose ps
```

### Docker тестирование

```bash
# Запустить тесты в контейнере
docker compose exec bot python test_db.py
docker compose exec bot python check_bot.py
```

## ⚙️ Конфигурация

### Переменные окружения (.env)

```bash
# Telegram Bot Token
BOT_TOKEN=your_bot_token_here

# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=telegram_moderator_bot
DB_USER=postgres
DB_PASSWORD=your_password_here

# Optional Settings
LOG_LEVEL=INFO
CENSORED_WORDS_FILE=censored_words.txt
```

### Настройка базы данных

1. **Создание базы данных**
```sql
CREATE DATABASE telegram_moderator_bot;
CREATE USER telegram_bot WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE telegram_moderator_bot TO telegram_bot;
```

2. **Создание таблиц**
```bash
python create_tables.py
```

### Настройка Telegram бота

1. Создать бота через [@BotFather](https://t.me/botfather)
2. Получить токен бота
3. Добавить токен в `.env` файл
4. Настроить права бота в группе

## 📖 Использование

### Команды бота

- `/start` - Запуск бота
- `/help` - Справка
- `/stats` - Статистика модерации
- `/check_db` - Проверка базы данных

### Модерация

Бот автоматически:
- Сканирует все сообщения в чате
- Обнаруживает нецензурную лексику
- Удаляет неприемлемые сообщения
- Отправляет предупреждения пользователям
- Логирует все действия в базу данных

### Настройка списка запрещенных слов

Отредактируйте список `CENSORED_WORDS` в файле `main.py`:

```python
CENSORED_WORDS = [
    'хуй', 'пизда', 'блять', 'ебать', 'сука', 'блядь',
    'fuck', 'shit', 'bitch', 'asshole', 'dick', 'pussy'
]
```

## 🔧 Устранение неполадок

### Проблемы с базой данных

```bash
# Проверить подключение
python test_db.py

# Исправить схему БД
python fix_database.py

# Создать таблицы заново
python create_tables.py
```

### Проблемы с Docker

```bash
# Очистить кэш Docker
docker system prune -a

# Пересобрать образ
docker compose build --no-cache

# Проверить логи
docker compose logs -f
```

### Проблемы с ботом

```bash
# Проверить готовность бота
python check_bot.py

# Проверить токен
python test_simple.py

# Просмотреть логи
tail -f logs/moderator_bot.log
```

### Частые проблемы

1. **"Database connection failed"**
   - Проверьте настройки БД в `.env`
   - Убедитесь, что PostgreSQL запущен
   - Проверьте права доступа

2. **"Bot token invalid"**
   - Проверьте токен в `.env`
   - Убедитесь, что бот создан через @BotFather

3. **"Docker build failed"**
   - Очистите кэш Docker: `docker system prune -a`
   - Используйте: `DOCKER_BUILDKIT=0 docker compose build`

## 🛠️ Разработка

### Структура проекта

```
telegram-moderator-bot/
├── main.py                 # Основной файл бота
├── requirements.txt        # Python зависимости
├── Dockerfile             # Docker конфигурация
├── docker-compose.yml     # Docker Compose
├── env.example           # Пример конфигурации
├── create_tables.py      # Создание таблиц БД
├── test_db.py           # Тест подключения к БД
├── check_bot.py         # Проверка готовности бота
├── fix_database.py      # Исправление схемы БД
├── test_docker.py       # Тест Docker окружения
├── config/              # Конфигурационные файлы
├── logs/               # Логи приложения
└── docs/              # Документация
```

### Запуск тестов

```bash
# Тест подключения к БД
python test_db.py

# Проверка готовности бота
python check_bot.py

# Тест Docker окружения
python test_docker.py

# Простой тест
python test_simple.py
```

### Разработка с Docker

```bash
# Запуск в режиме разработки
docker compose -f docker-compose.dev.yml up -d

# Просмотр логов разработки
docker compose logs -f bot

# Подключение к контейнеру
docker compose exec bot bash
```

### Вклад в проект

См. [CONTRIBUTING.md](CONTRIBUTING.md) для подробной информации о том, как внести свой вклад в проект.

## 🔒 Безопасность

### Рекомендации по безопасности

1. **Никогда не коммитьте `.env` файлы**
2. **Используйте сильные пароли для БД**
3. **Регулярно обновляйте зависимости**
4. **Мониторьте логи на подозрительную активность**
5. **Ограничьте доступ к продакшен окружению**

### Сообщение о уязвимостях

Если вы обнаружили уязвимость безопасности, пожалуйста, сообщите об этом приватно. См. [SECURITY.md](SECURITY.md) для подробной информации.

## 📄 Лицензия

Этот проект лицензирован под MIT License - см. файл [LICENSE](LICENSE) для подробной информации.

## 🤝 Участие

Мы приветствуем вклад в развитие проекта! Пожалуйста, прочитайте [CONTRIBUTING.md](CONTRIBUTING.md) для получения информации о том, как внести свой вклад.

## 📞 Поддержка

- 📧 **Email**: [your-email@example.com]
- 💬 **Issues**: [GitHub Issues](https://github.com/your-username/telegram-moderator-bot/issues)
- 📖 **Документация**: [Wiki](https://github.com/your-username/telegram-moderator-bot/wiki)

## 🙏 Благодарности

- [aiogram](https://github.com/aiogram/aiogram) - Telegram Bot API framework
- [SQLAlchemy](https://www.sqlalchemy.org/) - Python SQL toolkit
- [Docker](https://www.docker.com/) - Containerization platform

---

⭐ **Если этот проект вам помог, поставьте звездочку на GitHub!**
