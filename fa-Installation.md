<div dir="rtl">

# نصب

## پیش‌نیازها

- macOS 26 یا جدیدتر
- Apple Silicon (M1 یا جدیدتر). مک‌های اینتل پشتیبانی نمی‌شوند.

## Homebrew (پیشنهادی)

<div dir="ltr">

```sh
brew install --cask lordversa/tap/v2mac
```

</div>

Homebrew هشدار Gatekeeper را دور می‌زند. بعداً با `brew upgrade --cask v2mac` یا دکمهٔ **Update Now** داخل برنامه به‌روزرسانی کنید.

## دانلود دستی

1. فایل `V2Mac-<version>.dmg` را از [آخرین نسخه](https://github.com/LordVersA/v2mac/releases/latest) دانلود کنید. هر نسخه یک فایل `.sha256` هم برای بررسی دانلود دارد.
2. DMG را باز کنید و **V2Mac** را به **Applications** بکشید.
3. برنامه notarize نشده، پس macOS اولین اجرا را مسدود می‌کند. یک بار بازش کنید، سپس در **System Settings → Privacy & Security** روی **Open Anyway** بزنید، یا این را اجرا کنید:

<div dir="ltr">

```sh
xattr -dr com.apple.quarantine /Applications/V2Mac.app
```

</div>

## اولین اتصال

1. روی **Add Subscription** (⌘N) بزنید و آدرس اشتراک یا یک لینک `vless://`، `vmess://`، `trojan://`، `ss://` یا `hy2://` را بچسبانید.
2. روی یک سرور دوبار کلیک کنید (یا انتخابش کنید و Return بزنید).
3. برنامه‌ها را روی `socks5://127.0.0.1:10808` یا `http://127.0.0.1:10808` تنظیم کنید، یا **System Proxy** یا **TUN** را روشن کنید.

V2Mac در نوار منو می‌ماند. بستن پنجره پراکسی را خاموش نمی‌کند؛ برای توقف با ⌘Q خارج شوید.

در اولین اجرا V2Mac اجازهٔ نمایش اعلان می‌خواهد. [نوار منو و میان‌برها](fa-Menu-Bar-and-Shortcuts) را ببینید.

## به‌روزرسانی

- **برنامه:** V2Mac روزی یک بار GitHub را بررسی می‌کند (در Settings → General قابل خاموش کردن). اگر نسخهٔ تازه باشد، پنل نوار منو و تنظیمات **Update Now** نشان می‌دهند. تا دکمه را نزنید چیزی دانلود نمی‌شود.
- **هستهٔ Xray:** Settings → Core → **Check for Update**. فایل با SHA-256 بررسی و پیش از جایگزینی آزمایش می‌شود. **Revert to Bundled** به هستهٔ همراه برنامه برمی‌گردد.

## حذف برنامه

1. از V2Mac خارج شوید (⌘Q). این کار TUN، پراکسی سیستم و کیل‌سوییچ را خاموش می‌کند.
2. اگر helper را فعال کرده‌اید، در Settings → General → Privileged helper روی **Remove Helper** بزنید.
3. `/Applications/V2Mac.app` را پاک کنید (یا `brew uninstall --cask v2mac`).
4. برای پاک کردن داده‌ها: `~/Library/Application Support/v2mac`

</div>
