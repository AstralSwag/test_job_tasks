# Nginx Role

Роль для установки и настройки nginx веб-сервера для раздачи статических файлов.

## Возможности

- Установка nginx
- Настройка gzip сжатия
- Настройка логирования
- Настройка кэширования
- Создание vhost для статики
- Автоматический индекс файлов

## Требования

Нет специальных требований.

## Переменные

```yaml
nginx_server_name: localhost
nginx_port: 80
nginx_static_path: /var/www/images
nginx_cache_time: 1h
nginx_gzip_enabled: true
nginx_gzip_types:
  - image/svg+xml
  - image/png
nginx_log_path: /var/log/nginx
nginx_access_log_format: combined
```

## Шаблоны

- `nginx.conf.j2` - основная конфигурация nginx
- `static-server.conf.j2` - vhost для статического сервера

## Handlers

- `reload nginx` - перезагрузка конфигурации
- `restart nginx` - перезапуск сервиса

## Пример использования

```yaml
- hosts: webservers
  roles:
    - role: nginx
```

## Результат

После применения роли:
- nginx установлен и запущен
- Статика доступна по пути /images
- Включено gzip сжатие
- Настроено кэширование
- Включено логирование
