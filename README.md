# Analysis of Machine Learning Models — Customer Churn Prediction

## معرفی پروژه (Overview)

این پروژه یک تحلیل کامل و end-to-end روی داده‌ی مشتریان یک شرکت اشتراک‌محور (تلکام/اینترنت) است، با هدف
**پیش‌بینی ریزش مشتری (Customer Churn)** — یعنی شناسایی مشتریانی که احتمال لغو اشتراک‌شان بالاست.

این یک مسئله‌ی واقعی و پرکاربرد در صنعت است: نگه‌داشتن یک مشتری فعلی معمولاً چند برابر ارزان‌تر از جذب مشتری جدید است،
و مدل‌های پیش‌بینی ریزش به تیم‌های بازاریابی و پشتیبانی کمک می‌کنند تا منابع محدود خود را روی مشتریان پرریسک متمرکز کنند.

## ساختار پروژه

```
customer-churn-analysis/
├── Customer_Churn_Analysis.ipynb   # نوت‌بوک اصلی تحلیل (اجرا شده، همراه با خروجی و نمودارها)
├── customer_churn_data.xlsx        # دیتاست خام (Excel)
└── README.md
```

## مراحل انجام‌شده در نوت‌بوک

1. **Data Cleaning** — حذف رکوردهای تکراری، یکسان‌سازی مقادیر متنی، مدیریت داده‌های گمشده (missing values)، تشخیص و حذف outlier با روش IQR
2. **Exploratory Data Analysis (EDA)** — بررسی توزیع متغیرها، نرخ ریزش بر اساس نوع قرارداد و سرویس اینترنت
3. **Data Visualization** — نمودارهای توزیع، Boxplot، Histogram، Heatmap همبستگی با Matplotlib و Seaborn
4. **Feature Engineering** — انکود کردن متغیرهای دسته‌ای (One-Hot Encoding)، استانداردسازی داده‌های عددی
5. **Model Training** — آموزش ۴ مدل: Logistic Regression، Decision Tree، Random Forest، K-Nearest Neighbors
6. **Model Evaluation** — ارزیابی با Accuracy، Precision، Recall، F1-Score، Confusion Matrix، ROC Curve
7. **مقایسه مدل‌ها** — مقایسه‌ی بصری عملکرد مدل‌ها و انتخاب بهترین مدل بر اساس F1-Score
8. **جمع‌بندی کسب‌وکاری** — استخراج عوامل مؤثر بر ریزش و ارائه‌ی پیشنهاد عملیاتی برای تیم بازاریابی

## یافته‌های کلیدی

- مشتریان با قرارداد **Month-to-month** بیشترین نرخ ریزش را دارند؛ قرارداد دو‌ساله ریسک ریزش را به‌شدت کاهش می‌دهد.
- تعداد بالای تماس با پشتیبانی و روش پرداخت Electronic Check با ریزش بالاتر همراه است.
- Random Forest به‌طور کلی بهترین تعادل بین Precision و Recall را در بین مدل‌های آزمایش‌شده ارائه داد.

## تکنولوژی‌ها و ابزارها

`Python` · `Pandas` · `NumPy` · `Scikit-learn` · `Matplotlib` · `Seaborn` · `Jupyter Notebook`

## نحوه اجرا

```bash
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl jupyter
jupyter notebook Customer_Churn_Analysis.ipynb
```

> نکته: دیتاست موجود در این پروژه به‌صورت شبیه‌سازی‌شده (synthetic) تولید شده، اما ساختار، توزیع و روابط بین متغیرها
> با الگوهای واقعی صنعت تلکام (مثل دیتاست معروف Telco Customer Churn) هم‌راستا طراحی شده تا سناریوی کسب‌وکاری واقعی را شبیه‌سازی کند.
