# Вики V2Mac

Нужна **macOS 14 или новее** на **Apple Silicon или Intel**. Для Apple Silicon выберите обычный DMG, для Intel — **Intel DMG** (`-intel.dmg`). Для безопасной песочницы нужны Apple Silicon и macOS 26 или новее. Liquid Glass и Пункт управления требуют macOS 26; в macOS 14/15 используются стандартные элементы. Подсказки доменов Apple Intelligence требуют macOS 26 и доступную локальную модель; индексирование серверов в Spotlight требует macOS 15.

V2Mac — бесплатный клиент [Xray-core](https://github.com/XTLS/Xray-core) с открытым кодом для строки меню macOS 14 и новее (Apple Silicon / Intel). Вставьте ссылку подписки, выберите сервер — и у вас локальный прокси SOCKS5 + HTTP; или включите режим TUN, чтобы через него шёл весь Mac.

**Языки:** [English](Home) · [فارسی](fa-Home) · [简体中文](zh-Home) · [繁體中文](zh-Hant-Home) · Русский

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/main.png" alt="Главное окно V2Mac" width="760"></p>

## Содержание

1. [Установка](ru-Installation): требования, Homebrew, DMG, первый запуск
2. [Серверы и подписки](ru-Servers-and-Subscriptions): добавление, обновление, редактирование, избранное, тесты задержки
3. [Подключение](ru-Connecting): адрес прокси, TUN, системный прокси, kill switch, проверка выхода, автовыбор сервера, WARP
4. [Маршрутизация](ru-Routing): режимы, свои правила, правила для приложений, серверы Via, импорт из Proxifier
5. [Соединения](ru-Connections): живой список запросов
6. [Строка меню и быстрые команды](ru-Menu-Bar-and-Shortcuts): панель, клавиатура, Команды, Siri, Пункт управления, уведомления
7. [Справочник настроек](ru-Settings-Reference): все настройки и значения по умолчанию, резервная копия, файлы, приватность
8. [Решение проблем и FAQ](ru-Troubleshooting-and-FAQ)

## Коротко

- Протоколы: VLESS (REALITY, XTLS Vision), VMess, Trojan, Shadowsocks, Hysteria2, WireGuard, SOCKS, HTTP и полные JSON-конфиги Xray.
- Маршрутизация: Global, Bypass regions (Иран, Китай, Россия), Rules Only, Direct, плюс упорядоченные правила Proxy / Direct / Block по сайтам и приложениям.
- Без Electron, без аналитики, без телеметрии.

Код, задачи и релизы: [github.com/v2macapp/v2mac](https://github.com/v2macapp/v2mac)
