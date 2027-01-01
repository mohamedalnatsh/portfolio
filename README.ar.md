# محمد عبد النبي (النتشة) | الموقع الشخصي

<div dir="ltr">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

</div>

🌐 [English](README.md)

كود موقعي الشخصي: موقع ثابت من أربع صفحات، بتبديل بين العربية والإنجليزية ونموذج تواصل يعمل بلا سيرفر.

✉️ [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com) · 🌐 [الموقع الحيّ](https://mohamedalnatsh.github.io/portfolio/)

**[افتح النسخة الحية](https://mohamedalnatsh.github.io/portfolio/)**

---

## نظرة عامة

أربع صفحات ثابتة، بلا إطار عمل وبلا خطوة بناء. يعرض الموقع من أنا، والأعمال التي أنجزتها، وطريقة للتواصل. الملف `script.js` يحمل قاموس الترجمة كاملاً ومنطق تبديل اللغة ونموذج التواصل وقائمة رموز الدول والسلوكيات الصغيرة، و`contact-worker.js` هو Cloudflare Worker يستقبل رسائل النموذج ويرسلها بالبريد، فلا يظهر بريد أو مفتاح API داخل الصفحة.

## المميزات

- **واجهة بلغتين**: قاموس واحد عبر `data-i18n` في `script.js` بالعربية والإنجليزية، مع تذكّر الاختيار في `localStorage` تحت المفتاح `lang` ودعم اتجاه RTL للعربية.
- **نموذج تواصل بلا سيرفر**: يرسل JSON إلى Cloudflare Worker (`contact-worker.js`) يتحقق من البيانات ويضبط CORS ويرسل الرسالة، دون كشف حساب بريد في الصفحة.
- **رموز اتصال الدول**: قائمة دول قابلة للبحث مع رمز الاتصال المناسب في نموذج التواصل.
- **تحقق في المتصفح** مع رسائل خطأ في المكان، وتهريب (escape) لمدخلات المستخدم قبل العرض.
- **تفاصيل إنتاجية صغيرة**: تمييز الرابط النشط، تحديث سنة الحقوق تلقائياً، صفحة 404 خاصة، و`robots.txt` و`sitemap.xml` وأيقونة موقع.

## التقنيات المستخدمة

| المجال | التقنيات |
| :--- | :--- |
| البنية | HTML5 |
| التنسيق | CSS3 |
| المنطق | JavaScript (ES6+) |
| الأيقونات | Font Awesome 6.5.2 عبر CDN |
| الخلفية | Cloudflare Workers لنموذج التواصل |
| الاستضافة | GitHub Pages |

## التشغيل والإعداد

لا خطوة بناء ولا مكتبات. استنسخ المستودع:

```bash
git clone https://github.com/mohamedalnatsh/portfolio.git
cd portfolio
```

افتح `index.html` مباشرة، أو شغّل سيرفراً محلياً:

```bash
python -m http.server 8000
```

ثم افتح <http://localhost:8000>.

الموقع يعمل دون الـWorker؛ نموذج التواصل وحده يحتاج نقطة نهاية منشورة:

1. أنشئ Cloudflare Worker والصق فيه `contact-worker.js`.
2. اضبط المستلم وبيانات مزوّد البريد في متغيّرات بيئة الـWorker.
3. وجّه نقطة النهاية في `script.js` إلى رابط الـWorker.

## ملاحظات

الصور في `public/images/` هي مصغّرات المشاريع المستخدمة في صفحة الأعمال.

## هيكل المشروع

```text
portfolio/
├── index.html          # الرئيسية: تعريف ومهارات وأعمال مختارة
├── projects.html       # قائمة المشاريع
├── contact.html        # نموذج التواصل
├── 404.html
├── script.js           # قاموس الترجمة وتبديل اللغة ومنطق النموذج
├── contact-worker.js   # Cloudflare Worker لاستقبال رسائل النموذج
├── style.css
├── public/images/      # مصغّرات المشاريع
├── favicon.svg
├── robots.txt
└── sitemap.xml
```

## المؤلف

**محمد عبد النبي (النتشة)**، مطوّر واجهات أمامية وبرمجيات.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- الموقع الشخصي: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- البريد: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## الترخيص

المستودع لا يحتوي على ملف ترخيص. راجع المؤلف قبل إعادة استخدام الكود.
