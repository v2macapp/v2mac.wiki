# Маршрутизация

**Режим маршрутизации** определяет судьбу большей части трафика. **Свои правила** задают исключения: какие сайты, приложения, страны или адреса всегда идут **через прокси**, **напрямую** или **блокируются**.

## Режимы

Выбирается на панели подключения, в панели строки меню, в Settings → Routing или через Команды.

| Режим | Трафик, не совпавший ни с одним правилом |
|---|---|
| **Global** | идёт через сервер |
| **Bypass regions** | напрямую, если относится к включённому региону (Иран, Китай, Россия), иначе через сервер |
| **Rules Only** | напрямую; только трафик по правилу Proxy идёт на сервер |
| **Direct** | напрямую; используются только правила Block |

Settings → Routing → **Traffic that matches no rule** может переопределить режим: Follow mode (по умолчанию), Proxy, Direct или Block. Это также заменяет собственный запасной маршрут полного конфига.

### Региональные пакеты

Для Bypass regions нужен хотя бы один региональный пакет. Включите его в Settings → Routing; V2Mac скачает файлы geosite и geoip, проверит и будет обновлять их (по умолчанию еженедельно, или ежедневно / никогда, плюс **Update Now**). Иран — Chocolate4U/Iran-v2ray-rules; Китай и Россия — Loyalsoldier/v2ray-rules-dat.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/routing-settings.png" alt="Настройки маршрутизации с Bypass Iran" width="560"></p>

## Свои правила

Откройте **Rule Editor** (стеклянная кнопка внизу боковой панели) или кнопкой **Open Rule Editor…** в Settings → Routing. У каждого правила есть имя, переключатель, действие (Proxy, Direct, Block), приложения и хосты. Правило с обоими полями срабатывает, только если совпали оба; пустое поле совпадает со всем.

### Порядок проверки

1. Block QUIC, если включён; затем локальные имена (`localhost`, `*.local`, `*.test`, …) и локальная сеть идут напрямую.
2. Ваши правила сверху вниз. **Срабатывает первое совпадение.** Порядок меняется перетаскиванием.
3. Режим маршрутизации.

Поэтому правило Proxy сильнее обходимой страны, а правило Direct над широким правилом Proxy побеждает его.

### Простой и расширенный редактор

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-editor-simple.png" alt="Редактор правил, простой вид" width="720"></p>

- **Simple:** по строке на приложение или хост с меню Proxy / Direct / Block. **Apps** и **Hosts** управляют сохранёнными группами; **Discovered** собирает новые приложения и хосты из трафика, готовые к маршрутизации одним щелчком; выделите несколько строк для массового изменения; **Add…** добавляет установленные приложения или домены; на Mac с Apple Intelligence опишите сайты («Netflix и YouTube»), и **Suggest Domains** подставит их домены, определённые прямо на Mac. Проверьте список перед добавлением: он может быть неточным или неполным. Изменения сохраняются сами.
- **Advanced:** упорядоченный список правил с **Add Rule**, **Rule Builder**, **Import Rules** и переключателем **Block QUIC**. Нажмите **Apply**; работающее подключение перезапустится.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-editor-advanced.png" alt="Редактор правил, расширенный вид" width="720"></p>

**Профили правил:** держите несколько именованных наборов (дом, работа, поездки) и переключайтесь на панели инструментов.

### Приложения

Приложение указывается как `Telegram.app`, bundle id (`com.example.chat`), шаблон (`*code*`), имя процесса (`curl`) или полный путь.

