# 📘 دليل التخصيص السريع

## 🔗 تحديث روابط وسائل التواصل الاجتماعي

### 1. افتح ملف `index.html`

### 2. ابحث عن السطر 70 تقريباً (قسم Hero):
```html
<div class="social-links">
    <a href="#" class="social-link" aria-label="GitHub">
```

استبدل `#` بروابطك:
```html
<a href="https://github.com/yourusername" class="social-link" aria-label="GitHub">
<a href="https://linkedin.com/in/yourusername" class="social-link" aria-label="LinkedIn">
<a href="https://twitter.com/yourusername" class="social-link" aria-label="Twitter">
<a href="mailto:garashaymenadele@gmail.com" class="social-link" aria-label="Email">
```

### 3. ابحث عن السطر 345 تقريباً (قسم Contact):
```html
<div class="contact-social">
    <a href="#" class="contact-social-link">
```

قم بنفس التحديث هنا أيضاً.

---

## 📁 إضافة مشاريع جديدة

### 1. أضف صورة المشروع
- ضع صورة المشروع في مجلد `assets/`
- اسمها مثلاً: `project4.jpg`

### 2. أضف بطاقة المشروع في HTML
ابحث عن قسم Portfolio (حوالي السطر 260) وأضف:

```html
<div class="portfolio-card">
    <div class="portfolio-image">
        <img src="assets/project4.jpg" alt="اسم المشروع">
        <div class="portfolio-overlay">
            <a href="رابط_المشروع_المباشر" class="portfolio-link">
                <i class="fas fa-external-link-alt"></i>
            </a>
            <a href="رابط_GitHub" class="portfolio-link">
                <i class="fab fa-github"></i>
            </a>
        </div>
    </div>
    <div class="portfolio-content">
        <h3 class="portfolio-title">اسم المشروع</h3>
        <p class="portfolio-description">
            وصف مختصر للمشروع وما يقوم به
        </p>
        <div class="portfolio-tags">
            <span class="tag">تقنية1</span>
            <span class="tag">تقنية2</span>
            <span class="tag">تقنية3</span>
        </div>
    </div>
</div>
```

---

## 🎨 تغيير الألوان

### افتح ملف `styles.css`

### ابحث عن قسم `:root` في البداية:

```css
:root {
    /* Colors */
    --primary-color: #6366f1;      /* اللون الأساسي */
    --secondary-color: #ec4899;    /* اللون الثانوي */
    --accent-color: #14b8a6;       /* لون التمييز */
}
```

### غير الألوان حسب رغبتك:
- استخدم [Coolors.co](https://coolors.co) لاختيار ألوان متناسقة
- أو استخدم [Adobe Color](https://color.adobe.com)

---

## ✏️ تحديث المعلومات الشخصية

### في ملف `index.html`:

#### 1. العنوان والوصف (Hero Section - السطر 50):
```html
<span class="name">أيمن عادل ناصر</span>
<p class="hero-description">
    أقوم بتحويل الأفكار إلى تطبيقات واقعية...
</p>
```

#### 2. الخدمات (Services Section - السطر 120):
عدّل عناوين وأوصاف الخدمات حسب تخصصك

#### 3. المهارات (Skills Section - السطر 180):
أضف أو احذف مهارات، وغيّر نسب التقدم:
```html
<div class="skill-progress" style="width: 90%"></div>
```
غيّر `90%` للنسبة المناسبة

---

## 📧 تفعيل نموذج التواصل

### الطريقة 1: استخدام EmailJS (مجاني)

1. سجّل في [EmailJS.com](https://www.emailjs.com/)
2. احصل على Service ID و Template ID
3. في ملف `script.js` (السطر 100)، أزل التعليق عن الكود:

```javascript
emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", {
    from_name: name,
    from_email: email,
    subject: subject,
    message: message,
}).then(() => {
    alert('تم إرسال الرسالة بنجاح!');
});
```

4. أضف مكتبة EmailJS في `index.html` قبل `</body>`:
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
<script>
    emailjs.init("YOUR_PUBLIC_KEY");
</script>
```

### الطريقة 2: استخدام FormSpree (مجاني)

1. سجّل في [FormSpree.io](https://formspree.io/)
2. احصل على رابط النموذج
3. في `index.html`، عدّل form tag:
```html
<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

---

## 🚀 نشر الموقع على الإنترنت

### GitHub Pages (مجاني):
1. أنشئ حساب على [GitHub](https://github.com)
2. أنشئ repository جديد
3. ارفع ملفات الموقع
4. في Settings > Pages، فعّل GitHub Pages
5. موقعك سيكون: `https://yourusername.github.io/repository-name`

### Netlify (مجاني):
1. سجّل في [Netlify.com](https://www.netlify.com/)
2. اسحب مجلد `profail` وأفلته في Netlify
3. موقعك سيكون جاهزاً في ثوانٍ!

### Vercel (مجاني):
1. سجّل في [Vercel.com](https://vercel.com/)
2. استورد المشروع من GitHub
3. انشر الموقع

---

## 🎯 نصائح إضافية

### 1. تحسين الصور:
- استخدم [TinyPNG](https://tinypng.com) لضغط الصور
- حجم الصور المثالي: 1200x800 بكسل للمشاريع

### 2. اختبار الموقع:
- افتح الموقع على الموبايل للتأكد من التجاوب
- اختبر على متصفحات مختلفة (Chrome, Firefox, Safari)

### 3. تحسين SEO:
- غيّر `<title>` و `<meta description>` في `index.html`
- أضف صورة مصغرة (og:image) للمشاركة على وسائل التواصل

### 4. إضافة Google Analytics (اختياري):
```html
<!-- قبل </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

---

## ❓ الأسئلة الشائعة

**س: كيف أغير الخط؟**
ج: في `index.html`، غيّر رابط Google Fonts، ثم في `styles.css` غيّر `--font-primary`

**س: كيف أضيف قسم جديد؟**
ج: انسخ أي `<section>` موجودة وعدّل محتواها

**س: الموقع لا يعمل على الموبايل؟**
ج: تأكد من وجود `<meta name="viewport">` في `<head>`

**س: كيف أضيف أيقونات جديدة؟**
ج: ابحث في [Font Awesome](https://fontawesome.com/icons) واستخدم الكود

---

**بالتوفيق! 🚀**

إذا احتجت مساعدة إضافية، لا تتردد في السؤال!
