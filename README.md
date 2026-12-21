# Упаковка в Docker Compose

[![hexlet-check](https://github.com/DefK0rn/docker-project-74/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/DefK0rn/docker-project-74/actions)
[![docker-ci](https://github.com/DefK0rn/docker-project-74/actions/workflows/docker-ci.yml/badge.svg)](https://github.com/DefK0rn/docker-project-74/actions/workflows/docker-ci.yml)

Автоматизация развертывания и обновления локального окружения с помощью Docker Compose, Github Actions (CI), Makefile

Учебный проект Хекслета: https://ru.hexlet.io/programs/docker

## Стек

- Docker & Docker Compose
- Node.js 26 (Fastify)
- PostgreSQL 18
- Caddy 2 (Reverse Proxy + TLS)
- GitHub Actions (CI/CD)
- Makefile

## Установка

1. Клонируйте репозиторий и перейдите в каталог проекта:

```bash
git clone https://github.com/DefK0rn/docker-project-74.git
cd docker-project-74
```

2. Подготовьте переменные окружения и установите зависимости внутри контейнера:

```bash
make setup
```

## Использование

Запуск окружения для локальной разработки (приложение, база данных PostgreSQL и прокси Caddy):

```bash
make dev
```

После запуска приложение доступно по адресу **`https://localhost`** (HTTP-запросы на `http://localhost` автоматически перенаправляются на HTTPS).

Запуск тестов в изолированном окружении:

```bash
make ci
```

Остановка контейнеров:

```bash
docker compose down      # остановить контейнеры с сохранением данных БД
docker compose down -v   # остановить контейнеры и удалить тома (очистить БД)
```

## Docker Hub и отслеживание версий

Готовый production-образ публикуется в Docker Hub при каждом успешном прохождении CI:

- **Образ:** `defk0rn/docker-project-74`

Каждый собранный образ получает два тега: `latest` и полный SHA-идентификатор коммита (`<commit-sha>`), из которого он был собран. Проверить манифест и `Digest` конкретного коммита в реестре можно командой:

```bash
docker buildx imagetools inspect defk0rn/docker-project-74:<commit-sha>
```

---

<details>
<summary>Автоматические тесты Хекслета</summary>

Тесты запускаются на каждый коммит. За запуск отвечает файл `.github/workflows/hexlet-check.yml` — не удаляйте и не переименовывайте ни его, ни репозиторий.

</details>

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме. Этот репозиторий — один из таких проектов.
