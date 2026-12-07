<div dir="rtl">

<div align="center">

# چاوش (Chavosh) — پلتفرم B2B دستیار هوشمند خرید

**ویترین معماری، تصمیمات مهندسی و بنچمارک‌ها (محصول تجاری خصوصی)**

[English](README.md) · [فارسی](README.fa.md)

[![Python 3.13+](https://img.shields.io/badge/Python-3.13+-0f766e?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Pure%20ASGI-0f766e?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Qdrant](https://img.shields.io/badge/Qdrant-Hybrid%20Search%20%2B%20RRF-115e59?style=flat-square)](https://qdrant.tech/)
[![Tests](https://img.shields.io/badge/Tests-257%20Passing-059669?style=flat-square)](#نتایج-واقعی-تست-پایداری-و-ارزیابی)
[![Coverage](https://img.shields.io/badge/Coverage-85%25-059669?style=flat-square)](#نتایج-واقعی-تست-پایداری-و-ارزیابی)
[![Load Test](https://img.shields.io/badge/Load%20Test-280%20Req%20%7C%200%25%20Errors-0284c7?style=flat-square)](#نتایج-واقعی-تست-پایداری-و-ارزیابی)
[![Evaluation](https://img.shields.io/badge/Eval%20Accuracy-96.2%25-7c3aed?style=flat-square)](#نتایج-واقعی-تست-پایداری-و-ارزیابی)

### [▶ مشاهده دموی ویدیویی محصول](https://drive.google.com/file/d/1APuAmQokNREq_II0zU1Azf5mV0I0N0Vb/view?usp=drivesdk)

</div>

---

> **یادداشت درباره سورس‌کد:** چاوش یک محصول تجاری B2B SaaS است و کد منبع و پرامپت‌های اختصاصی آن در مخزن خصوصی نگهداری می‌شوند. این مخزن برای نمایش **معماری سیستم**، **تصمیمات کلیدی مهندسی (ADR)**، **مدل امنیتی** و **گزارش‌های واقعی تست بار و ارزیابی** منتشر شده است.  
> برای مشاهده نمونه سورس‌کد عمومی نسخه تحقیقاتی اولیه، مخزن [**Nira**](https://github.com/alirezanick66/Nira) در دسترس است.

---

## معرفی محصول

**چاوش** یک دستیار هوشمند خرید چندفروشگاهی (Multi-Tenant) با تمرکز بر **تصمیم‌گیری پیش از خرید (Pre-Search Decision Making)** است. چاوش کوئری‌های محاوره‌ای فارسی کاربران را به فیلترهای دقیق و اعتبارسنجی‌شده تبدیل می‌کند، روی کاتالوگ فروشگاه جستجوی ترکیبی انجام می‌دهد و حداکثر **۲ پیشنهاد هدفمند** همراه با توضیح شفاف و مبتنی بر داده واقعی محصول ارائه می‌دهد.

### قابلیت‌های کلیدی
* **درک زبان طبیعی فارسی و استخراج ساختاریافته:** استخراج نیت و فیلترها با اعتبارسنجی سخت‌گیرانه `Pydantic`، قواعد قطعی پس‌پردازش و پشتیبانی از جریان‌های تعاملی `Refine` و مقایسه (`Compare`).
* **جستجوی ترکیبی + بردارسازی محلی:** بازیابی هیبریدی (`Dense + Sparse + RRF`) روی `Qdrant` با مدل محلی کوانتایزشده **E5 ONNX (INT8)** و قید غیرقابل‌شل‌سازی موجودی (`is_available=True`).
* **انتخاب قطعی محصول (صفر توهم):** حذف مرحله دوم فراخوانی LLM (تولید متن) و جایگزینی با موتور انتخاب قطعی، که منجر به **کاهش ~۲ ثانیه تأخیر** و **صرفه‌جویی ~۲٬۱۰۰ توکن در هر درخواست** شده است.
* **ویجت بدون‌کد و استریم زنده (`SSE`):** ویجت ایزوله‌شده با `Shadow DOM` قابل نصب در چند دقیقه با استریم لحظه‌ای مراحل جستجو و توکن کوتاه‌عمر وابسته به `Origin`.
* **زیرساخت تجاری B2B SaaS:** احراز هویت چندلایه (`API Key`، `JWT + ابطال در Redis`، توکن ویجت)، `Kill Switch` آنی فروشگاه‌ها روی Redis، سهمیه ماهانه کوئری، داشبورد آنالیتیکس و همگام‌سازی فوری قیمت/موجودی بدون بازمحاسبه بردار.

---

## معماری سطح بالای سیستم

</div>

```mermaid
flowchart TD
    U["کاربر / فروشگاه"] -->|"کوئری / استریم SSE"| GW

    subgraph GW ["لایه دروازه — میان‌افزارهای Pure-ASGI"]
        MW["RequestID → CORS → احراز هویت و لایسنس → ریت‌لیمیت اتمی"]
    end

    GW --> SE

    subgraph SVC ["سرویس‌های کاربردی"]
        SE["SearchService — پایپ‌لاین اصلی جستجو"]
        CS["CatalogSyncService — همگام‌سازی اتمی قیمت و موجودی"]
        AN["AnalyticsService و احراز هویت داشبورد B2B"]
        QL["QueryLogService — صف ناهمزمان لاگ"]
    end

    SE --> OR["LLMOrchestrator — استخراج + Fast-Path + کش"]
    SE --> QR["QdrantHybridRetriever — جستجوی ترکیبی + Smart Fallback"]
    SE --> SL["ProductSelector و ComparisonBuilder — قطعی"]
    SE -.->|"غیرمسدودکننده"| QL

    OR --> LT["LiteLLM + Instructor — فالبک چندپرووایدری"]
    OR --> RD[("Redis — ۶ نام‌فضای ایزوله")]
    QR --> E5["مدل محلی E5 — ONNX INT8"]
    QR --> QD[("پایگاه داده برداری Qdrant")]
    SE -->|"تصویر و لینک ≤۲ ردیف"| PG[("PostgreSQL + Async SQLAlchemy")]
    QL --> PG
    CS --> PG
    CS -->|"آپدیت Payload بدون بازایندکس"| QD
```

<div dir="rtl">

---

## نتایج واقعی تست، پایداری و ارزیابی

تمام اعداد زیر از اجرای خودکار روی زیرساخت زنده (`PostgreSQL 16`، `Redis 7`، `Qdrant gRPC`، `ONNX INT8`) استخراج شده‌اند:

### ۱. پوشش تست، امنیت و CI
| شاخص | نتیجه | توضیحات |
| --- | --- | --- |
| **تست‌های خودکار** | **۲۵۷ تست موفق** | ۲۴۵ تست واحد و امنیتی + ۱۲ تست یکپارچه زنده روی PG، Redis، Qdrant و ONNX |
| **پوشش کد (Coverage)** | **۸۵٪** | پوشش دروازه API، احراز هویت، سرویس‌ها، بازیابی و ارکستراسیون LLM |
| **تست‌های امنیتی خودکار** | **فعال** | مقابله با `JWT alg:none`، جعل `Origin`، تزریق هدر/XSS، ایزوله‌سازی چندفروشگاهی و ضد `Brute-Force` |
| **پایپ‌لاین CI** | **GitHub Actions** | `Ruff` (لینتر و قواعد امنیتی)، `BasedPyright` (تایپ‌چک)، `Pytest` و بررسی سینتکس JS |

### ۲. تست بار هم‌زمان (`۲۸۰` درخواست هم‌زمان روی زیرساخت زنده)
| سناریو | هم‌زمانی | کل درخواست | نرخ خطا | `RPS` | `p50` | `p95` |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Fast-Path (`POST /search`) | 20 | 100 | **0.0%** | 49.0 | 268 ms | 861 ms |
| جستجوی کامل هیبریدی (ONNX + Qdrant + PG) | 10 | 60 | **0.0%** | 19.9 | 414 ms | 747 ms |
| استریم SSE ویجت (`GET /search/stream`) | 20 | 60 | **0.0%** | 22.0 | 687 ms | 1,622 ms |
| داشبورد آنالیتیکس (`JWT`) | 15 | 60 | **0.0%** | 38.2 | 335 ms | 524 ms |

* **رکورد رهاشده در صف لاگ ناهمزمان:** `0`
* **رشد حافظه پس از ۲۸۰ درخواست (`RSS`):** فقط `+11.6 MB` (بدون نشت حافظه)

### ۳. ارزیابی روی دیتاست سناریوهای واقعی فارسی (`۵۲` سناریو)
| شاخص | نتیجه | توضیح |
| --- | :---: | --- |
| **نرخ قبولی کل** | **۹۶.۲٪ (50/52)** | عبور هم‌زمان از نیت، فیلتر و انطباق محصول |
| **دقت استخراج فیلترها** | **۹۸.۱٪ (51/52)** | برند، قیمت، مشخصات، مرتب‌سازی و تشخیص ابهام/تضاد |
| **انطباق محصولات پیشنهادی** | **۱۰۰٪ (52/52)** | موجودی فعال (`is_available=True`) و رعایت قیود سخت |
| **زمان بازیابی Qdrant (`p50` / `p95`)** | **30 ms / 169 ms** | جستجوی ترکیبی + فیلتر متادیتا |

---

## پشته فناوری (Tech Stack)

| لایه | فناوری‌ها |
| --- | --- |
| **بک‌اند و استریم** | Python 3.13, FastAPI, Uvicorn, Pure-ASGI, SSE, AsyncIO |
| **هوش مصنوعی و جستجو** | Qdrant (Hybrid Dense + Sparse + RRF), ONNX Runtime (INT8 E5), LiteLLM, Instructor, Pydantic |
| **دیتابیس و کش** | PostgreSQL 16, SQLAlchemy (Async), AsyncPG, Alembic, Redis 7 |
| **ویجت و فرانت‌اند** | Vanilla JS (`Shadow DOM` + `ReadableStream SSE`), HTML5/CSS3 |
| **کیفیت، امنیت و زیرساخت** | Pytest, Ruff, BasedPyright, PyJWT, Docker & Docker Compose, GitHub Actions, uv, Loguru |

---

## مستندات تکمیلی (فارسی و انگلیسی)
* **معماری سیستم:** [نسخه فارسی](docs/fa/ARCHITECTURE.md) · [English](docs/ARCHITECTURE.md)
* **تصمیمات کلیدی مهندسی (ADR):** [نسخه فارسی](docs/fa/ENGINEERING_DECISIONS.md) · [English](docs/ENGINEERING_DECISIONS.md)
* **گزارش بنچمارک‌ها، تست بار و ارزیابی:** [نسخه فارسی](docs/fa/BENCHMARKS.md) · [English](docs/BENCHMARKS.md)

---

## ارتباط با توسعه‌دهنده
توسعه‌یافته توسط **علی نیک** — توسعه‌دهنده Backend پایتون و مهندس AI  
* ایمیل: `alirezanick66@gmail.com`  
* گیت‌هاب: [@alirezanick66](https://github.com/alirezanick66)

</div>
