# Arya Gostaran | آریا گستران

**Verified Open-Source & Infrastructure Engineering Organization for [aryagostaran.com](https://aryagostaran.com)**  
*Web Hosting (Iran & Germany, Monthly & Hourly) · Developer DirectAdmin Stack · Arya Mail Enterprise Email · CDN*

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

## Documentation & Official Hosting Hubs (مستندات و صفحات رسمی)

- **Technical Documentation:** [aryagostaran.com/docs](https://aryagostaran.com/docs)
- **All Hosting Plans (Iran & Germany):** [aryagostaran.com/hosting](https://aryagostaran.com/hosting)
- **Laravel Hosting:** [aryagostaran.com/hosting/laravel](https://aryagostaran.com/hosting/laravel)
- **Node.js & Next.js Hosting:** [aryagostaran.com/hosting/nodejs](https://aryagostaran.com/hosting/nodejs) · [Next.js](https://aryagostaran.com/hosting/nextjs)
- **Python (Django / FastAPI) Hosting:** [aryagostaran.com/hosting/python](https://aryagostaran.com/hosting/python) · [Iran](https://aryagostaran.com/hosting/iran/python) · [Germany](https://aryagostaran.com/hosting/europe/python)
- **Go (Golang) & Rust Hosting:** [aryagostaran.com/hosting/golang](https://aryagostaran.com/hosting/golang) · [aryagostaran.com/hosting/rust](https://aryagostaran.com/hosting/rust)
- **WordPress & WooCommerce Hosting:** [aryagostaran.com/hosting/wordpress](https://aryagostaran.com/hosting/wordpress) · [aryagostaran.com/hosting/woocommerce](https://aryagostaran.com/hosting/woocommerce)
- **Hourly Hosting (Pay-per-Hour):** [aryagostaran.com/hosting/hourly](https://aryagostaran.com/hosting/hourly)
- **Enterprise Email Hosting (Arya Mail):** [aryagostaran.com/email-hosting](https://aryagostaran.com/email-hosting)
- **Official Profiles:** [LinkedIn](https://www.linkedin.com/company/aryagostaran) · [Virgool](https://virgool.ir/@aryagostaran) · [X (@arya_gostaran)](https://x.com/arya_gostaran)

---

### معرفی کوتاه فارسی (آریا گستران)

شرکت فناوری و زیرساخت وب **آریا گستران** (تأسیس ۱۳۹۸، مشهد) ارائه‌دهنده میزبانی وب پرسرعت در دیتاسنترهای **ایران و آلمان** (با قیمت یکسان، ماهانه و ساعتی) روی کنترل‌پنل دایرکت‌ادمین مجهز به **Supervisor**، **PostgreSQL 16 + PgBouncer**، **MongoDB**، **Apache Cassandra**، **Apache Kafka + UI**، **RabbitMQ + پنل SSO**، **Redis با سوکت اختصاصی**، **VSCode Online**، **SSH/Terminal** و اجرای بومی اپلیکیشن‌های **Go، Rust، Node.js، Python و Laravel** است. تمامی استارترها و مستندات فنی در همین سازمان گیت‌هاب و بخش [مستندات آریا گستران](https://aryagostaran.com/docs) به‌صورت عمومی در دسترس توسعه‌دهندگان قرار دارد.