- Правила для приложений действуют для приложений, использующих системный прокси или порт V2Mac.
- В **TUN** приложение неизвестно, поэтому действуют только правила по хостам и IP.
- При **выключенном System Proxy** приложения, которые вы сами направили на порт V2Mac, пропускают правила и идут через сервер (в Connections — оранжевым **App's proxy setting**). При включённом System Proxy весь трафик через порт следует правилам.

### Хосты

Разделяйте записи переводом строки, запятой, пробелом или `;`. Строки, начинающиеся с `#`, `//` или `!`, — комментарии.

| Запись | Совпадает с |
|---|---|
| `example.com`, `*.example.com`, `+.example.com`, `.ir` | доменом и всеми поддоменами |
| `full:www.example.com` | только этим именем |
| `keyword:shop`, `*shop*` | любым именем, содержащим слово |
| `regexp:^ads\d+\.` | регулярным выражением |
| `1.2.3.4`, `10.0.0.0/8`, `2001:db8::/32`, `10.0.0.1-10.0.0.9` | адресом или диапазоном |
| `geosite:google`, `geosite:category-ads-all` | списком сайтов из `geosite.dat` |
| `geoip:de`, `geoip:telegram` | адресами страны или сервиса |
| `ext:region-ir-geosite.dat:ir` | списком из регионального пакета |
| `DOMAIN-SUFFIX,example.com,DIRECT` | правилами Clash (решает действие правила) |
| `0.0.0.0 ads.example.com` | строками файла hosts |
| `\|\|ads.example.com^` | доменными строками Adblock |

Всё, что не является правилом, перечисляется под редактором и пропускается. Несуществующий список `geosite:` не даёт ядру запуститься; журнал называет его.

### Импорт из других приложений

V2Mac читает правила других приложений, так что переезд не требует переписывать их: Proxifier (`.ppx`), Clash / Mihomo (`.yaml`), sing-box (`.json`), экспорт правил v2rayN / v2rayNG / Xray (`.json`) и Shadowrocket / Surge (`.conf`). Формат определяется сам.

1. Откройте редактор правил и нажмите **Import…** (вид Simple) или **Import Rules…** (вид Advanced).
2. Выберите файл.
3. Проверьте список и нажмите **Import**. До этого ничего не меняется.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/proxifier-import.png" alt="Проверка импорта профиля Proxifier: пять правил, одно пропущенное и включение Block QUIC" width="720"></p>

#### Clash, Shadowrocket и Surge

Каждая строка `TYPE,value,POLICY` становится частью правила: `DIRECT` → **Direct**, `REJECT` → **Block**, любая другая политика (группа прокси) → **Proxy**. Идущие подряд строки с одной политикой становятся одним правилом с её именем. Читаются `DOMAIN`, `DOMAIN-SUFFIX`, `DOMAIN-KEYWORD`, `DOMAIN-REGEX`, `IP-CIDR`, `GEOIP`, `GEOSITE` и `PROCESS-NAME`; `MATCH` / `FINAL` остаётся режиму маршрутизации. `RULE-SET`, `AND`/`OR` и правила по портам пропускаются и называются при проверке.

#### sing-box и v2rayN

Каждое правило маршрута становится одним правилом; действие задаёт его outbound (`direct`, `block`/`reject`, всё остальное — **Proxy**). Из v2rayN сохраняются имя и состояние вкл/выкл. Правила, которые также ограничивают порт, сеть или inbound, пропускаются, чтобы не импортировать их шире, чем они были; наборы правил тоже.

#### Proxifier

| В Proxifier | В V2Mac |
|---|---|
| Правило на прокси на этом Mac (порт V2Mac) | правило **Proxy** |
| Правило Direct / Block | то же действие |
| Выключенное правило | импортируется выключенным |
| Правило на другой прокси или цепочку | пропускается и указывается оранжевым |
| Поле Applications | приложения правила (`"App.app"`, bundle id, `*шаблон*`, имена процессов) |
| Целевые хосты (`*.example.com`, диапазоны вроде `10.0.0.0-10.255.255.255`) | хосты правила |
| Опция Block UDP 443 | включённый **Block QUIC** |

Импортированные правила встают после ваших, так что существующие правила сохраняют приоритет. Дальше это обычные правила V2Mac, которые можно изменить, переставить или выключить.

**Отличия от Proxifier:** V2Mac определяет приложения только для трафика через системный прокси или свой порт, но не в режиме TUN (там используйте правила по хостам).

## Rule Builder (мастер)

Rule Builder составляет правила за три шага. Откройте его кнопкой **Rule Builder…** в виде Advanced.

**Шаг 1 — Action.** Выберите **Proxy**, **Direct** или **Block** либо начните с готового варианта: своя страна напрямую, блокировка рекламы и трекеров, ИИ-сервисы через прокси, Telegram через прокси, стриминг через прокси.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-builder-action.png" alt="Rule Builder, шаг 1: карточки Proxy, Direct и Block и готовые варианты" width="720"></p>

**Шаг 2 — Choose.** Три вкладки; счётчики на вкладках и «N rules so far» внизу растут по мере выбора.

- **Countries:** ищите среди 250 стран или щёлкайте по карте (выбранная страна получает флаг; **Show All** отдаляет карту). Для каждой страны выберите, что добавить: **IP ranges** (`geoip:ir`), **Country domain** (`domain:ir`, все сайты `.ir`) и **Known sites** (`geosite:category-ir`, сайты страны на других доменах). **Selected only** и **Clear** помогают с длинными списками.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-builder-countries.png" alt="Страны в Rule Builder: список и карта мира с выбранными Германией, Ираном и Японией" width="720"></p>

- **Services:** плитки в один щелчок для Google, YouTube, Telegram, Instagram, WhatsApp, X, Netflix, Spotify, OpenAI, Anthropic, Apple, Microsoft, рекламы и трекеров и других; справа — поиск по всем спискам `geosite.dat` и `geoip.dat` ядра. Предлагаются только реально существующие списки, поэтому правило из мастера никогда не остановит ядро.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-builder-services.png" alt="Сервисы в Rule Builder: плитки популярных сервисов и поиск по всем спискам geosite и geoip" width="720"></p>

- **Domains & IPs:** вставьте что угодно в форматах из таблицы хостов выше: домены, маски, диапазоны IP, правила Clash, строки hosts или Adblock. Каждая строка проверяется при вводе; строки, не являющиеся правилами, называются и пропускаются.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-builder-domains.png" alt="Домены и IP в Rule Builder: редактор с проверкой на лету и справкой по форматам" width="720"></p>

**Шаг 3 — Review.** Все записи, которые будут сохранены, с их типом (диапазоны IP, домен и поддомены, список сайтов). Записи, уже входящие в правило с тем же действием, показаны серым «Already in the list» и не добавляются повторно. **Add Rules** сохраняет их как **одно новое правило** с датой в имени: правила Block встают наверх списка, Proxy и Direct — вниз. Работающее подключение перезапустится, чтобы его применить. Позже его можно переименовать, изменить или переместить в виде Advanced.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-builder-review.png" alt="Проверка в Rule Builder: девять записей для нового правила Direct, три уже есть в списке" width="720"></p>

## Примеры

| Цель | Действие | Хосты |
|---|---|---|
| Блокировать рекламу везде | Block | `geosite:category-ads-all` |
| ИИ-сервисы через прокси при обходе Ирана | Proxy | `geosite:openai`, `geosite:anthropic` |
| Обновления Apple и Microsoft мимо прокси | Direct | `geosite:apple`, `geosite:microsoft` |
| Офисная сеть напрямую | Direct | `10.0.0.0/8`, `full:intranet.example.com` |
| Только Telegram через прокси | Proxy (в режиме Rules Only) | приложения: `Telegram.app` |

## Полные JSON-конфиги

Для полного конфига Xray сначала работают правила и режим V2Mac, затем собственная маршрутизация конфига как запасной вариант (фиолетовый **Config fallback** в Connections).
