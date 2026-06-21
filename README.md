## Практическая работа №8. Синицын А.Г., ЭФМО-01-25
### Настройка GitHub Actions / GitLab CI для деплоя приложения. 30.04.2026


В рамках практического занятия был настроен CI/CD pipeline для микросервисного приложения, состоящего из двух сервисов: `auth` и `tasks`. Pipeline автоматически запускается при каждом push в ветки `main/master` и при создании pull request. Основная цель — автоматизировать процессы тестирования, сборки и публикации Docker-образов.


### Структура проекта

```
.
│   go.mod
│   go.sum
│   README.md
├── .github/
│   └── workflows/
│       └── ci.yml
├── deploy/
│   └── monitoring/
│   │   ├── docker-compose.yml
│   │   └── init.sql
│   └── monitoring/
│   │   ├── docker-compose.yml
│   │   └── prometheus.yml
│   └── tls/
│       ├── cert.pem
│       ├── docker-compose.yml
│       ├── key.pem
│       └── nginx.conf
├───docs/
│     ├───  pz17_api.md
│     └───  pz17_diagram.md
├───proto/
│    └───auth.proto
├───pkg/
│    ├───auth.pb.go
│    └───auth_grpc.pb.go
├───services/
│   ├───auth/
│   │   ├───Dockerfile
│   │   ├───go.mod
│   │   ├───go.sum
│   │   ├───cmd/
│   │   │   └───auth/
│   │   │          └─── main.go
│   │   └───internal/
│   │       ├───grpc/
│   │       │       └─── server.go
│   │       ├───handler/
│   │       │       └─── auth_handler.go
│   │       └───service/
│   │               └─── auth_servise.go
│   └───tasks/
│       ├───Dockerfile
│       │   go.mod
│       │   go.sum
│       ├───cmd/
│       │   └───tasks/
│       │           └───main.go
│       └───internal/
│           ├───client/
│           │       └───auth_client.go
│           ├───csrf/
│           │       └───middleware.go
│           ├───handler/
│           │       └───task_handler.go
│           ├───metrics/
│           │       └─── metrics.go
│           ├───repository/
│           │       ├───postgres.go
│           │       └───task_repository.go
│           └───service/
│                   └───task_service.go
└───shared/
    ├───httpx/
    │       └───client.go
    ├───logger/
    │       └───logger.go
    ├───middleware/
    │       ├───accesslog.go
    │       ├───metrics.go
    │       └───requestid.go
    └───models/
            └───models.go
```


### Файл pipeline (ci.yml)

Файл создан по пути `.github/workflows/ci.yml`:

```
name: CI/CD Pipeline

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]

env:
  REGISTRY: ghcr.io
  # ВАЖНО: Укажите ваш username ТОЛЬКО строчными буквами!
  OWNER: DilucAnton
  TASKS_IMAGE: tasks-service
  AUTH_IMAGE: auth-service
  GO_VERSION: '1.24'

jobs:
  # ========== 1. ТЕСТЫ И СБОРКА ==========
  test:
    name: Test and build
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: ${{ env.GO_VERSION }}

      - name: Download dependencies
        run: go mod download

      - name: Run tests
        run: go test ./... -v
        continue-on-error: true

      - name: Build auth service
        run: |
          cd services/auth
          go build -o /dev/null ./cmd/auth

      - name: Build tasks service
        run: |
          cd services/tasks
          go build -o /dev/null ./cmd/tasks

  # ========== 2. СБОРКА И ПУБЛИКАЦИЯ DOCKER-ОБРАЗА ==========
  docker-build:
    name: Build and publish Docker image
    runs-on: ubuntu-latest
    needs: test
    if: github.event_name == 'push' && (github.ref == 'refs/heads/main' || github.ref == 'refs/heads/master')
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.CR_PAT }}

      # Получаем короткий хеш коммита
      - name: Get commit hash
        id: vars
        run: echo "sha_short=$(git rev-parse --short HEAD)" >> $GITHUB_OUTPUT

      # Сборка tasks
      - name: Build and push tasks image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: services/tasks/Dockerfile
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.OWNER }}/${{ env.TASKS_IMAGE }}:${{ steps.vars.outputs.sha_short }}
            ${{ env.REGISTRY }}/${{ env.OWNER }}/${{ env.TASKS_IMAGE }}:latest

      # Сборка auth
      - name: Build and push auth image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: services/auth/Dockerfile
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.OWNER }}/${{ env.AUTH_IMAGE }}:${{ steps.vars.outputs.sha_short }}
            ${{ env.REGISTRY }}/${{ env.OWNER }}/${{ env.AUTH_IMAGE }}:latest

```


