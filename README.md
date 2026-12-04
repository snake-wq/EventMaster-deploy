# EventMaster-deploy

Репозиторий для развёртывания приложения EventMaster.

Здесь находятся настройки Docker Compose, Nginx, HTTPS и GitHub Actions.

Исходный код приложения хранится отдельно:

[EventMaster](https://github.com/YOUR_GITHUB_USERNAME/EventMaster)

## Что используется

| Компонент | Назначение |
|---|---|
| Docker | Контейнеризация приложения |
| Docker Compose | Запуск и управление контейнерами |
| Nginx | Обработка входящих запросов |
| HTTPS | Защищённое соединение |
| mkcert | Создание локальных SSL-сертификатов |
| GitHub Actions | Автоматическая сборка |
| GHCR | Хранение Docker-образов |

## Структура

```text
EventMaster-deploy/
├── .github/
│   └── workflows/
│       └── docker-build.yml
├── nginx/
│   └── nginx.conf
├── certs/
│   └── .gitkeep
├── screenshots/
├── docker-compose.yml
└── README.md
```

Исходный код приложения не хранится в этом репозитории.

## Требования

Для запуска необходимы:

- Windows, Linux или macOS;
- Git;
- Docker Desktop;
- Docker Compose;
- mkcert;
- локальный репозиторий EventMaster.

## Подготовка

Оба репозитория должны находиться в одной папке:

```text
Вебка/
├── EventMaster/
└── EventMaster-deploy/
```

Клонирование:

```powershell
git clone https://github.com/YOUR_GITHUB_USERNAME/EventMaster.git

git clone https://github.com/YOUR_GITHUB_USERNAME/EventMaster-deploy.git
```

## Настройка HTTPS

Для локального HTTPS используется mkcert.

Установка локального центра сертификации:

```powershell
mkcert -install
```

Создание сертификата:

```powershell
cd EventMaster-deploy

mkdir certs

mkcert -key-file certs/localhost-key.pem -cert-file certs/localhost.pem eventmaster.localhost localhost
```

Сертификаты остаются на компьютере и не загружаются в GitHub.

## Настройка Firebase

Firebase используется приложением EventMaster.

Сервисный ключ необходимо хранить отдельно от исходного кода и передавать контейнеру при запуске.

Файл с ключом не должен попадать в GitHub.

Путь к ключу и его имя должны соответствовать настройкам `docker-compose.yml` и приложения.

## Запуск приложения

Перейди в папку репозитория:

```powershell
cd EventMaster-deploy
```

Сборка и запуск:

```powershell
docker compose up --build -d
```

Проверка контейнеров:

```powershell
docker compose ps
```

Открытие приложения:

https://eventmaster.localhost

## Остановка приложения

```powershell
docker compose down
```

Просмотр журналов:

```powershell
docker compose logs -f
```

Журнал приложения:

```powershell
docker compose logs -f app
```

Журнал Nginx:

```powershell
docker compose logs -f nginx
```

## GitHub Actions

Автоматическая сборка организована между двумя репозиториями.

### Как работает

1. Разработчик отправляет изменения в `main` репозитория EventMaster.
2. Workflow `notify-deploy.yml` отправляет событие в EventMaster-deploy.
3. Workflow `docker-build.yml` получает исходный код обоих репозиториев.
4. Docker собирает образ приложения.
5. Образ публикуется в GitHub Container Registry (GHCR).

Сборка также может быть запущена вручную через вкладку Actions.

### Необходимые секреты

В репозитории EventMaster:

- `DEPLOY_REPO_TOKEN` — токен для отправки события во второй репозиторий.

В репозитории EventMaster-deploy:

- `REPOS_READ_TOKEN` — токен для получения исходного кода основного репозитория, если он приватный.

`GITHUB_TOKEN` для публикации образа предоставляется GitHub Actions автоматически.

## Переменные окружения и секреты

Секретные данные не хранятся в репозитории.

Используются следующие конфигурационные данные:

- `FIREBASE_CREDENTIALS_PATH` — путь к ключу Firebase;
- `DEPLOY_REPO_TOKEN` — токен уведомления второго репозитория;
- `REPOS_READ_TOKEN` — токен доступа к исходному коду;
- `GITHUB_TOKEN` — автоматический токен GitHub Actions.

Значения секретов не указываются в документации.

## Устранение ошибок

### Контейнер с таким именем уже существует

Ошибка:

```text
Conflict. The container name is already in use
```

Решение:

```powershell
docker rm -f eventmaster_app
docker rm -f eventmaster_nginx
docker compose up -d
```

### Не удаётся подключиться по HTTPS

Проверь наличие сертификатов в `certs`, корректность путей в Nginx и установку локального центра сертификации mkcert.

### Контейнер приложения не запускается

Посмотри журнал:

```powershell
docker compose logs app
```

### Ошибка подключения Firebase

Проверь наличие сервисного ключа, путь к нему и настройки доступа Firebase.

## Публикация на реальном сервере

Для публикации EventMaster в Интернете необходимо:

1. Арендовать сервер.
2. Установить Docker и Docker Compose.
3. Настроить домен и DNS.
4. Выпустить действующий SSL/TLS-сертификат.
5. Настроить Nginx.
6. Передать секреты Firebase безопасным способом.
7. Настроить автоматическое обновление приложения из GHCR.
8. Проверить доступность приложения и защиту данных.

Локальный адрес `eventmaster.localhost` для публичного доступа не используется.

## Скриншоты

Результаты практической работы сохраняются в папке `screenshots/`.

Рекомендуется приложить:

- список запущенных контейнеров;
- результат `docker compose ps`;
- страницу EventMaster с HTTPS;
- вкладку Network браузера;
- успешную сборку GitHub Actions.

## Автор

Гудков Пётр Андреевич

Учебный проект.
