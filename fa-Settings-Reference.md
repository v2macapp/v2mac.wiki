<div dir="rtl">

# مرجع تنظیمات

با ⌘, یا **Settings…** در پنل نوار منو باز کنید. تغییر پورت، دسترسی LAN، نام کاربری و رمز، حالت مسیریابی، سطح لاگ، fragment، noise یا DNS هنگام اتصال، اتصال را دوباره راه می‌اندازد.

هر زبانه با **Reset to Defaults…** تمام می‌شود و General دکمهٔ **Reset All Settings…** هم دارد. هر دو ابتدا می‌پرسند. سرورها، اشتراک‌ها، قوانین، بسته‌های منطقه، کلید TUN، حساب WARP، زبان، انتخاب Keychain و Touch ID و اجرا هنگام ورود حفظ می‌شوند؛ بازنشانی Proxy نام کاربری و رمز پراکسی را هم حذف و پراکسی سیستم را خاموش می‌کند، و بازنشانی Connection کلید Kill Switch را خاموش می‌کند.

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/settings-tour.gif" alt="گشتی در همهٔ زبانه‌های تنظیمات" width="560"></p>

## General

| تنظیم | پیش‌فرض |
|---|---|
| زبان: مثل سیستم، English، فارسی، 简体中文، Русский (نیاز به اجرای دوباره) | مثل سیستم |
| Launch at login | خاموش |
| Reconnect on launch | روشن |
| Restart core after sleep or network change | روشن |
| Count traffic usage | روشن |
| Check for app updates | روشن |
| Privileged helper: وضعیت، Enable Helper…، Open Login Items، Remove Helper | ثبت‌نشده |
| Store secrets in Apple Keychain | خاموش (فایل محلی رمزنگاری‌شده) |
| Ask for Touch ID before sharing servers | خاموش |
| Backup: Export Backup…، Restore Backup… | — |

## Proxy

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/proxy-settings.png" alt="تنظیمات پراکسی" width="560"></p>

| تنظیم | پیش‌فرض |
|---|---|
| پورت (SOCKS5 و HTTP) | 10808 |
| Set as system proxy | خاموش |
| Apps using the proxy port: Proxy / Direct / Follow rules (برای برنامه‌هایی که خودشان روی 127.0.0.1:10808 تنظیم شده‌اند، پیش از قانون‌های شما؛ وقتی پراکسی سیستم روشن است استفاده نمی‌شود) | Proxy |
| Via rules still apply to these apps (قانون‌های Via شما همچنان این برنامه‌ها را هدایت می‌کنند، پیش از گزینهٔ بالا) | خاموش |
| Allow connections from LAN (آدرس LAN شما را نشان می‌دهد؛ بدون رمز هشدار می‌دهد) | خاموش |
| نام کاربری / رمز (اختیاری، با روشن بودن LAN نمایش داده می‌شود؛ فقط از دستگاه‌های دیگر خواسته می‌شود، نه از برنامه‌های همین مک) | خالی |

## Routing

| تنظیم | پیش‌فرض |
|---|---|
| حالت: Global، Bypass regions، Direct، Rules Only | Global |
| Traffic that matches no rule: Follow mode، Proxy، Direct، Block | Follow mode |
| بسته‌های منطقه‌ای: فعال‌سازی، Update Now، بازهٔ به‌روزرسانی | هیچ |
| Open Rules… (قوانین شما، Block QUIC، Everything else، وارد کردن قوانین) | — |

[مسیریابی](fa-Routing) را ببینید.

## Subscriptions

| تنظیم | پیش‌فرض |
|---|---|
| Auto-update subscriptions | روشن |
| مسیر به‌روزرسانی خودکار: Without proxy / Via proxy | Without proxy |
| بازه وقتی ارائه‌دهنده چیزی نفرستد | ۱۲ ساعت |
| User-Agent | `v2mac/<version>` |
| Send device ID (HWID) | خاموش |
| DNS over HTTPS: سرور DoH برای اشتراک‌ها، به‌روزرسانی‌ها، بسته‌های منطقه و مجموعه‌قانون‌ها، تا شبکهٔ محلی نتواند این جست‌وجوها را ببیند یا تغییر دهد | DNS سیستم |

## Latency

| تنظیم | پیش‌فرض |
|---|---|
| آدرس تست | `https://www.wikipedia.org` |
| مهلت | ۸ ثانیه |
| هم‌زمانی | 32 |

## Connection

| تنظیم | پیش‌فرض |
|---|---|
| Switch servers without restarting | روشن |
| Automatically select a working server | خاموش |
| شرط‌های تعویض: تأخیر بالاتر از / دانلود کمتر از برای | خاموش؛ ۱۰۰۰ میلی‌ثانیه؛ ۱۰۰ KB/s برای ۲ دقیقه |
| If TUN fails: Keep local proxy running / Stop connection | Keep local proxy running |
| Outgoing network: Automatic یا یک شبکه | Automatic |
| Kill switch | خاموش |
| Block local network too | خاموش |
| Open Wi-Fi sign-in pages | روشن |
| Allow insecure servers | خاموش |
| Show where traffic comes out | روشن |
| Country badge on the menu bar icon | روشن |
| Speed in the menu bar | خاموش |
| TLS fragment: نوع تقسیم، اندازهٔ تکه، مکث | خاموش؛ 100-200 بایت، 10-20 میلی‌ثانیه |
| Noise packets: اندازه، مکث | خاموش؛ 10-20 بایت، 10-16 میلی‌ثانیه |
| Custom DNS: سرورها، IPv4/IPv6 | خاموش؛ DoH کلادفلر و گوگل |
| زیر Custom DNS: ‏Ignore private-address answers، ‏Always send queries through the server، ‏Direct servers، ‏Fallback servers، ‏Client subnet (ECS)، ‏Hosts | خاموش؛ خالی |
| Block STUN (WebRTC) | خاموش |
| Upstream proxy: ‏SOCKS5 یا HTTP، آدرس، پورت، نام کاربری، رمز | خاموش؛ SOCKS5، ‏1080 |

