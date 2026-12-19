# Справочник настроек

Откройте через ⌘, или **Settings…** в панели строки меню. Изменение порта, доступа из LAN, учётных данных, режима маршрутизации, уровня журнала, фрагментации, шума или DNS во время подключения перезапускает его.

Каждая вкладка заканчивается кнопкой **Reset to Defaults…**, а в General есть ещё **Reset All Settings…**. Обе сначала спрашивают. Серверы, подписки, правила, региональные пакеты, переключатель TUN, аккаунт WARP, язык, выбор Связки ключей и Touch ID и запуск при входе сохраняются; сброс Proxy также удаляет имя пользователя и пароль прокси и выключает системный прокси, а сброс Connection выключает kill switch.

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/settings-tour.gif" alt="Обзор всех вкладок настроек" width="560"></p>

## General

| Настройка | По умолчанию |
|---|---|
| Язык: как в системе, English, فارسی, 简体中文, Русский (нужен перезапуск) | Как в системе |
| Launch at login | Выкл |
| Reconnect on launch | Вкл |
| Restart core after sleep or network change | Вкл |
| Count traffic usage | Вкл |
| Check for app updates | Вкл |
| Privileged helper: статус, Enable Helper…, Open Login Items, Remove Helper | Не зарегистрирован |
| Store secrets in Apple Keychain | Выкл (зашифрованный локальный файл) |
| Ask for Touch ID before sharing servers | Выкл |
| Backup: Export Backup…, Restore Backup… | — |

## Proxy

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/proxy-settings.png" alt="Настройки прокси" width="560"></p>

| Настройка | По умолчанию |
|---|---|
| Порт (SOCKS5 и HTTP) | 10808 |
| Set as system proxy | Выкл |
| Apps using the proxy port: Proxy / Direct / Follow rules (для приложений, сами настроенных на 127.0.0.1:10808, до ваших правил; не используется при включённом системном прокси) | Proxy |
| Via rules still apply to these apps (ваши правила Via по-прежнему направляют эти приложения, раньше выбора выше) | Выкл |
| Allow connections from LAN (показывает адрес в LAN; предупреждает без пароля) | Выкл |
| Имя пользователя / пароль (необязательно, видны при включённом LAN; их спрашивают только у других устройств, приложениям на этом Mac они не нужны) | Пусто |

## Routing

| Настройка | По умолчанию |
|---|---|
| Режим: Global, Bypass regions, Direct, Rules Only | Global |
| Traffic that matches no rule: Follow mode, Proxy, Direct, Block | Follow mode |
| Региональные пакеты: включение, Update Now, интервал | Не включены |
| Open Rules… (ваши правила, Block QUIC, Everything else, импорт правил) | — |

См. [Маршрутизация](ru-Routing).

## Subscriptions

| Настройка | По умолчанию |
|---|---|
| Auto-update subscriptions | Вкл |
| Маршрут автообновления: Without proxy / Via proxy | Without proxy |
| Интервал, если провайдер не указал | 12 ч |
| User-Agent | `v2mac/<version>` |
| Send device ID (HWID) | Выкл |
| DNS over HTTPS: DoH-сервер для подписок, обновлений, региональных пакетов и наборов правил, чтобы локальная сеть не могла видеть или подменять эти запросы | Системный DNS |

## Latency

| Настройка | По умолчанию |
|---|---|
| Тестовый адрес | `https://www.wikipedia.org` |
| Таймаут | 8 с |
| Параллельно | 32 |

## Connection

| Настройка | По умолчанию |
|---|---|
| Switch servers without restarting | Вкл |
| Automatically select a working server | Выкл |
| Условия смены: задержка выше / загрузка ниже в течение | Выкл; 1000 мс; 100 КБ/с 2 мин |
| If TUN fails: Keep local proxy running / Stop connection | Keep local proxy running |
| Outgoing network: Automatic или сеть | Automatic |
| Kill switch | Выкл |
| Block local network too | Выкл |
| Open Wi-Fi sign-in pages | Вкл |
| Allow insecure servers | Выкл |
| Show where traffic comes out | Вкл |
| Country badge on the menu bar icon | Вкл |
| Speed in the menu bar | Выкл |
| TLS fragment: что делить, размер части, пауза | Выкл; 100-200 байт, 10-20 мс |
| Noise packets: размер, пауза | Выкл; 10-20 байт, 10-16 мс |
| Custom DNS: серверы, IPv4/IPv6 | Выкл; DoH Cloudflare и Google |
| В Custom DNS: Ignore private-address answers, Always send queries through the server, Direct servers, Fallback servers, Client subnet (ECS), Hosts | Выкл; пусто |
| Block STUN (WebRTC) | Выкл |
| Upstream proxy: SOCKS5 или HTTP, адрес, порт, имя, пароль | Выкл; SOCKS5, 1080 |

