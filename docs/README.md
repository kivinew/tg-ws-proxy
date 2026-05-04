# 🚀 TG WS Proxy

[![GitHub Release](https://img.shields.io/github/v/release/Flowseal/tg-ws-proxy?style=for-the-badge&logo=github)](https://github.com/Flowseal/tg-ws-proxy/releases)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![MIT License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![GitHub Downloads](https://img.shields.io/github/downloads/Flowseal/tg-ws-proxy/total?style=for-the-badge&logo=github)](https://github.com/Flowseal/tg-ws-proxy/releases)

> **Локальный MTProto-прокси** для Telegram Desktop, который **ускоряет работу Telegram** 🎯, перенаправляя трафик через WebSocket-соединения.
> 
> ✨ Данные передаются в том же зашифрованном виде | 🔒 Без сторонних серверов | ⚡ Максимально быстро

---

## 📋 Содержание

- [Как это работает](#-как-это-работает)
- [Возможности](#-возможности)
- [Быстрый старт](#-быстрый-старт)
- [Поддержка](#-поддержка)
- [Лицензия](#-лицензия)

---

## 🔄 Как это работает

## 🔄 Как это работает

```
┌─────────────────────────────────────────────────────────────┐
│  Telegram Desktop                                           │
│  ↓                                                          │
│  MTProto Proxy (127.0.0.1:1443)  ← TG WS Proxy Server       │
│  ↓                                                          │
│  WebSocket (TLS) ↔ Telegram DC  (Обход блокировок)         │
└─────────────────────────────────────────────────────────────┘
```

### Процесс подключения:

1. 🖥️ Приложение поднимает MTProto прокси на `127.0.0.1:1443`
2. 🔍 Перехватывает подключения к IP-адресам Telegram
3. 📊 Извлекает DC ID из MTProto obfuscation init-пакета
4. 🌐 Устанавливает WebSocket-соединение (TLS) к соответствующему DC через домены Telegram
5. ♻️ При недоступности WS (302 redirect) — автоматически переключается на CfProxy или TCP

---

## ✨ Возможности

| Функция | Описание |
|---------|----------|
| 🚀 **Ускорение** | WebSocket-соединения для более быстрого трафика |
| 🔒 **Безопасность** | Весь трафик остаётся зашифрованным MTProto |
| 🛡️ **Обход** | Автоматический обход блокировок через CF Proxy |
| 💻 **Локально** | Работает без дополнительных серверов |
| 📊 **Логирование** | Подробная статистика и логи подключений |
| 🔄 **Авто-переключение** | Резервные каналы при недоступности основного |
| ⚙️ **Конфигурируемо** | Полная поддержка кастомизации через GUI |
| 🖼️ **Системный трей** | Удобное управление из трея (Windows/macOS) |

---

## 🚀 Быстрый старт

### ⚠️ Важно: Проблемы с загрузкой медиа?

> [!IMPORTANT]
> Если фото/видео не загружаются, **удалите в настройках всё, кроме `4:149.154.167.220`** в поле DC->IP.
>
> Если не помогло, полностью очистите это поле.
> 
> 📚 Для расширенной настройки см. [CfProxy.md](CfProxy.md)

### ⚠️ Предупреждение: Антивирусы

> [!CAUTION]
> Антивирусы часто ошибочно помечают приложение как вирус из-за упаковщика.
>
> **Решение:**
> 1. Попробуйте версию для Win7 (функционал идентичен)
> 2. Отключите антивирус, скачайте, добавьте в исключения
> 3. Проверьте детекты на [VirusTotal](https://www.virustotal.com/)

---

## 💻 Установка

```shell
# Установка без AUR-helper
git clone https://aur.archlinux.org/tg-ws-proxy-bin.git
cd tg-ws-proxy-bin
makepkg -si

# При помощи AUR-helper
paru -S tg-ws-proxy-bin

# Если вы установили -cli пакет, то запуск осуществляется через systemctl, где 8888 - это номер порта,
# разделитель ":" и secret, который можно сгенерировать командой: openssl rand -hex 16
sudo systemctl start tg-ws-proxy@8888:3075abe65830f0325116bb0416cadf9f
```

Для остальных дистрибутивов можно использовать **`TgWsProxy_linux_amd64`** (бинарный файл для x86_64).

```bash
chmod +x TgWsProxy_linux_amd64
./TgWsProxy_linux_amd64
```

При первом запуске откроется окно с инструкцией. Приложение работает в системном трее (требуется AppIndicator).

## Установка из исходников

### Консольный proxy

Для запуска только proxy без tray-интерфейса достаточно базовой установки:

```bash
pip install -e .
tg-ws-proxy
```

### Windows 7/10+

```bash
pip install -e .
tg-ws-proxy-tray-win
```

### macOS

```bash
pip install -e .
tg-ws-proxy-tray-macos
```

### Linux

```bash
pip install -e .
tg-ws-proxy-tray-linux
```

### Консольный режим из исходников

```bash
tg-ws-proxy [--port PORT] [--host HOST] [--dc-ip DC:IP ...] [-v]
```

**Аргументы:**

| Аргумент | По умолчанию | Описание |
|---|---|---|
| `--port` | `1443` | Порт прокси |
| `--host` | `127.0.0.1` | Хост прокси |
| `--secret` | `random` | 32-значный hex-ключ для авторизации клиентов |
| `--dc-ip` | `2:149.154.167.220`, `4:149.154.167.220` | Целевой IP для DC (можно указать несколько раз) |
| `--no-cfproxy` | `false` | Отключить попытку [проксирования через Cloudflare](https://github.com/Flowseal/tg-ws-proxy/blob/main/docs/CfProxy.md) |
| `--cfproxy-domain` | | Указать свой домен для проксирования через Cloudflare. [Подробнее тут](https://github.com/Flowseal/tg-ws-proxy/blob/main/docs/CfProxy.md) |
| `--cfproxy-priority` | `true` | Пробовать проксировать через Cloudflare перед прямым TCP подключением |
| `--fake-tls-domain` | | Включить Fake TLS (ee-secret) маскировку с указанным SNI-доменом |
| `--proxy-protocol` | выкл. | Принимать HAProxy PROXY protocol v1 (для работы за nginx/haproxy с `proxy_protocol on`) |
| `--buf-kb` | `256` | Размер буфера в КБ |
| `--pool-size` | `4` | Количество заготовленных соединений на каждый DC |
| `--log-file` | выкл. | Путь к файлу, в который будут сохраняться логи |
| `--log-max-mb` | `5` | Максимальный размер файла логов в МБ (после идёт перезапись) |
| `--log-backups` | `0` | Количество сохранений логов после перезаписи |
| `-v`, `--verbose` | выкл. | Подробное логирование (DEBUG) |

**Примеры:**

```bash
# Стандартный запуск
tg-ws-proxy

# Другой порт и дополнительные DC
tg-ws-proxy --port 9050 --dc-ip 1:149.154.175.205 --dc-ip 2:149.154.167.220

# С подробным логированием
tg-ws-proxy -v

# Fake TLS маскировка (ee-secret)
tg-ws-proxy --fake-tls-domain example.com
```

## Fake TLS + nginx upstream
### Домен (`--fake-tls-domain`) должен указывать на тот же IP, на котором стоит прокси

**Пример `nginx.conf` (stream):**

```nginx
upstream mtproto {
    server 127.0.0.1:8446;
}

map $ssl_preread_server_name $sni_name {
    hostnames;
    example.com mtproto;
    # if you have xray with selfsni running:
    # sub.example.com  www;
    # default xray;
}

# upstream xray {
#     server 127.0.0.1:8443;
# }
# 
# upstream www {
#     server 127.0.0.1:7443;
# }

server {
    proxy_protocol on;
    set_real_ip_from unix:;
    listen          443;
    proxy_pass      $sni_name;
    ssl_preread     on;
}
```

**Запуск прокси за nginx:**

```bash
python3 proxy/tg_ws_proxy.py \
  --port 8446 \
  --host 127.0.0.1 \
  --fake-tls-domain example.com \
  --proxy-protocol \
  --secret <32-hex-chars>
```

Ссылка для подключения будет в формате `ee`-секрета:

```
tg://proxy?server=your.domain.com&port=443&secret=ee<secret><domain_hex>
```

## Файлы конфигурации Tray-приложения

Tray-приложение хранит данные в:

- **Windows:** `%APPDATA%/TgWsProxy`
- **macOS:** `~/Library/Application Support/TgWsProxy`
- **Linux:** `~/.config/TgWsProxy` (или `$XDG_CONFIG_HOME/TgWsProxy`)

```json
{
  "host": "127.0.0.1",
  "port": 1443,
  "secret": "...",
  "dc_ip": [
    "2:149.154.167.220",
    "4:149.154.167.220"
  ],
  "verbose": false,
  "buf_kb": 256,
  "pool_size": 4,
  "log_max_mb": 5.0,
  "check_updates": true,
  "cfproxy": true,
  "cfproxy_priority": true,
  "cfproxy_user_domain": "",
  "appearance": "auto"
}
```

Ключ **`check_updates`** — при `true` при запросе к GitHub сравнивается версия с последним релизом (только уведомление и ссылка на страницу загрузки). На Windows в конфиге может быть **`autostart`** (автозапуск при входе в систему).

## Автоматическая сборка

Проект содержит спецификации PyInstaller ([`packaging/windows.spec`](../packaging/windows.spec), [`packaging/macos.spec`](../packaging/macos.spec), [`packaging/linux.spec`](../packaging/linux.spec)) и GitHub Actions workflow ([`.github/workflows/build.yml`](../.github/workflows/build.yml)) для автоматической сборки.

Минимально поддерживаемые версии ОС для текущих бинарных сборок:

- Windows 10+ для `TgWsProxy_windows.exe`
- Windows 7 (x64) для `TgWsProxy_windows_7_64bit.exe`
- Windows 7 (x32) для `TgWsProxy_windows_7_32bit.exe`
- Intel macOS 10.15+
- Apple Silicon macOS 11.0+
- Linux x86_64 (требуется AppIndicator для системного трея)

## Лицензия

[MIT License](https://github.com/Flowseal/tg-ws-proxy/blob/main/LICENSE)
