# Разработка PHP SDK в Docker

Проект: `bit-umc-php-sdk`; сервис Compose: `php`.

Сервис `php` предоставляет CLI PHP 8.4, Composer, PHPUnit и PHPStan. Репозиторий находится в файловой системе Ubuntu 24.04 (WSL 2) и монтируется в `/workspace`.

## Первый запуск

В Docker Desktop включи интеграцию WSL для `Ubuntu-24.04`. Выполни команды из корня репозитория в терминале Ubuntu.

Процессы в контейнере по умолчанию используют UID/GID `1000:1000`, чтобы Composer и инструменты проверки могли записывать файлы в проект. Если `id -u` или `id -g` показывают другие значения, задай `export BIT_UMC_DOCKER_USER="$(id -u):$(id -g)"` перед запуском Compose.

```bash
docker version
docker compose config --quiet
docker compose build
docker compose run --rm php php -v
docker compose run --rm php composer install
docker compose run --rm php composer check-platform-reqs
```

## Тесты и анализ

```bash
docker compose run --rm php php vendor/bin/phpunit --testsuite unit
docker compose run --rm php php vendor/bin/phpstan analyse --no-progress
```

Unit-тесты с fixtures не обращаются к реальной 1С. Интеграционные тесты запускаются **отдельно** и только против согласованной тестовой системы: некоторые операции меняют данные в 1С. `examples/index.php` автоматически не запускаем — он содержит примеры операций записи.

## Постоянно работающий контейнер

Если интерпретатор PhpStorm использует `docker compose exec`, сначала запусти сервис.

```bash
docker compose up -d
docker compose exec php php -v
docker compose stop
```

В PhpStorm открой корень проекта из файловой системы WSL. Для CLI-интерпретатора укажи `compose.yaml`, сервис `php`, PHP executable `php` и сопоставление корня проекта с `/workspace`.

## Файлы и секреты

- `.gitignore` исключает зависимости, локальные конфигурации и `.ai/creds` вместе с `.ai/`.
- `.dockerignore` допускает в контекст сборки только `docker/php/Dockerfile`.
- При запуске исходники доступны через bind mount, а каталог `/workspace/.ai` скрыт tmpfs-монтированием.
- `.dockerignore` **не** ограничивает видимость bind mount, поэтому не храните секреты в других доступных контейнеру папках.
- В контейнере `localhost` указывает на сам контейнер. Для сервиса на хосте Docker Desktop можно использовать `host.docker.internal`.
