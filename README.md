# Bitrix Docker Environment

Базовое Docker-окружение для локальной разработки проектов на 1C-Битрикс.

## Что входит

- PHP-FPM 8.2 с расширениями для Битрикс, Composer, Redis, AMQP и Xdebug.
- Альтернативный контейнер PHP-FPM 7.4 для старых проектов.
- Nginx с HTTP/HTTPS и конфигом виртуального хоста `site.localhost`.
- MySQL 8.0 с локальным хранилищем данных.
- phpMyAdmin на порту `9999`.
- Redis, Memcached и Sphinx.

## Требования

- Docker
- Docker Compose
- Свободные локальные порты `80`, `443`, `6379` и `9999`

## Быстрый старт

1. Склонируйте репозиторий:

   ```bash
   git clone <repo-url> bitrix-env
   cd bitrix-env
   ```

2. Создайте директорию для файлов сайта:

   ```bash
   mkdir -p public_html
   ```

3. Положите файлы проекта Битрикс в `public_html`.

4. Добавьте домен в hosts-файл:

   ```text
   127.0.0.1 site.localhost
   ```

5. Запустите окружение:

   ```bash
   docker compose up -d --build
   ```

6. Откройте сайт:

   ```text
   http://site.localhost
   https://site.localhost
   ```

   Сертификат в `docker/nginx/ssl` самоподписанный, поэтому браузер может показать предупреждение.

## Доступы к MySQL

- Host: `mysql`
- Port: `3306`
- Database: `bitrix`
- User: `bitrix`
- Password: `bitrix_password`
- Root password: `bitrix_root_password`

Для подключения из контейнеров используйте host `mysql`. phpMyAdmin доступен по адресу:

```text
http://localhost:9999
```

## Импорт дампа базы

Файлы из директории `dump` автоматически выполняются при первом создании контейнера MySQL. Например:

```bash
mkdir -p dump
cp database.sql dump/
docker compose up -d mysql
```

Если база уже была создана, автоматический импорт повторно не запустится. Для пересоздания локальной базы остановите контейнеры и удалите директорию `sql_data`.

## PHP 8.2 и PHP 7.4

По умолчанию Nginx отправляет PHP-запросы в сервис `php` на PHP 8.2:

```nginx
fastcgi_pass php:9000;
```

Если проекту нужен PHP 7.4, замените значение в `docker/nginx/bitrix.conf`:

```nginx
fastcgi_pass php7:9000;
```

После изменения перезапустите Nginx:

```bash
docker compose restart nginx
```

## Xdebug

Xdebug включен в PHP 8.2 и настроен в `docker/php/xdebug.ini`.

Текущие значения:

- Port: `9003`
- IDE key: `VSCODE`
- Client host: `172.17.0.1`

Если Docker использует другой gateway-адрес, измените `xdebug.client_host` и перезапустите PHP:

```bash
docker compose restart php
```

## Прокси для upload

В `docker/nginx/bitrix.conf` есть блок:

```nginx
location /upload {
    proxy_pass https://site.localhost/;
}
```

Он полезен, если в локальной копии нет директории `upload`, а файлы нужно брать с внешнего стенда. Для реального проекта замените `https://site.localhost/` на нужный адрес или удалите этот блок.

## Полезные команды

```bash
docker compose up -d --build
docker compose down
docker compose logs -f nginx
docker compose logs -f php
docker compose exec php bash
docker compose exec mysql mysql -uroot -p
```

## Локальные данные

Эти директории не коммитятся:

- `public_html` - файлы конкретного проекта.
- `dump` - SQL-дампы для импорта.
- `sql_data` - данные MySQL.
- `search_data` - индексы Sphinx.

Значения паролей в `docker-compose.yml` предназначены только для локальной разработки. Перед использованием в командной среде замените их на свои.
