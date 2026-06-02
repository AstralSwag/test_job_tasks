# Ansible Static Server

Проект для автоматизированной настройки сервера статики с использованием Ansible.

## Описание

Этот проект содержит Ansible плейбук и роли для настройки сервера раздачи статических файлов (изображений) через nginx. Тестовое окружение развертывается в Docker контейнере с Ubuntu 24.04.

## Требования

- Docker и Docker Compose
- Ansible 2.9+
- Python 3.8+

## Быстрый старт

### 1. Развертывание окружения

```bash
# Запуск контейнера с Ubuntu 24.04
docker compose up -d
```

### 2. Запуск Ansible плейбука

```bash
# Запуск всех ролей
ansible-playbook playbook.yml

# Запуск конкретной роли (с использованием тегов)
ansible-playbook playbook.yml --tags nginx
ansible-playbook playbook.yml --tags users
```

### 3. Проверка результатов

После успешного выполнения плейбука:

- **HTTP доступ**: http://localhost:8080/images
  - Список файлов: http://localhost:8080/images
  - Конкретное изображение: http://localhost:8080/images/filename.svg

- **SSH доступ**: `ssh ansible@localhost -p 2222` (пароль: ansible)

## Ansible роли

### 1. users
Управление пользователями и группами:
- Создание/удаление пользователей
- Настройка shell (bash/zsh)
- Установка паролей
- Добавление SSH ключей
- Управление группами

Конфигурация в `vars/users.yml`

### 2. zsh
Установка zsh и oh-my-zsh для пользователей с zsh shell.
Работает автоматически для пользователей с `shell: /bin/zsh`

### 3. ssh
Настройка SSH сервера:
- Запрет входа для root
- Запрет пустых паролей
- Логирование в режиме VERBOSE
- Отключение X11Forwarding

### 4. packages
Обновление системы и установка утилит:
- htop
- ncdu
- git
- nano

Список расширяется через `vars/packages.yml`

### 5. nginx
Установка и настройка nginx:
- Gzip сжатие для статики
- Логирование запросов
- Кэширование (1 час)
- Автоматический индекс файлов

Конфигурация в `vars/nginx.yml`

### 6. static
Заливка статических файлов на сервер.
Копирует содержимое папки `static/` в `/var/www/images/`

## Остановка окружения

```bash
# Остановка контейнера
docker compose down

# Остановка с удалением volumes
docker compose down -v
```

## Порты

- `2222` → SSH (22 внутри контейнера)
- `80` → HTTP (80 внутри контейнера)
