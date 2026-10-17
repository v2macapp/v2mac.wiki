<div dir="rtl">

# مسیریابی

**حالت مسیریابی** سرنوشت بیشتر ترافیک را تعیین می‌کند. **قوانین سفارشی** استثناها را: کدام سایت‌ها، برنامه‌ها، کشورها یا آدرس‌ها همیشه **از پراکسی**، **مستقیم** بروند یا **مسدود** شوند.

## حالت‌های مسیریابی

در نوار اتصال، پنل نوار منو، Settings → Routing یا با Shortcuts انتخاب کنید.

| حالت | ترافیکی که با هیچ قانونی تطبیق ندارد |
|---|---|
| **Global** | از سرور می‌رود |
| **Bypass regions** | اگر متعلق به منطقهٔ فعال (ایران، چین، روسیه) باشد مستقیم، وگرنه از سرور |
| **Rules Only** | مستقیم می‌رود؛ فقط ترافیک منطبق با قانون Proxy به سرور می‌رسد |
| **Direct** | مستقیم می‌رود؛ فقط قوانین Block اعمال می‌شوند |

گزینهٔ Settings → Routing → **Traffic that matches no rule** می‌تواند حالت را نادیده بگیرد: Follow mode (پیش‌فرض)، Proxy، Direct یا Block. این گزینه fallback خود کانفیگ کامل را هم جایگزین می‌کند.

### بسته‌های منطقه‌ای

Bypass regions دست‌کم یک بستهٔ منطقه‌ای می‌خواهد. آن را در Settings → Routing فعال کنید؛ V2Mac فایل‌های geosite و geoip را دانلود، بررسی و به‌روز نگه می‌دارد (پیش‌فرض هفتگی، یا روزانه / هرگز، و **Update Now**). ایران از Chocolate4U/Iran-v2ray-rules و چین و روسیه از Loyalsoldier/v2ray-rules-dat استفاده می‌کنند.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/routing-settings.png" alt="تنظیمات مسیریابی با Bypass Iran" width="560"></p>

## قوانین سفارشی

**Rule Editor** (دکمهٔ شیشه‌ای پایین نوار کناری) یا Settings → Routing → Custom rules را باز کنید. هر قانون نام، کلید روشن/خاموش، عمل (Proxy، Direct، Block)، برنامه‌ها و میزبان‌ها دارد. قانونی که هر دو را دارد باید هر دو را تطبیق دهد؛ فیلد خالی با همه چیز تطبیق دارد.

### ترتیب بررسی

1. Block QUIC اگر روشن باشد؛ سپس نام‌های محلی (`localhost`، `*.local`، `*.test`، …) و شبکهٔ محلی مستقیم می‌روند.
2. قوانین شما از بالا به پایین. **اولین تطبیق برنده است.** با کشیدن ترتیب را عوض کنید.
3. حالت مسیریابی.

پس قانون Proxy بر کشور bypass‌شده غلبه می‌کند، و قانون Direct بالای یک قانون Proxy کلی، برنده است.

### ویرایشگر ساده و پیشرفته

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-editor-simple.png" alt="ویرایشگر قوانین، نمای ساده" width="720"></p>

- **Simple:** برای هر برنامه یا میزبان یک ردیف با منوی Proxy / Direct / Block. **Apps** و **Hosts** گروه‌های ذخیره‌شده را مدیریت می‌کنند؛ **Discovered** برنامه‌ها و میزبان‌های تازه در ترافیک را جمع می‌کند تا با یک کلیک مسیریابی شوند؛ چند ردیف را برای تغییر گروهی انتخاب کنید؛ **Add…** برنامهٔ نصب‌شده یا دامنه اضافه می‌کند. تغییرات خودکار ذخیره می‌شوند.
- **Advanced:** فهرست مرتب قوانین با **Add Rule**، **Rule Builder**، **Import Proxifier Profile** و کلید **Block QUIC**. روی **Apply** بزنید؛ اتصال فعال دوباره راه می‌افتد.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-editor-advanced.png" alt="ویرایشگر قوانین، نمای پیشرفته" width="720"></p>

**پروفایل‌های قانون:** چند مجموعه قانون با نام (خانه، کار، سفر) نگه دارید و از نوار ابزار جابه‌جا شوید.

### برنامه‌ها

برنامه را به شکل `Telegram.app`، شناسهٔ بسته (`com.example.chat`)، الگو (`*code*`)، نام پردازه (`curl`) یا مسیر کامل بنویسید.

