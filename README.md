# راهنمای قالب Rasa System Modern

نسخهٔ اعلام‌شدهٔ قالب در شاخهٔ `main`، طبق سربرگ [`style.css`](style.css)، **۳٫۵** است. بخش‌های توصیفی پایین از راهنمای تاریخی RASA System v4.14 باقی مانده‌اند؛ شمارهٔ ۴٫۱۴ یا توضیحات قدیمی، مدرک نسخهٔ فعلی یا سازگاری آزموده‌شده نیستند.

## 📋 فهرست مطالب
- [معرفی پروژه](#rasa-overview)
- [ویژگی‌های کلیدی](#rasa-features)
- [ساختار پروژه](#rasa-structure)
- [راه‌اندازی](#rasa-setup)
- [کامپوننت‌ها](#rasa-components)
- [استایل‌ها و متغیرها](#rasa-styles)
- [جاوااسکریپت](#rasa-javascript)
- [رسپانسیو](#rasa-responsive)
- [مرورگرهای پشتیبانی شده](#rasa-browsers)
- [راهنمای توسعه](#rasa-development)
- [لیسانس](#rasa-license)

<a name="rasa-overview"></a>

## 🎯 معرفی پروژه

**RASA System v4.14** یک قالب وردپرس مدرن و واکنش‌گرا برای نمایش نرم‌افزارهای حسابداری است. این پروژه با تمرکز بر طراحی سه‌بعدی، انیمیشن‌های روان و تجربه کاربری عالی توسعه یافته است.

### 🎨 طراحی
- طراحی مدرن با افکت‌های سه‌بعدی
- پشتیبانی از حالت تیره و روشن
- انیمیشن‌های روان و واکنش‌گرا
- ذرات متحرک واکنش‌گرا به موس

### ⚡ عملکرد
- بهینه‌سازی شده برای سرعت بالا
- حجم کد کم بدون وابستگی‌های سنگین
- سازگاری کامل با موبایل و تبلت

<a name="rasa-features"></a>

## ✨ ویژگی‌های کلیدی

### 🎭 افکت‌های بصری
- **ذرات حسابداری**: نمادهای مالی متحرک که به حرکت موس واکنش نشان می‌دهند
- **کارت‌های سه‌بعدی**: محصولات با افکت چرخش ۳۶۰ درجه
- **لوگوی چرخان**: لوگوی RASA با انیمیشن چرخش سه‌بعدی
- **سایه‌های متحرک**: افکت‌های سایه پویا در کل صفحه

### 🎨 تم دینامیک
- **سوئیچ تم**: قابلیت تغییر بین حالت تیره و روشن
- **ذخیره تم**: حفظ انتخاب کاربر در مرورگر
- **گرادیانت‌های پویا**: استفاده از گرادیانت‌های رنگی در کل طرح

### 📱 واکنش‌گرایی کامل
- طراحی Mobile-First
- سازگاری با تمام دستگاه‌ها
- منوهای واکنش‌گرا

<a name="rasa-structure"></a>

## 📁 ساختار پروژه

راهنمای مسیرهای سورس نسخهٔ موجود در این مخزن:

- [style.css](style.css): نسخه و مشخصات قالب.
- [functions.php](functions.php): راه‌اندازی قالب و ثبت ویجت‌ها.
- [elementor-widgets/](elementor-widgets/): پیاده‌سازی ویجت‌های المنتور.
- [theme-settings.php](theme-settings.php): تنظیمات قالب.
- [assets/css/](assets/css/) و [assets/js/](assets/js/): استایل‌ها و اسکریپت‌های قالب.
- [index.php](index.php)، [header.php](header.php) و [footer.php](footer.php): نقاط ورود نمایش قالب.

ثبت ویجت‌ها در `functions.php` فقط در صورت تعریف `ELEMENTOR_VERSION` انجام می‌شود. برای بررسی این ویجت‌ها، المنتور را در وردپرس آزمایشی فعال کنید. مقادیر درج‌شده در سربرگ `style.css` نتیجهٔ آزمون نسخه‌های جدید نیستند.

<a name="rasa-setup"></a>

## 🚀 راه‌اندازی

### پیش‌نیازها
- وردپرس 5.0 یا بالاتر
- PHP 7.4 یا بالاتر
- دسترسی به اینترنت برای فونت‌ها و آیکون‌ها

### نصب سریع

1. **دانلود قالب**:
   ```bash
   git clone https://github.com/hooshedigital/rasa-modern.git
   ```

2. **آپلود به وردپرس**:
   - فایل‌ها را در مسیر `wp-content/themes/rasa-modern/` قرار دهید
   - قالب را نخست در یک وردپرس آزمایشی فعال و بررسی کنید؛ این راهنما مجوز فعال‌سازی روی سایت زنده نیست

3. **تنظیمات اولیه**:
   - هیچ تنظیمات اضافی نیاز نیست
   - قالب آماده استفاده است

<a name="rasa-components"></a>

## 🧩 کامپوننت‌ها

### 1. هدر (`header.php`)
```php
<!-- ساختار هدر -->
<header class="rasa-header">
  <div class="header-container">
    <!-- لوگوی چرخان -->
    <!-- منوی ناوبری -->
    <!-- سوئیچ تم -->
  </div>
</header>
```

**ویژگی‌ها:**
- لوگوی سه‌بعدی چرخان
- منوی مینیمال با افکت هاور
- سوئیچ تغییر تم
- موقعیت ثابت (Fixed)

### 2. کارت‌های محصول (`index.php`)
```html
<!-- ساختار کارت محصول -->
<div class="product-card-3d">
  <div class="card-inner">
    <div class="card-front">
      <!-- محتوای جلوی کارت -->
    </div>
    <div class="card-back">
      <!-- محتوای پشت کارت -->
    </div>
  </div>
</div>
```

**ویژگی‌ها:**
- چرخش ۳۶۰ درجه با هاور
- بج اختصاصی برای هر محصول
- آیکون‌های شاخص
- فهرست ویژگی‌ها
- دکمه‌های عمل

### 3. فوتر سه‌بعدی (`footer.php`)
```html
<!-- ساختار فوتر -->
<footer class="creative-footer-3d">
  <!-- افکت‌های پس‌زمینه -->
  <div class="footer-3d-container">
    <!-- بخش‌های اطلاعاتی -->
    <!-- اطلاعات تماس -->
    <!-- کپی‌رایت -->
  </div>
</footer>
```

<a name="rasa-styles"></a>

## 🎨 استایل‌ها و متغیرها

### متغیرهای CSS
```css
:root {
  --dark-bg: #0a0a0a;           /* پس‌زمینه تیره */
  --dark-card: #151515;         /* کارت تیره */
  --dark-text: #ffffff;         /* متن تیره */
  --rasa-red: #ff3838;          /* رنگ اصلی قرمز */
  --rasa-glow: 0 0 20px rgba(255, 56, 56, 0.5); /* جلوه نوری */
  --light-bg: #f8f9fa;          /* پس‌زمینه روشن */
  --light-card: #ffffff;        /* کارت روشن */
  --light-text: #333;           /* متن روشن */
}
```

### کلاس‌های اصلی
| کلاس | توضیح |
|------|-------|
| `.rasa-header` | هدر اصلی |
| `.product-card-3d` | کارت محصول سه‌بعدی |
| `.creative-footer-3d` | فوتر سه‌بعدی |
| `.reason-3d` | بخش دلایل انتخاب |
| `.light-mode` | کلاس حالت روشن |

### انیمیشن‌ها
```css
@keyframes logoRotate {
  0% { transform: rotateY(0deg); }
  100% { transform: rotateY(360deg); }
}
```

<a name="rasa-javascript"></a>

## ⚡ جاوااسکریپت

### ماژول‌های اصلی

#### 1. ذرات حسابداری
```javascript
// ایجاد ذرات متحرک
function createAccountingParticles() {
  // 20 ذره با نمادهای مالی مختلف
  // واکنش‌گرا به حرکت موس
}
```

#### 2. کنترل کارت‌ها
```javascript
// چرخش کارت با هاور
.product-card-3d:hover .card-inner {
  transform: rotateY(180deg);
}
```

#### 3. مدیریت تم
```javascript
// سوئیچ بین تم تیره و روشن
document.getElementById('themeToggle').addEventListener('click', () => {
  document.body.classList.toggle('light-mode');
  localStorage.setItem('theme', document.body.classList.contains('light-mode') ? 'light' : 'dark');
});
```

#### 4. واکنش‌گرایی به موس
```javascript
// واکنش لوگو به حرکت موس
document.addEventListener('mousemove', (e) => {
  // محاسبات برای چرخش لوگو
});
```

<a name="rasa-responsive"></a>

## 📱 رسپانسیو

### Breakpoints
```css
/* دسکتاپ بزرگ: 1200px به بالا */
@media (max-width: 1200px) {
  /* تنظیمات */
}

/* تبلت: 992px */
@media (max-width: 992px) {
  .footer-3d-main {
    grid-template-columns: 1fr 1fr;
  }
}

/* موبایل: 768px */
@media (max-width: 768px) {
  .products-3d-grid {
    grid-template-columns: 1fr;
  }
}

/* موبایل کوچک: 480px */
@media (max-width: 480px) {
  .hero h1 {
    font-size: 1.8rem;
  }
}
```

### Grid System
- **کارت‌های محصول**: Grid با قابلیت `auto-fill`
- **فوتر**: Grid چهار ستونه در دسکتاپ
- **بخش دلایل**: Grid واکنش‌گرا

<a name="rasa-browsers"></a>

## 🌐 مرورگرهای پشتیبانی شده

| مرورگر | نسخه | وضعیت |
|--------|------|-------|
| Chrome | 60+ | ✅ کامل |
| Firefox | 55+ | ✅ کامل |
| Safari | 12+ | ✅ کامل |
| Edge | 79+ | ✅ کامل |
| iOS Safari | 12+ | ✅ کامل |
| Chrome Android | 60+ | ✅ کامل |

<a name="rasa-development"></a>

## 🛠 راهنمای توسعه

### افزودن محصول جدید

1. **افزودن کارت محصول** در `index.php`:
```html
<div class="product-card-3d">
  <div class="card-inner">
    <div class="card-front">
      <div class="product-badge">NEW</div>
      <div class="product-icon">📱</div>
      <h3 class="product-name">نام محصول</h3>
      <p class="product-desc">توضیح کوتاه</p>
      <div class="flip-btn">
        <i class="fas fa-sync-alt"></i> مشاهده جزئیات
      </div>
    </div>
    <div class="card-back">
      <!-- محتوای پشت کارت -->
    </div>
  </div>
</div>
```

2. **تنظیم ویژگی‌ها**:
```html
<ul class="product-features">
  <li>ویژگی ۱</li>
  <li>ویژگی ۲</li>
  <li>ویژگی ۳</li>
</ul>
```

### تغییر رنگ‌های اصلی

1. **ویرایش متغیرها** در `style.css`:
```css
:root {
  --rasa-red: #your-color; /* رنگ اصلی */
}
```

2. **به‌روزرسانی گرادیانت‌ها**:
```css
.logo-face {
  background: linear-gradient(45deg, var(--rasa-red), #your-secondary-color);
}
```

### افزودن آیکون جدید

1. **استفاده از Font Awesome**:
```html
<i class="fas fa-icon-name"></i>
```

2. **استفاده از Emoji**:
```html
<div class="product-icon">📊</div>
```

### بهینه‌سازی عملکرد

1. **کاهش حجم تصاویر**:
   - استفاده از فرمت WebP
   - بهینه‌سازی سایز

2. **کاهش درخواست‌ها**:
   - تمام CSS در یک فایل
   - JavaScript اینلاین

3. **لودینگ سریع**:
   - فونت‌های محلی
   - عدم استفاده از کتابخانه‌های سنگین

## 🔧 عیب‌یابی

### مشکلات رایج

| مشکل | راه‌حل |
|------|--------|
| کارت‌ها نمی‌چرخند | بررسی کلاس‌های CSS |
| ذرات نمایش داده نمی‌شوند | بررسی JavaScript console |
| تم ذخیره نمی‌شود | بررسی localStorage |
| مشکلات موبایل | بررسی media queries |

### لاگ‌گیری
```javascript
// فعال کردن لاگ برای دیباگ
console.log('RASA System loaded');
```

## 📈 SEO و دسترسی‌پذیری

### ویژگی‌های SEO
- ساختار معنایی HTML5
- متاتگ‌های مناسب
- تصاویر با alt text
- سرعت لود بالا

### دسترسی‌پذیری
- کنتراست رنگی مناسب
- قابلیت ناوبری با کیبورد
- متن‌های توصیفی
- ARIA attributes

<a name="rasa-license"></a>

## 📄 لایسنس

```
MIT License

Copyright (c) 2024 RASA System

اجازه استفاده رایگان، کپی، تغییر و توزیع پروژه
با ذکر نام و لینک به مخزن اصلی
```

## 🤝 مشارکت

1. Fork پروژه
2. ایجاد Branch جدید
3. Commit تغییرات
4. Push به Branch
5. ایجاد Pull Request

### قوانین مشارکت
- کد تمیز و خوانا
- مستندات به‌روز
- تست عملکرد
- رعایت استانداردها

## 📞 پشتیبانی

- **ایمیل**: info@rasasystemco.com
- **تلفن**: 09364275000
- **وبسایت**: rasasystemco.com

## ✍️ نویسندگان

- **پارسا فانی** - توسعه Frontend
- **خشایار بهمنش** - توسعه Backend

---

**ورژن**: 4.14  
**آخرین بروزرسانی**: 2025
**وضعیت**: فعال و در حال توسعه

---

⭐ اگر این پروژه را دوست داشتید، حتماً به آن ستاره بدهید!