**Find Settings…** زیر TLS fragment هشت تنظیم فرگمنت، و حالت بدون فرگمنت، را روی سرور فعال امتحان می‌کند، هر کدام دو بار با یک هستهٔ آزمایشی. سریع‌ترینی که رد شد پیشنهاد می‌شود (اگر بدون فرگمنت تقریباً همان‌قدر سریع باشد، همان)؛ **Use These Settings** آن را اعمال می‌کند.

**Outgoing network** شبکه‌ای را انتخاب می‌کند که اتصال‌ها به سرور و ترافیک مستقیم از آن خارج می‌شوند، در حالت TUN هم: **Automatic** همان شبکهٔ macOS است، یا یکی از شبکه‌های متصل (وای‌فای، اترنت، آیفون، تونل یک VPN دیگر و …) را با نام، سخت‌افزار و آدرسش انتخاب کنید. تست‌های تأخیر هم از همین شبکه استفاده می‌کنند. اگر شبکهٔ انتخاب‌شده قطع شود، V2Mac به Automatic برمی‌گردد، دوباره وصل می‌شود و اعلان **قطع شدن شبکهٔ انتخاب‌شده** را می‌فرستد.

## Notifications

برای هر نوع یک کلید؛ [نوار منو و میان‌برها](fa-Menu-Bar-and-Shortcuts) را ببینید.

## WARP

ثبت دستگاه WARP، دیدن پلن و حجم WARP+، وارد کردن کلید WARP+، **Send traffic out through WARP**، **Add WARP to Servers**. [اتصال](fa-Connecting) را ببینید.

## Core

نسخهٔ Xray، **Check for Newer Core (Advanced)**، **Revert to Bundled**.

هسته‌ای که همراه V2Mac می‌آید، و هسته‌ای که وقتی یک نسخه به هستهٔ دیگری نیاز دارد دانلود می‌شود، با هشی بررسی می‌شود که بخشی از برنامهٔ امضاشده است. هستهٔ جدیدتری که با **Check for Newer Core (Advanced)** پیدا شود فقط با هش همان انتشار Xray بررسی می‌شود، برای همین V2Mac پیش از نصب آن می‌پرسد. **Revert to Bundled** آن را برمی‌گرداند.

## Advanced

| تنظیم | پیش‌فرض |
|---|---|
| سطح لاگ: error، warning، info، debug | warning |
| Log connections | خاموش |
| Log DNS queries | خاموش |

## About

نسخه، اشتراک‌گذاری V2Mac، لینک‌های پروژه، مجوزها.

---

## پشتیبان‌گیری

Settings → General → **Export Backup…** یک فایل `.v2m` با اشتراک‌ها، سرورها، علاقه‌مندی‌ها و تنظیمات می‌سازد. **Restore Backup…** (یا دوبار کلیک روی فایل) محتوا را نشان می‌دهد و اول می‌پرسد.

- بازگردانی فقط **اضافه** می‌کند: اشتراک‌های غایب با سرورهایشان برمی‌گردند، اشتراک‌های موجود علاقه‌مندی‌هایشان را پس می‌گیرند، کانفیگ‌های چسبانده‌شده اگر نباشند اضافه می‌شوند.
- **شامل نیست:** رمز پراکسی، دستگاه WARP، انتخاب Keychain، سرورهای فعال و اخیر، مجموع ترافیک و تأخیرها.

## اطلاعات محرمانه

رمز پراکسی و دستگاه WARP رمزنگاری‌شده (AES-GCM) در یک فایل محلی با کلید خودش ذخیره می‌شوند که فقط شما می‌توانید بخوانید. می‌توانید آن‌ها را به Keychain مک منتقل کنید (General → Store secrets in Apple Keychain)؛ ممکن است macOS رمز ورود بخواهد. V2Mac هرگز رمز مدیر شما را ذخیره نمی‌کند. با روشن بودن **Ask for Touch ID before sharing servers**، کپی پیوند اشتراک، نمایش کد QR و برون‌بری پشتیبان ابتدا Touch ID (یا رمز ورود) می‌خواهند؛ هر تأیید تا یک دقیقه کافی است.

## فایل‌ها روی دیسک

<div dir="ltr">

```
~/Library/Application Support/v2mac/
├─ default.store      servers and subscriptions
├─ secrets/           encrypted secrets and their key
├─ core/xray          only after an in-app core update
├─ assets/            geoip.dat, geosite.dat, region packs
└─ run/               config.json and flags, only while running
```

</div>

تنظیمات در `~/Library/Preferences/io.github.lordversa.v2mac.plist` هستند.

## حریم خصوصی

بدون آمارگیری، بدون ارسال داده. جدا از ترافیک خودتان، V2Mac فقط با آدرس‌های اشتراک شما، GitHub (به‌روزرسانی‌ها، بسته‌های منطقه‌ای)، سرویس‌های بررسی خروجی (از طریق سرور شما) و API وارپ کلادفلر (اگر WARP ثبت کنید) تماس می‌گیرد.

</div>