- قوانین برنامه برای برنامه‌هایی کار می‌کنند که از پراکسی سیستم استفاده می‌کنند یا به پورت V2Mac وصل می‌شوند.
- در **TUN** برنامه معلوم نیست، پس فقط قوانین میزبان و IP اعمال می‌شوند.
- با **System Proxy خاموش**، برنامه‌هایی که خودتان روی پورت V2Mac تنظیم کرده‌اید قوانین را نادیده می‌گیرند و از سرور می‌روند (در Connections با نارنجی **App's proxy setting**). با System Proxy روشن، همهٔ ترافیک آن پورت از قوانین پیروی می‌کند.

### میزبان‌ها

ورودی‌ها را با خط جدید، کاما، فاصله یا `;` جدا کنید. خطوطی که با `#`، `//` یا `!` شروع شوند توضیح‌اند.

| بنویسید | تطبیق |
|---|---|
| `example.com`، `*.example.com`، `+.example.com`، `.ir` | دامنه و همهٔ زیردامنه‌ها |
| `full:www.example.com` | فقط همان نام |
| `keyword:shop`، `*shop*` | هر نامی که کلمه را دارد |
| `regexp:^ads\d+\.` | عبارت باقاعده |
| `1.2.3.4`، `10.0.0.0/8`، `2001:db8::/32`، `10.0.0.1-10.0.0.9` | آدرس یا بازه |
| `geosite:google`، `geosite:category-ads-all` | فهرست سایت از `geosite.dat` |
| `geoip:de`، `geoip:telegram` | آدرس‌های یک کشور یا سرویس |
| `ext:region-ir-geosite.dat:ir` | فهرستی از بستهٔ منطقه‌ای |
| `DOMAIN-SUFFIX,example.com,DIRECT` | قوانین Clash (عمل قانون تعیین‌کننده است) |
| `0.0.0.0 ads.example.com` | خطوط فایل hosts |
| `\|\|ads.example.com^` | خطوط دامنهٔ Adblock |

هر چیزی که قانون نباشد زیر ویرایشگر فهرست و نادیده گرفته می‌شود. فهرست `geosite:` ناموجود هسته را متوقف می‌کند؛ لاگ نامش را می‌گوید.

### وارد کردن از Proxifier

**Import…** پروفایل `.ppx` را می‌خواند و پیش از افزودن همهٔ قوانین را نشان می‌دهد. قوانین مربوط به پورت V2Mac قانون Proxy می‌شوند، Direct و Block همان می‌مانند، و قوانین پراکسی‌ها یا زنجیره‌های دیگر کنار گذاشته و فهرست می‌شوند. **Block QUIC (UDP 443)** مرورگرها را به TCP برمی‌گرداند تا نام میزبان به قوانین برسد، مثل گزینهٔ Proxifier.

## Rule Builder

روی **Rule Builder…** بزنید تا بدون تایپ قانون بسازید:

1. **Action:** Proxy، Direct یا Block، یا یک پیکربندی آماده (کشور خودتان مستقیم، مسدود کردن تبلیغات، سرویس‌های هوش مصنوعی از پراکسی، …).
2. **Choose:** کشورها روی نقشهٔ جهان (بازه‌های IP، پسوند دامنه، سایت‌های شناخته‌شده)، سرویس‌ها (Google، YouTube، Telegram، Netflix، OpenAI، Anthropic، تبلیغات…) یا دامنه و IP تایپی.
3. **Review:** همهٔ ورودی‌ها، با علامت‌گذاری تکراری‌ها. **Add Rules** یک قانون تازه ذخیره می‌کند؛ قوانین Block بالای فهرست می‌روند.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-builder-countries.png" alt="مرحلهٔ کشورها در Rule Builder با نقشهٔ جهان" width="720"></p>

## نمونه‌ها

| هدف | عمل | میزبان‌ها |
|---|---|---|
| مسدود کردن تبلیغات همه‌جا | Block | `geosite:category-ads-all` |
| سرویس‌های هوش مصنوعی از پراکسی، با bypass ایران | Proxy | `geosite:openai`، `geosite:anthropic` |
| به‌روزرسانی‌های اپل و مایکروسافت بدون پراکسی | Direct | `geosite:apple`، `geosite:microsoft` |
| دسترسی مستقیم به شبکهٔ محل کار | Direct | `10.0.0.0/8`، `full:intranet.example.com` |
| فقط تلگرام از پراکسی | Proxy (در حالت Rules Only) | برنامه‌ها: `Telegram.app` |

## کانفیگ‌های کامل JSON

برای کانفیگ کامل ایکس‌ری، اول قوانین و حالت V2Mac اجرا می‌شوند، سپس مسیریابی خود کانفیگ به‌عنوان fallback (بنفش **Config fallback** در Connections).

</div>
