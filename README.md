# Mohsen Jabbareh — Personal Landing Page

لندینگ‌پیج شخصی **محسن جباره اصل**، توسعه‌دهندهٔ ارشد نرم‌افزار، متخصص هوش مصنوعی و سئو.
A bilingual (Persian / English) personal landing page with a 3D animated background, smooth parallax, and automatic language detection.

🌐 **Live:** https://mahsen81.ir

---

## ✨ ویژگی‌ها / Features

- **دوزبانه (فارسی/انگلیسی)** با تشخیص خودکار زبان بر اساس آی‌پی بازدیدکننده و امکان تعویض دستی.
- **پس‌زمینهٔ سه‌بعدی زنده** با شیدر شفقی (GLSL)، گرهٔ wireframe چرخان و لایه‌های ذرات (Three.js).
- **پارالکس نرم** هنگام اسکرول.
- **حالت سبک خودکار** روی موبایل و برای کاربران `prefers-reduced-motion` (بدون بارگذاری Three.js).
- **بهینه‌شده برای سئو:** Open Graph، Twitter Card، JSON-LD (Person)، hreflang، canonical و به‌روزرسانی متا هنگام تعویض زبان.
- **بهینه‌شده برای سرعت:** فونت غیرمسدودکننده، تصاویر فشرده و جاسازی‌شده، `content-visibility` و رندر throttle‌شده.
- تک‌فایلی و بدون وابستگی به build — فقط یک `index.html`.

## 🛠 تکنولوژی / Tech

HTML5 · CSS3 · Vanilla JavaScript · Three.js (r128) · GLSL Shaders

## 🚀 اجرای محلی / Run locally

کافی است فایل `index.html` را در مرورگر باز کنید، یا یک سرور ساده اجرا کنید:

```bash
# Python
python3 -m http.server 8000
# سپس باز کنید: http://localhost:8000
```

> توجه: تشخیص زبان بر اساس آی‌پی و بارگذاری فونت‌ها فقط با دسترسی به اینترنت کار می‌کنند.

## 📦 استقرار روی GitHub Pages / Deploy

۱. این مخزن را به گیت‌هاب push کنید (دستورها پایین‌تر).
۲. در مخزن: **Settings → Pages → Source: `main` / `(root)`**.
۳. سایت روی `https://<username>.github.io/<repo>/` در دسترس خواهد بود (یا روی دامنهٔ اختصاصی).

## 📬 تماس / Contact

- ✉️ info@mahsen81.ir
- 🐙 GitHub: [@mjpt1](https://github.com/mjpt1)
- 📸 Instagram: [@mohsen_seo](https://instagram.com/mohsen_seo)

---

© Mohsen Jabbareh
