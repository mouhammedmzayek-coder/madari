# مداري: دليل الإعداد (مرة واحدة)

## 1) رفع التطبيق على GitHub Pages
1. أنشئ حساباً على github.com ثم مستودعاً جديداً باسم `madari` من النوع Public.
2. اختر Add file ثم Upload files، وارفع **محتويات** مجلد madari كلها، ثم Commit changes.
3. Settings ← Pages ← Source: Deploy from a branch ← الفرع main والمجلد / (root) ← Save.
4. بعد دقائق يظهر الرابط: `https://USERNAME.github.io/madari/`

الملفات العامة هي برنامج التطبيق فقط. مهامك لا تُرفع إلى GitHub.

## 2) إعداد Google
1. افتح console.cloud.google.com وأنشئ مشروعاً باسم madari.
2. APIs & Services ← Library ← ابحث عن Google Drive API ← Enable.
3. افتح Google Auth Platform ← Get started: اكتب اسم التطبيق وبريدك، واختر Audience: External.
4. Audience ← Test users ← أضف بريدك.
5. Clients ← Create client ← النوع Web application.
6. في Authorized JavaScript origins أضف: `https://USERNAME.github.io` (دون /madari ودون / في النهاية).
7. انسخ Client ID. لا تحتاج إلى Client secret، ولا تضعه في أي ملف.

## 3) وضع المعرّف في التطبيق
في GitHub افتح config.js ← أيقونة القلم ← الصق المعرّف بين علامتي الاقتباس ← Commit.

## 4) التثبيت
- الكمبيوتر (Chrome أو Edge): افتح الرابط ← أيقونة التثبيت في شريط العنوان.
- أندرويد (Chrome): القائمة ← تثبيت التطبيق / إضافة إلى الشاشة الرئيسية.
- آيفون (Safari): زر المشاركة ← إضافة إلى الشاشة الرئيسية.

ثم اضغط «ربط Google Drive» على كل جهاز بالحساب نفسه.

## نقل بياناتك القديمة
في النسخة القديمة: «حفظ نسخة احتياطية»، وفي الجديدة: «استعادة نسخة».

## حدود
- جلسة Google تنتهي بعد نحو ساعة، فاضغط «ربط Google Drive» من جديد للمزامنة. عملك يبقى محفوظاً على الجهاز.
- التنبيهات تعمل والتطبيق مفتوح فقط.
- ملف البيانات في مجلد مخفي خاص بالتطبيق، فلا يظهر بين ملفاتك في Drive.
