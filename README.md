# Ansible Role: Lighthouse

[![License](https://img.shields.io/badge/license-MIT-brightgreen.svg)](LICENSE)

## Описание

Роль для установки и настройки Lighthouse - веб-интерфейса для мониторинга ClickHouse и Vector на Ubuntu 22.04/20.04.

Lighthouse - это легковесный веб-интерфейс от VK для визуализации и мониторинга логов в ClickHouse.

Роль выполняет следующие действия:

- Устанавливает Nginx и Git (опционально)
- Клонирует репозиторий Lighthouse из GitHub
- Настраивает права доступа к файлам
- Создаёт конфигурацию Nginx для обслуживания Lighthouse
- Запускает и активирует сервис Nginx

## Требования

- Ansible >= 2.12
- Ubuntu 22.04 (Jammy) или Ubuntu 20.04 (Focal)
- Права sudo на целевом хосте
- Доступ к интернету для клонирования репозитория

## Переменные роли

### defaults/main.yml

| Переменная                     | Описание                       | Значение по умолчанию                       |
| ------------------------------ | ------------------------------ | ------------------------------------------- |
| `lighthouse_repo`              | URL репозитория Lighthouse     | `"https://github.com/VKCOM/lighthouse.git"` |
| `lighthouse_location`          | Путь установки Lighthouse      | `"/var/www/lighthouse"`                     |
| `lighthouse_version`           | Ветка или тег для клонирования | `"master"`                                  |
| `lighthouse_nginx_manage`      | Управлять ли установкой Nginx  | `true`                                      |
| `lighthouse_nginx_user`        | Пользователь Nginx             | `"www-data"`                                |
| `lighthouse_nginx_port`        | Порт для веб-сервера           | `80`                                        |
| `lighthouse_nginx_server_name` | Server name для Nginx          | `"_"` (default server)                      |

### vars/main.yml

Технические переменные отсутствуют (роль использует только defaults).

## Зависимости

Роль не имеет зависимостей от других ролей.

**Опциональные зависимости:**

- Если `lighthouse_nginx_manage: false`, необходим предустановленный Nginx

## Пример использования

### Базовое использование (с установкой Nginx)

```yaml
---
- name: Install Lighthouse with Nginx
  hosts: lighthouse_servers
  become: yes

  roles:
    - role: lighthouse
```

### С кастомными переменными

```yaml
---
- name: Install Lighthouse with custom settings
  hosts: lighthouse_servers
  become: yes

  roles:
    - role: lighthouse
      vars:
        lighthouse_version: "v1.0.0"
        lighthouse_location: "/opt/lighthouse"
        lighthouse_nginx_port: 8080
        lighthouse_nginx_server_name: "lighthouse.example.com"
```

### Без управления Nginx (Nginx уже установлен)

```yaml
---
- name: Install Lighthouse without Nginx management
  hosts: lighthouse_servers
  become: yes

  roles:
    - role: lighthouse
      vars:
        lighthouse_nginx_manage: false
```

В этом случае роль:

- ✅ Клонирует репозиторий Lighthouse
- ❌ НЕ устанавливает Nginx
- ❌ НЕ создаёт конфигурацию Nginx
- ❌ НЕ управляет сервисом Nginx

**Важно:** Вам нужно самостоятельно настроить веб-сервер для обслуживания файлов из `{{ lighthouse_location }}`.

### Использование с tags

```yaml
# Установить только Lighthouse без настройки Nginx
ansible-playbook site.yml --tags lighthouse --skip-tags nginx
```

## Конфигурация Nginx

Роль создаёт конфигурацию Nginx (`/etc/nginx/sites-available/default`) со следующими параметрами:

- **Listen:** `{{ lighthouse_nginx_port }}` (по умолчанию 80)
- **Server name:** `{{ lighthouse_nginx_server_name }}` (по умолчанию `_`)
- **Root:** `{{ lighthouse_location }}` (по умолчанию `/var/www/lighthouse`)
- **Index:** `index.html`
- **Cache-Control:** HTML файлы кэшируются на 3600 секунд

## Handlers

Роль использует следующие handlers:

- `reload nginx` - плавная перезагрузка конфигурации Nginx (без разрыва соединений)

Handler вызывается автоматически при изменении конфигурации Nginx.

## Теги

Роль использует следующие теги:

- `lighthouse` - применяется ко всем задачам роли

## Структура файлов

```
lighthouse-role/
├── tasks/
│   └── main.yml              # Основные задачи установки
├── handlers/
│   └── main.yml              # Обработчики событий
├── templates/
│   └── lighthouse-nginx.conf.j2  # Конфигурация Nginx
├── defaults/
│   └── main.yml              # Переменные по умолчанию
├── vars/
│   └── main.yml              # Внутренние переменные (пусто)
├── meta/
│   └── main.yml              # Метаданные роли
└── README.md                 # Документация
```

## Особенности работы роли

### Обновление Lighthouse

⚠️ **Важно:** Роль **полностью удаляет** директорию `{{ lighthouse_location }}` перед клонированием репозитория.

Это означает:

- При каждом запуске роли репозиторий клонируется заново
- Любые локальные изменения в файлах Lighthouse будут потеряны

Если вы хотите сохранить локальные изменения, рассмотрите возможность:

1. Форкнуть репозиторий Lighthouse
2. Указать свой форк в `lighthouse_repo`
3. Использовать свою ветку в `lighthouse_version`

### Graceful reload Nginx

Роль использует `reload` вместо `restart` для Nginx, что означает:

- ✅ Конфигурация перечитывается без остановки сервиса
- ✅ Активные соединения не разрываются
- ✅ Нулевой downtime при обновлении конфигурации

## Устранение неполадок

### Nginx не запускается после установки

Проверьте логи Nginx:

```bash
journalctl -u nginx -n 50
```

Проверьте конфигурацию:

```bash
nginx -t
```

### Lighthouse отображается некорректно

1. Проверьте, что файлы склонированы:

```bash
   ls -la /var/www/lighthouse
```

2. Проверьте права доступа:

```bash
   ls -ld /var/www/lighthouse
   # Должно быть: drwxr-xr-x www-data www-data
```

3. Проверьте конфигурацию Nginx:

```bash
   cat /etc/nginx/sites-available/default
```

### Ошибка клонирования репозитория

Проверьте доступ к GitHub:

```bash
curl -I https://github.com
```

Если проблемы с сетью, временно используйте HTTPS вместо SSH:

```yaml
lighthouse_repo: "https://github.com/VKCOM/lighthouse.git"
```

## Интеграция с ClickHouse и Vector

Lighthouse предназначен для работы с ClickHouse. Для полноценного использования:

1. Установите ClickHouse (используйте роль `clickhouse`)
2. Установите Vector для сбора логов (используйте роль `vector`)
3. Установите Lighthouse (эта роль)
4. Откройте браузер: `http://<lighthouse-server-ip>`
5. Подключитесь к вашему ClickHouse серверу через веб-интерфейс

## Поддерживаемые платформы

- Ubuntu 22.04 (Jammy Jellyfish)
- Ubuntu 20.04 (Focal Fossa)

## Безопасность

⚠️ **Рекомендации по безопасности:**

1. **Измените порт по умолчанию (80)** на нестандартный или используйте reverse proxy
2. **Настройте HTTPS** через Let's Encrypt или самоподписанный сертификат
3. **Ограничьте доступ** через firewall (ufw, iptables)
4. **Используйте authentication** на уровне Nginx (basic auth)

Пример настройки basic auth:

```yaml
- name: Setup basic auth for Lighthouse
  hosts: lighthouse_servers
  tasks:
    - name: Install apache2-utils
      apt:
        name: apache2-utils

    - name: Create htpasswd
      command: htpasswd -bc /etc/nginx/.htpasswd admin SecurePassword123
```

## Лицензия

MIT

## Автор

Dmitry Pavlenko  
GitHub: [@PavlenkoDm](https://github.com/PavlenkoDm)

## Ссылки

- [Lighthouse GitHub](https://github.com/VKCOM/lighthouse)
- [ClickHouse документация](https://clickhouse.com/docs)
- [Nginx документация](https://nginx.org/ru/docs/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
