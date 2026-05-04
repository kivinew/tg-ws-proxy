# 🚀 TG WS Proxy

[![GitHub Release](https://img.shields.io/github/v/release/Flowseal/tg-ws-proxy?style=for-the-badge&logo=github)](https://github.com/Flowseal/tg-ws-proxy/releases)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![MIT License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![GitHub Downloads](https://img.shields.io/github/downloads/Flowseal/tg-ws-proxy/total?style=for-the-badge&logo=github)](https://github.com/Flowseal/tg-ws-proxy/releases)

> **Локальный MTProto-прокси** для Telegram Desktop, который **ускоряет работу Telegram** 🎯, перенаправляя трафик через WebSocket-соединения.
> 
> ✨ Данные передаются в том же зашифрованном виде | 🔒 Без сторонних серверов | ⚡ Максимально быстро

---

## 📋 Быстрая навигация

| Раздел | Описание |
|--------|---------|
| [💻 Windows](#-windows) | Скачать и установить на Windows |
| [🍎 macOS](#-macos) | Скачать и установить на macOS |
| [🐧 Linux](#-linux) | Скачать и установить на Linux |
| [⚙️ Конфигурация](#-конфигурация) | Настройки и опции |
| [💬 Поддержка](#-поддержка) | Помощь и пожертвования |

---

## 🔄 Как это работает

```
┌─────────────────────────────────────────────────────────────────┐
│                  Telegram Desktop                               │
│                        ↓                                        │
│      Local MTProto Proxy (127.0.0.1:1443)                       │
│                        ↓                                        │
│  WebSocket (TLS) ↔ Telegram Data Centers                        │
│     (Автоматический обход блокировок)                           │
└─────────────────────────────────────────────────────────────────┘
```

### Процесс подключения:

1. 🖥️ Приложение поднимает MTProto прокси на локальном адресе
2. 🔍 Автоматически перехватывает подключения к IP-адресам Telegram
3. 📊 Извлекает DC ID из MTProto obfuscation init-пакета
4. 🌐 Устанавливает защищённое WebSocket-соединение (TLS)
5. ♻️ При недоступности WS — автоматически переключается на CfProxy или TCP

---

## ✨ Ключевые возможности

| 🚀 | **Производительность** | WebSocket для максимально быстрого трафика |
|---|---|---|
| 🔒 | **Безопасность** | MTProto шифрование, локальный прокси, без утечек |
| 🛡️ | **Обход** | Автоматический обход блокировок через CF Proxy |
| 💻 | **Локально** | Не требует регистрации на сторонних сервисах |
| 📊 | **Логирование** | Подробная статистика подключений |
| 🔄 | **Резервные каналы** | Автоматическое переключение при сбоях |
| ⚙️ | **Настройка** | GUI-редактор конфигурации |
| 🖼️ | **Удобство** | Системный трей (Windows/macOS) |
| 📱 | **Кроссплатформа** | Windows, macOS, Linux |

---

## ⚠️ Важно: Проблемы с загрузкой?

> [!IMPORTANT]
> ### Фото/видео не загружаются?
> 
> **Попробуйте:**
> 1. В настройках прокси: **DC → IP**
> 2. **Оставьте только:** `4:149.154.167.220`
> 3. Если не помогло, **полностью очистите поле**
> 
> Подробнее: [CfProxy.md](docs/CfProxy.md)

> [!CAUTION]
> ### Антивирусы помечают как вирус?
> 
> Это **ложное срабатывание** из-за упаковщика PyInstaller.
> 
> **Решение:**
> 1. Скачайте версию для **Win7** (функционал идентичен)
> 2. Добавьте файл в **исключения антивируса**
> 3. Проверьте на [VirusTotal](https://www.virustotal.com/)

---

## 💻 Установка

### 🪟 Windows

#### Вариант 1: Готовый EXE (рекомендуется)

1. Перейдите на [страницу релизов](https://github.com/Flowseal/tg-ws-proxy/releases)
2. Скачайте **`TgWsProxy_windows.exe`**
3. Запустите файл
4. При первом запуске откроется окно с инструкцией

**Меню системного трея:**

```
├─ 📱 Открыть в Telegram     → Автоматическая настройка в Telegram
├─ 📋 Скопировать ссылку     → Скопировать ссылку подключения
├─ ↻  Перезапустить прокси   → Перезапуск без закрытия приложения
├─ ⚙️  Настройки...           → GUI-редактор конфигурации
├─ 📄 Открыть логи           → Просмотр файла логов
└─ ❌ Выход                   → Закрыть приложение
```

#### Вариант 2: Установка из исходников

```bash
pip install -e .
tg-ws-proxy-tray-win
```

#### Вариант 3: Сборка Windows без консольного окна

Если нужна собственная сборка `windows.exe` без видимой консоли, используйте PyInstaller и спецификацию `windows.spec`.

```bash
# Собираем из виртуального окружения, где установлены зависимости
.\.venv\Scripts\python.exe -m pip install pyinstaller
.\.venv\Scripts\python.exe -m PyInstaller windows.spec
```

В `windows.spec` должно быть указано:

```python
exe = EXE(
    ...
    console=False,
    ...
)
```

---

### 🍎 macOS

#### Вариант 1: DMG образ (рекомендуется)

1. Скачайте [**`TgWsProxy_macos_universal.dmg`**](https://github.com/Flowseal/tg-ws-proxy/releases)
   - ✅ Поддерживает Apple Silicon и Intel
2. Откройте образ
3. Перенесите **TG WS Proxy.app** в **Applications**
4. При первом запуске подтвердите открытие приложения

#### Вариант 2: Установка из исходников

```bash
pip install -e .
tg-ws-proxy-tray-macos
```

---

### 🐧 Linux

#### Debian/Ubuntu

Скачайте со [страницы релизов](https://github.com/Flowseal/tg-ws-proxy/releases):

```bash
# Скачать .deb пакет
wget https://github.com/Flowseal/tg-ws-proxy/releases/download/v.../TgWsProxy_linux_amd64.deb

# Установить
sudo dpkg -i TgWsProxy_linux_amd64.deb

# Запустить
tg-ws-proxy-tray-linux
```

#### Arch / Arch-based

```bash
# Вариант 1: С пакета (рекомендуется)
yay -S tg-ws-proxy-bin

# Вариант 2: Из исходников
yay -S tg-ws-proxy-git
```

#### Другие дистрибутивы

```bash
# Скачать бинарный файл
wget https://github.com/Flowseal/tg-ws-proxy/releases/download/v.../TgWsProxy_linux_amd64

# Сделать исполняемым
chmod +x TgWsProxy_linux_amd64

# Запустить
./TgWsProxy_linux_amd64
```

---

## 🔧 Конфигурация

### Параметры командной строки

```bash
tg-ws-proxy [OPTIONS]

OPTIONS:
  --host HOST               IP адрес для прокси (по умолчанию: 127.0.0.1)
  --port PORT               Порт прокси (по умолчанию: 1443)
  --dc-ip DC:IP             DC и IP адреса (можно указать несколько)
  --secret SECRET           Secret для подключения
  --cfproxy                 Включить CF Proxy (по умолчанию: включено)
  --log-level LEVEL         Уровень логирования (DEBUG, INFO, WARNING)
  -v, --verbose             Подробный вывод
  -h, --help                Справка
```

### Пример запуска

```bash
# Базовый запуск
tg-ws-proxy

# С кастомным портом и IP
tg-ws-proxy --port 8888 --host 0.0.0.0

# С несколькими DC
tg-ws-proxy --dc-ip 2:149.154.167.220 --dc-ip 4:149.154.167.220

# Подробное логирование
tg-ws-proxy -v --log-level DEBUG
```

---

## 📱 Подключение в Telegram

### Автоматически ✅

```
1. Меню трея → "Открыть в Telegram"
```

Если не сработало:
```
1. Меню трея → "Скопировать ссылку"
2. Отправить себе в Telegram
3. Нажать на ссылку → подключиться
```

### Вручную

```
Telegram → Настройки → Продвинутые → Тип подключения → Прокси

Добавить:
├─ Тип: MTProto
├─ Сервер: 127.0.0.1
├─ Порт: 1443
└─ Secret: [скопировать из настроек приложения]
```

---

## 💬 Поддержка

### 🎉 Поддержать разработку

Если проект вам помог, вы можете поддержать:

**Крипто:**
- 🪙 **USDT (TRC20)**: `TXPnKs2Ww1RD8JN6nChFUVmi5r2hqrWjuu`
- ₿ **BTC**: `bc1qr8vd6jelkyyry3m4mq6z5txdx4pl856fu6ss0w`
- Ξ **ETH**: `0x1417878fdc5047E670a77748B34819b9A49C72F1`
- 🔗 **Другие монеты**: [Donate с NowPayments](https://nowpayments.io/donation/flowseal)

### 🐛 报告об ошибках

Нашли баг? [Создайте Issue](https://github.com/Flowseal/tg-ws-proxy/issues/new)

### 💡 Идеи и предложения

[Обсудить на GitHub Discussions](https://github.com/Flowseal/tg-ws-proxy/discussions)

---

## 📄 Лицензия

Проект распространяется под лицензией **MIT**. Полный текст: [LICENSE](LICENSE)

---

## 🔗 Ссылки

| Ресурс | Ссылка |
|--------|--------|
| 📦 GitHub | [Flowseal/tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) |
| 🔖 Релизы | [Скачать](https://github.com/Flowseal/tg-ws-proxy/releases) |
| 🐛 Issues | [Сообщить об ошибке](https://github.com/Flowseal/tg-ws-proxy/issues) |
| 💬 Обсуждения | [Дискуссии](https://github.com/Flowseal/tg-ws-proxy/discussions) |
| 📚 Документация | [Подробнее](docs/) |

---

<div align="center">

**Сделано с ❤️ для Telegram**

![Stars](https://img.shields.io/github/stars/Flowseal/tg-ws-proxy?style=social)
![Forks](https://img.shields.io/github/forks/Flowseal/tg-ws-proxy?style=social)

</div>
