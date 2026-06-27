<div align="center">

# 🩺 طبقه‌بندی سرطان پوست با استفاده از YOLO11

سامانه تشخیص خودکار ضایعات پوستی با استفاده از یادگیری عمیق و مدل YOLO11 بر روی مجموعه‌داده ISIC 2019

</div>

---

🇬🇧 نسخه انگلیسی: [README.md](README.md)

---

# معرفی پروژه

در این پروژه، یک مدل یادگیری عمیق مبتنی بر **YOLO11 Classification** برای طبقه‌بندی چندکلاسه ضایعات پوستی توسعه داده شده است.

مدل با استفاده از مجموعه‌داده **ISIC 2019 Challenge** آموزش دیده و از **Transfer Learning** برای افزایش دقت و کاهش زمان آموزش استفاده شده است.

هدف این پروژه، طراحی یک سیستم کمک‌تشخیصی (CAD) جهت شناسایی خودکار انواع ضایعات پوستی و کمک به تشخیص زودهنگام سرطان پوست است.

---

# ویژگی‌های پروژه

- استفاده از مدل YOLO11 برای طبقه‌بندی تصاویر
- استفاده از Transfer Learning
- مبتنی بر PyTorch و Ultralytics
- آموزش بر روی مجموعه‌داده ISIC 2019
- طبقه‌بندی ۸ نوع ضایعه پوستی
- ماتریس درهم‌ریختگی (Confusion Matrix)
- ماتریس درهم‌ریختگی نرمال‌شده

---

# مجموعه‌داده

**ISIC 2019 Challenge Dataset**

تعداد کلاس‌ها: **۸**

| کلاس | توضیح |
|------|--------|
| AK | کراتوز اکتینیک |
| BCC | کارسینوم سلول بازال |
| BKL | کراتوز خوش‌خیم |
| DF | درماتوفیبروما |
| MEL | ملانوما |
| NV | خال ملانوسیتی |
| SCC | کارسینوم سلول سنگفرشی |
| VASC | ضایعات عروقی |

تعداد تصاویر آموزش: **۲۰٬۲۶۴**

تعداد تصاویر اعتبارسنجی: **۵٬۰۶۷**

---

# مدل

مدل مورد استفاده

```text
YOLO11s-cls
```

تنظیمات آموزش

| پارامتر | مقدار |
|---------|--------|
| تعداد Epoch | 50 |
| اندازه تصویر | 224×224 |
| Batch Size | 32 |
| Optimizer | AdamW |
| Learning Rate | 0.001 |
| Scheduler | Cosine LR |
| AMP | فعال |
| Early Stopping | 10 |
| Transfer Learning | بله |

---

# نتایج

| معیار | مقدار |
|-------|-------:|
| Top-1 Accuracy | **82.42%** |
| Top-5 Accuracy | **99.68%** |

---

---

# ماتریس درهم‌ریختگی

<p align="center">
<img src="results/confusion_matrix.png" width="48%">
<img src="results/confusion_matrix_normalized.png" width="48%">
</p>

---

# ساختار پروژه

```text
YOLO11-ISIC2019-Skin-Cancer-Classification
│
├── notebooks/
│   └── Skin_Cancer_Classification.ipynb
│
├── models/
│   └── best.pt
│
├── results/
│   ├── confusion_matrix.png
│   ├── confusion_matrix_normalized.png
│
├── requirements.txt
├── LICENSE
├── README.md
└── README_FA.md
```

---

# نحوه نصب

```bash
git clone https://github.com/your-username/YOLO11-ISIC2019-Skin-Cancer-Classification.git

cd YOLO11-ISIC2019-Skin-Cancer-Classification

pip install -r requirements.txt
```

---

# آموزش مدل

```python
from ultralytics import YOLO

model = YOLO("yolo11s-cls.pt")

model.train(
    data="dataset_melanoma",
    epochs=50,
    imgsz=224,
    batch=32,
    optimizer="AdamW"
)
```

---

# توضیحات

- برای آموزش مدل، ابتدا مجموعه‌داده را از وب‌سایت رسمی ISIC دانلود کنید.
- فایل `best.pt` برای انجام تست و ارزیابی مدل در مخزن قرار داده شده است.

---

# مجوز

این پروژه تحت مجوز **MIT License** منتشر شده است.

---

# توسعه‌دهنده

**سعید قربانی**

کارشناسی ارشد مهندسی الکترونیک (گرایش مدارهای مجتمع)

کارشناسی مهندسی بیوالکتریک

زمینه‌های پژوهشی:

- هوش مصنوعی پزشکی
- بینایی ماشین
- یادگیری عمیق
- پردازش تصاویر پزشکی
- اتوماتای کوانتومی نقطه‌ای سلولی (QCA)