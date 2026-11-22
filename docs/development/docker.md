# Разработка PHP SDK в Docker

Проект: `bit-umc-php-sdk`; сервис Compose: `php`.

Это окружение для **CLI PHP 8.4**, Composer, PHPUnit и PHPStan. Веб-сервер и БД не требуются. Исходники остаются на диске Windows и монтируются в `/workspace`.

## Первый запуск

Из корня репозитория в PowerShell:

```powershell
docker compose config --quiet
docker compose build
docker compose run --rm php php -v
docker compose run --rm php composer install
docker compose run --rm php composer check-platform-reqs
```

## Тесты и анализ

```powershell
docker compose run --rm php php vendor/bin/phpunit --testsuite unit
docker compose run --rm php php vendor/bin/phpstan analyse --no-progress
```

Unit-тесты с fixtures не обращаются к реальной 1С. Интеграционные тесты запускаются **отдельно** и только против согласованной тестовой системы: некоторые операции меняют данные в 1С. `examples/index.php` автоматически не запускаем — он содержит примеры операций записи.

## Постоянно работающий контейнер

Если PhpStorm настроен на `docker compose exec`:

```powershell
docker compose up -d
docker compose exec php php -v
docker compose stop
```

Для CLI-интерпретатора PhpStorm используй Compose-сервис `php`, PHP executable `php` и сопоставление корня проекта с `/workspace`.

## Файлы и секреты

- `.gitignore` исключает зависимости, локальные конфигурации и `.ai/creds` вместе с `.ai/`.
- `.dockerignore` допускает в контекст сборки только `docker/php/Dockerfile`.
- При запуске исходники доступны через bind mount, а каталог `/workspace/.ai` скрыт tmpfs-монтированием.
- `.dockerignore` **не** ограничивает видимость bind mount, поэтому не храните секреты в других доступных контейнеру папках.
- Пример `host: localhost` внутри контейнера относится к самому контейнеру, а не к Windows. Для сервисов на хосте Docker Desktop при необходимости можно использовать `host.docker.internal`.