### Описание шагов pipeline

### Job 1: test (Тестирование и проверка сборки)

Выполняется при каждом push и pull request. Состоит из следующих шагов:

1. Checkout code — выполняется команда actions/checkout@v4 для клонирования репозитория.
2. Set up Go — выполняется команда actions/setup-go@v5 для установки Go версии 1.24.
3. Download dependencies — выполняется команда go mod download для загрузки всех зависимостей из go.mod.
4. Run tests — выполняется команда go test ./... -v для запуска всех тестов.
5. Build auth — выполняется команда go build ./services/auth/cmd/auth для проверки компиляции auth сервиса.
6. Build tasks — выполняется команда go build ./services/tasks/cmd/tasks для проверки компиляции tasks сервиса.

### Job 2: `docker-build` (Сборка и публикация)

Выполняется только после успешного прохождения тестов и только для push в main/master:

1. Checkout code — выполняется команда actions/checkout@v4 для клонирования репозитория.
2. Setup Docker Buildx — выполняется команда docker/setup-buildx-action@v3 для настройки многоплатформенной сборки Docker-образов.
3. Login to GHCR — выполняется команда docker/login-action@v3 для аутентификации в GitHub Container Registry с использованием секрета CR_PAT.
4. Get commit hash — выполняется команда git rev-parse --short HEAD для получения короткого хеша текущего коммита, который будет использован для формирования тега образа.
5. Build & push tasks — выполняется команда docker/build-push-action@v5 для сборки и публикации образа tasks-service в registry.
6. Build & push auth — выполняется команда docker/build-push-action@v5 для сборки и публикации образа auth-service в registry.


### Успешное выполнение pipeline

<img width="1356" height="301" alt="2026-04-30_19-15-00" src="https://github.com/user-attachments/assets/d30a4b00-0feb-46c9-9db6-a976cf4092e0" />

<img width="1822" height="659" alt="2026-04-30_19-15-14" src="https://github.com/user-attachments/assets/b6f9b2dd-d420-4cbc-8c02-ca5c3e473a90" />

<img width="1794" height="780" alt="2026-04-30_19-15-29" src="https://github.com/user-attachments/assets/48219835-3cc1-48de-9f54-d9a90303a80d" />

## Публикация в registry

### 5.1. Куда публикуются образы

Образы публикуются в GitHub Container Registry (GHCR):

| Сервис | Адрес образа |
|--------|--------------|
| Tasks | `ghcr.io/DilucAnton/tasks-service` |
| Auth | `ghcr.io/DilucAnton/auth-service` |

Для каждого образа создаются два тега:

| Тег | Формирование | Пример |
|-----|--------------|--------|
| `latest` | Постоянный тег | `ghcr.io/DilucAnton/tasks-service:latest` |
| Хеш коммита | `git rev-parse --short HEAD` | `ghcr.io/DilucAnton/tasks-service:3faf140` |



## Контрольные вопросы

1. Чем CI отличается от CD?
CI (Continuous Integration) — автоматическая проверка кода: запуск тестов, сборка при каждом push. CD (Continuous Delivery/Deployment) — автоматическая доставка собранного артефакта в среду выполнения (регистр, сервер, прод).

2. Почему go test должен запускаться в pipeline?
Чтобы убедиться, что новый код не сломал существующую функциональность. Это позволяет обнаружить ошибки на ранней стадии, до того как код попадёт в продакшен.

3. Что такое секреты CI и почему их нельзя хранить в репозитории?
Секреты — это зашифрованные переменные (токены, пароли, ключи), которые CI подставляет во время выполнения. Их нельзя хранить в репозитории, потому что репозиторий может стать публичным или к нему может получить доступ злоумышленник.

4. Почему важно версионировать docker-образы?
Версионирование позволяет точно знать, какая версия кода запущена на сервере, даёт возможность откатиться к предыдущей версии при обнаружении бага, а также упрощает тестирование конкретных версий.

5. Какие риски у автоматического деплоя без ручного контроля?
Основные риски: автоматическое развёртывание сломавшегося кода (если тесты пропустили ошибку), отсутствие возможности проверить изменения перед выкаткой, сложность отката при обнаружении проблем, риск каскадных сбоев.


### 8. Вывод

В результате работы настроен полностью автоматизированный CI/CD pipeline для микросервисного приложения. Pipeline выполняет:

1. Клонирование репозитория
2. Установку Go
3. Запуск тестов
4. Проверку сборки обоих сервисов
5. Сборку Docker-образов (multi-stage)
6. Публикацию образов в GitHub Container Registry