**Find Settings…** под TLS fragment проверяет восемь настроек фрагментации, а также без неё, на активном сервере, каждую дважды через тестовое ядро. Предлагается самая быстрая из прошедших (без фрагментации, если она почти так же быстра); **Use These Settings** применяет её.

**Outgoing network** выбирает сеть, через которую уходят соединения с сервером и прямой трафик, в том числе в режиме TUN: **Automatic** следует за macOS, или выберите одну из подключённых сетей (Wi-Fi, Ethernet, iPhone, туннель другого VPN и т. д.), показанных с названием, оборудованием и адресом. Проверки задержки используют ту же сеть. Если выбранная сеть отключится, V2Mac вернётся к Automatic, переподключится и отправит уведомление **Выбранная сеть отключена**.

## Notifications

По переключателю на вид; см. [Строка меню и быстрые команды](ru-Menu-Bar-and-Shortcuts).

## WARP

Регистрация устройства WARP, тариф и трафик WARP+, ввод ключа WARP+, **Send traffic out through WARP**, **Add WARP to Servers**. См. [Подключение](ru-Connecting).

## Core

Версия Xray, **Check for Newer Core (Advanced)**, **Revert to Bundled**.

Ядро, которое поставляется с V2Mac, и ядро, которое он скачивает, когда сборке нужно другое, проверяются по хешу, входящему в подписанное приложение. Более новое ядро, найденное через **Check for Newer Core (Advanced)**, сверяется только с хешем из того же релиза Xray, поэтому V2Mac спрашивает перед установкой. **Revert to Bundled** отменяет это.

## Advanced

| Настройка | По умолчанию |
|---|---|
| Уровень журнала: error, warning, info, debug | warning |
| Log connections | Выкл |
| Log DNS queries | Выкл |

## About

Версия, поделиться V2Mac, ссылки проекта, лицензии.

---

## Резервная копия

Settings → General → **Export Backup…** создаёт файл `.v2m` с подписками, серверами, избранным и настройками. **Restore Backup…** (или двойной щелчок по файлу) показывает содержимое и сначала спрашивает.

- Восстановление только **добавляет**: отсутствующие подписки возвращаются с серверами, существующие получают обратно избранное, вставленные конфиги добавляются, если их ещё нет.
- **Не входит:** пароль прокси, устройство WARP, выбор Связки ключей, активный и последние серверы, итоги трафика и задержки.

## Секреты

Пароль прокси и устройство WARP хранятся зашифрованными (AES-GCM) в локальном файле с отдельным ключом, доступном только вам. Их можно перенести в Связку ключей macOS (General → Store secrets in Apple Keychain); macOS может запросить пароль входа. V2Mac никогда не хранит пароль администратора. Если включено **Ask for Touch ID before sharing servers**, копирование ссылки, показ QR-кода и экспорт резервной копии сначала требуют Touch ID (или пароль входа); одна проверка действует минуту.

## Файлы на диске

```
~/Library/Application Support/v2mac/
├─ default.store      servers and subscriptions
├─ secrets/           encrypted secrets and their key
├─ core/xray          only after an in-app core update
├─ assets/            geoip.dat, geosite.dat, region packs
└─ run/               config.json and flags, only while running
```

Настройки лежат в `~/Library/Preferences/io.github.lordversa.v2mac.plist`.

## Приватность

Без аналитики и телеметрии. Помимо вашего трафика V2Mac обращается только к адресам ваших подписок, GitHub (обновления, региональные пакеты), сервисам проверки выхода (через ваш сервер) и API Cloudflare WARP, если вы регистрируете WARP.
