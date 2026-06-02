# Static Files Role

Роль для заливки статических файлов на сервер.

## Возможности

- Создание директории для статики
- Копирование файлов с локальной машины на сервер
- Настройка корректных прав доступа

## Требования

- Директория `static/` в корне плейбука
- Настроенный nginx (роль nginx должна быть выполнена ранее)

## Переменные

```yaml
nginx_static_path: /var/www/images  # Путь для размещения статики
```

## Задачи

1. **Ensure static directory exists** - создание директории
2. **Copy static files** - копирование файлов через synchronize
3. **Set correct permissions** - установка прав www-data:www-data

## Особенности

- Использует модуль `synchronize` для эффективного копирования
- Выполняется с локальной машины (delegate_to: localhost)
- Рекурсивное копирование всех файлов и подпапок
- Права 0755 для доступности nginx

## Пример использования

```yaml
- hosts: webservers
  roles:
    - role: nginx
    - role: static  # После nginx
```

## Структура файлов

```
playbook-dir/
├── static/
│   ├── image1.svg
│   ├── image2.png
│   └── subfolder/
│       └── image3.jpg
```

Все эти файлы будут скопированы в `nginx_static_path` на целевом сервере.
