# Arya Gostaran | آریا گستران

**Verified Open-Source & Infrastructure Engineering Organization for [aryagostaran.com](https://aryagostaran.com)**  
*Web Hosting (Iran & Germany, Monthly & Hourly) · Developer DirectAdmin Stack · Arya Mail Enterprise Email · CDN*

[English Technical Reference](#verified-directadmin-developer-hosting-capabilities) · [نسخه کامل فارسی (معرفی، جدول امکانات و مستندات)](#نسخه-فارسی-آریا-گستران)

---

## Verified DirectAdmin Developer Hosting Capabilities

Arya Gostaran operates enhanced DirectAdmin web hosting in **Iran** and **Germany** (same pricing for both locations, available in **Monthly** and **Hourly** billing) on **NVMe RAID-10** storage and **LiteSpeed Enterprise**.

### Capability Matrix by Plan Family (2G – 100G)

| Capability | Linux | WordPress | WooCommerce | Node.js | Python | Laravel |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Go (Golang) Applications** (native build & reverse proxy) | — | — | — | Yes | Yes | Yes |
| **Rust Applications** (Actix / Axum / Rocket) | — | — | — | Yes | Yes | Yes |
| **Node.js / Next.js Applications** | 1 app | — | — | Unlimited | Unlimited | Unlimited |
| **Python Applications** (Django / FastAPI / Flask + `venv`) | 1 app | — | — | Unlimited | Unlimited | Unlimited |
| **Supervisor** (always-on Queue Workers, Horizon, Celery, bots) | — | — | — | Yes | Yes | Yes |
| **PostgreSQL 16 + PgBouncer (`:6432`) + phpPgAdmin SSO** | 1 DB | — | — | 2–50 DBs | 2–50 DBs | 2–50 DBs |
| **MongoDB + Web Explorer** | — | — | — | 2–50 DBs | 2–50 DBs | 2–50 DBs |
| **Apache Cassandra** (Keyspace & Role) | — | — | — | 1–10 | 1–10 | 1–10 |
| **Apache Kafka + Kafka UI** (Topics & ACLs) | — | — | — | 1–20 | 1–20 | 1–20 |
| **RabbitMQ + Management Panel SSO** (VHosts) | — | — | — | 1–20 | 1–20 | 1–20 |
| **Dedicated Redis Unix Socket** (`~/.redis/redis.sock`) | — | 1–5 | 3–10 | 3–10 | 3–10 | 5–20 |
| **VSCode Online** (browser IDE in File Manager) | Yes | Yes | Yes | Yes | Yes | Yes |
| **Web Terminal & SSH + Git** | Yes | — | — | Yes | Yes | Yes |
| **Graphical Document Root Manager** (`/public`) | — | — | — | Yes | Yes | Yes |
| **PHP 7.4 – 8.5 + LiteSpeed Cache + ionCube / SourceGuardian** | Yes | Yes | Yes | Yes | Yes | Yes |

> **Go & Rust Support:** Dedicated Go and Rust deployment workflows are natively enabled across all Developer plan families (**Node.js**, **Python**, and **Laravel**) without needing a separate VPS.

---

## Open-Source Starter Kits & CLI Tools (MIT License)

All production starter configurations and diagnostic tools are open-source and verifiable on GitHub:

- **[`laravel-directadmin-starter`](https://github.com/aryagostaran/laravel-directadmin-starter)** — Production Laravel setup with `/public` Document Root, Supervisor queue/Horizon config, PostgreSQL 16 + PgBouncer (`:6432`), RabbitMQ, and dedicated Redis Unix socket.
- **[`nextjs-standalone-directadmin`](https://github.com/aryagostaran/nextjs-standalone-directadmin)** — Next.js `output: "standalone"` deployment workflow with reverse proxy and Supervisor process management.
- **[`python-django-fastapi-directadmin`](https://github.com/aryagostaran/python-django-fastapi-directadmin)** — Django, FastAPI & Flask starter with `venv`, Gunicorn/Uvicorn under Supervisor, Celery + RabbitMQ, Apache Kafka, PostgreSQL 16 + PgBouncer, MongoDB, and Redis Unix socket.
- **[`go-rust-directadmin-starter`](https://github.com/aryagostaran/go-rust-directadmin-starter)** — Native Go (Fiber/Gin) and Rust (Axum/Actix) build, dedicated port binding, and automatic SSL reverse proxy.
- **[`email-dns-checker-cli`](https://github.com/aryagostaran/email-dns-checker-cli)** — Open-source Python CLI to verify `MX`, `SPF`, `DKIM`, and `DMARC` DNS records for inbox deliverability.

---

## Documentation & Official Hosting Hubs

- **Technical Documentation:** [aryagostaran.com/docs](https://aryagostaran.com/docs)
- **All Hosting Plans (Iran & Germany):** [aryagostaran.com/hosting](https://aryagostaran.com/hosting)
- **Laravel Hosting:** [aryagostaran.com/hosting/laravel](https://aryagostaran.com/hosting/laravel)
- **Node.js & Next.js Hosting:** [aryagostaran.com/hosting/nodejs](https://aryagostaran.com/hosting/nodejs) · [Next.js](https://aryagostaran.com/hosting/nextjs)
- **Python (Django / FastAPI) Hosting:** [aryagostaran.com/hosting/python](https://aryagostaran.com/hosting/python) · [Iran](https://aryagostaran.com/hosting/iran/python) · [Germany](https://aryagostaran.com/hosting/europe/python)
- **Go (Golang) & Rust Hosting:** [aryagostaran.com/hosting/golang](https://aryagostaran.com/hosting/golang) · [aryagostaran.com/hosting/rust](https://aryagostaran.com/hosting/rust)
- **WordPress & WooCommerce Hosting:** [aryagostaran.com/hosting/wordpress](https://aryagostaran.com/hosting/wordpress) · [aryagostaran.com/hosting/woocommerce](https://aryagostaran.com/hosting/woocommerce)
- **Hourly Web Hosting (Pay-As-You-Go):** [aryagostaran.com/hosting/hourly](https://aryagostaran.com/hosting/hourly)
- **Enterprise Email Hosting (Arya Mail):** [aryagostaran.com/email-hosting](https://aryagostaran.com/email-hosting)
- **Official Profiles:** [LinkedIn](https://www.linkedin.com/company/aryagostaran) · [DEV.to](https://dev.to/aryagostaran) · [Virgool](https://virgool.ir/@aryagostaran) · [X (@arya_gostaran)](https://x.com/arya_gostaran)

---

<div dir="rtl">

## نسخه فارسی — آریا گستران

**سازمان رسمی و تاییدشده پروژه‌های متن‌باز و مستندات فنی [آریا گستران (aryagostaran.com)](https://aryagostaran.com)**  
*میزبانی وب تخصصی ایران و آلمان (ماهانه و ساعتی) · زیرساخت دایرکت‌ادمین توسعه‌دهندگان · هاست ایمیل سازمانی آریا میل · شبکه توزیع محتوا (CDN)*

شرکت فناوری و زیرساخت وب **آریا گستران** (تاسیس ۱۳۹۸، مشهد) ارائه‌دهنده سرویس‌های میزبانی وب پرسرعت در دیتاسنترهای **ایران و آلمان** با **قیمت کاملاً یکسان** (به‌صورت **ماهانه** و **ساعتی**) روی هارد **NVMe RAID-10** و وب‌سرور **لایت‌اسپید اینترپرایز (LiteSpeed Enterprise)** است. کنترل‌پنل دایرکت‌ادمین در آریا گستران به‌صورت اختصاصی برای تیم‌های فنی و برنامه‌نویسان توسعه یافته تا بدون نیاز به خرید و نگهداری سرور مجازی، امکان استقرار کامل پروژه‌های مدرن پروداکشن فراهم باشد.

### ماتریس کامل امکانات فنی بر اساس خانواده پلن‌ها (۲ تا ۱۰۰ گیگابایت)

| قابلیت و سرویس فنی | لینوکس | وردپرس | ووکامرس | نود جی‌اس | پایتون | لاراول |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **اجرای اپلیکیشن‌های گولنگ (Go)** (بیلد بومی و Reverse Proxy) | — | — | — | دارد | دارد | دارد |
| **اجرای اپلیکیشن‌های راست (Rust)** (Axum / Actix / Rocket) | — | — | — | دارد | دارد | دارد |
| **اپلیکیشن‌های نود جی‌اس و نکست‌جی‌اس (Node.js / Next.js)** | ۱ اپ | — | — | نامحدود | نامحدود | نامحدود |
| **اپلیکیشن‌های پایتون (Django / FastAPI / Flask + `venv`)** | ۱ اپ | — | — | نامحدود | نامحدود | نامحدود |
| **سوپروایزر (Supervisor)** برای اجرای دائمی Queue، Horizon، Celery و ربات‌ها | — | — | — | دارد | دارد | دارد |
| **PostgreSQL 16 + PgBouncer (پورت `6432`) و phpPgAdmin با SSO** | ۱ دیتابیس | — | — | ۲ تا ۵۰ | ۲ تا ۵۰ | ۲ تا ۵۰ |
| **مونگو دی‌بی (MongoDB) همراه با Web Explorer** | — | — | — | ۲ تا ۵۰ | ۲ تا ۵۰ | ۲ تا ۵۰ |
| **آپاچی کسندرا (Apache Cassandra)** با مدیریت Keyspace و Role | — | — | — | ۱ تا ۱۰ | ۱ تا ۱۰ | ۱ تا ۱۰ |
| **آپاچی کافکا (Apache Kafka) همراه با Kafka UI** (مدیریت Topic و ACL) | — | — | — | ۱ تا ۲۰ | ۱ تا ۲۰ | ۱ تا ۲۰ |
| **ربیت‌ام‌کیو (RabbitMQ) با پنل مدیریت SSO** (مدیریت VHost) | — | — | — | ۱ تا ۲۰ | ۱ تا ۲۰ | ۱ تا ۲۰ |
| **ردیس اختصاصی روی یونیکس سوکت** (`~/.redis/redis.sock`) | — | ۱ تا ۵ | ۳ تا ۱۰ | ۳ تا ۱۰ | ۳ تا ۱۰ | ۵ تا ۲۰ |
| **ویرایشگر آنلاین VSCode** درون فایل‌منیجر پنل | دارد | دارد | دارد | دارد | دارد | دارد |
| **ترمینال وب، دسترسی SSH و Git** | دارد | — | — | دارد | دارد | دارد |
| **تغییر گرافیکی Document Root** (مانند پوشه `/public`) | — | — | — | دارد | دارد | دارد |
| **انتخاب نسخه PHP 7.4 تا 8.5 + LiteSpeed Cache + ionCube** | دارد | دارد | دارد | دارد | دارد | دارد |

> **پشتیبانی بومی از Go و Rust:** ابزارهای استقرار اختصاصی زبان‌های گولنگ و راست به‌صورت استاندارد در هر سه خانواده پلن توسعه‌دهندگان (**نود جی‌اس**، **پایتون** و **لاراول**) فعال هستند و نیازی به راه‌اندازی سرور مجازی جداگانه ندارند.

### ریپازیتوری‌های متن‌باز و استارترهای پروداکشن (لایسنس MIT)

تمام الگوهای استقرار پروداکشن و ابزارهای تست زیر به‌صورت عمومی و متن‌باز برای جامعه برنامه‌نویسان ایران منتشر شده‌اند:

| ریپازیتوری | کاربرد و امکانات کلیدی |
|---|---|
| [`python-django-fastapi-directadmin`](https://github.com/aryagostaran/python-django-fastapi-directadmin) | استارتر کامل Django، FastAPI و Flask با محیط مجازی `venv`، اجرای Uvicorn/Gunicorn تحت Supervisor، صف Celery با RabbitMQ، اتصال به Kafka، PostgreSQL 16 + PgBouncer، MongoDB و ردیس یونیکس سوکت |
| [`laravel-directadmin-starter`](https://github.com/aryagostaran/laravel-directadmin-starter) | استارتر پروداکشن لاراول با تنظیم `/public` به‌عنوان Document Root، کانفیگ Supervisor برای Queue و Horizon، اتصال به PostgreSQL 16 + PgBouncer، RabbitMQ و ردیس اختصاصی |
| [`nextjs-standalone-directadmin`](https://github.com/aryagostaran/nextjs-standalone-directadmin) | راهنما و پیکربندی استقرار Next.js در حالت `output: "standalone"` همراه با Reverse Proxy و مدیریت پایدار فرآیند با Supervisor |
| [`go-rust-directadmin-starter`](https://github.com/aryagostaran/go-rust-directadmin-starter) | الگوی بیلد و اجرای بومی پروژه‌های Go (Gin/Fiber) و Rust (Axum/Actix) با اتصال روی پورت اختصاصی و SSL خودکار |
| [`email-dns-checker-cli`](https://github.com/aryagostaran/email-dns-checker-cli) | ابزار خط فرمان پایتون برای بررسی دقیق رکوردهای `MX`، `SPF`، `DKIM` و `DMARC` و تضمین تحویل ایمیل به اینباکس |

### مستندات فنی و صفحات رسمی سرویس‌های میزبانی

- **مرکز مستندات فنی و راهنمای راه‌اندازی:** [مستندات آریا گستران](https://aryagostaran.com/docs)
- **مشاهده و مقایسه تمام پلن‌های هاست ایران و آلمان:** [خرید هاست](https://aryagostaran.com/hosting)
- **هاست تخصصی پایتون (جنگو و فست‌ای‌پی‌آی):** [هاست پایتون](https://aryagostaran.com/hosting/python) · [هاست پایتون ایران](https://aryagostaran.com/hosting/iran/python) · [هاست پایتون آلمان](https://aryagostaran.com/hosting/europe/python)
- **هاست تخصصی لاراول:** [خرید هاست لاراول](https://aryagostaran.com/hosting/laravel)
- **هاست تخصصی نود جی‌اس و نکست‌جی‌اس:** [هاست نود جی‌اس](https://aryagostaran.com/hosting/nodejs) · [هاست نکست‌جی‌اس](https://aryagostaran.com/hosting/nextjs)
- **هاست تخصصی گولنگ و راست:** [هاست گولنگ (Go)](https://aryagostaran.com/hosting/golang) · [هاست راست (Rust)](https://aryagostaran.com/hosting/rust)
- **هاست وردپرس و ووکامرس پرسرعت:** [هاست وردپرس](https://aryagostaran.com/hosting/wordpress) · [هاست ووکامرس](https://aryagostaran.com/hosting/woocommerce)
- **هاست ساعتی (پرداخت به‌ازای مصرف):** [هاست ساعتی ایران و آلمان](https://aryagostaran.com/hosting/hourly)
- **هاست ایمیل سازمانی (آریا میل):** [خرید هاست ایمیل](https://aryagostaran.com/email-hosting)
- **صفحات رسمی آریا گستران:** [لینکدین](https://www.linkedin.com/company/aryagostaran) · [DEV.to](https://dev.to/aryagostaran) · [ویرگول](https://virgool.ir/@aryagostaran) · [توییتر (X)](https://x.com/arya_gostaran)

</div>
