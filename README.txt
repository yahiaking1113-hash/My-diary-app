# مي دياري – My Diary

تطبيق مذكرات أونلاين يعمل من المتصفح على الهاتف والكمبيوتر. يستخدم Firebase Authentication وCloud Firestore، لذلك لا تُحفظ الملاحظات محلياً كبديل عن الإنترنت.

## 1) إنشاء قاعدة البيانات المجانية
1. افتح https://console.firebase.google.com وأنشئ مشروعاً باسم `my-diary`.
2. من Authentication > Get started > Sign-in method فعّل **Email/Password**.
3. من Firestore Database أنشئ قاعدة بيانات (ابدأ بوضع Production).
4. من Project settings > Your apps أضف تطبيق Web وانسخ إعدادات Firebase.
5. استبدل القيم `YOUR_...` في `index.html` بإعدادات مشروعك.

## 2) قواعد أمان Firestore
من Firestore > Rules ضع القواعد التالية ثم اضغط Publish:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/notes/{noteId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

كل مستخدم يستطيع قراءة وتعديل ملاحظاته هو فقط.

## 3) نشره أونلاين مجاناً عبر GitHub Pages
1. أنشئ مستودع GitHub جديداً وارفع ملف `index.html`.
2. افتح Settings > Pages.
3. اختر Deploy from a branch ثم `main` و`/ (root)` ثم Save.
4. انتظر رابط GitHub Pages. افتح الرابط وسجّل حساباً بالبريد وكلمة مرور.

## ملاحظات
- يحتاج إنترنت واتصال Firebase.
- هذا إصدار ويب (PWA-ready لاحقاً)، وليس APK.
- لا ترفع إعدادات سرية للخدمات الأخرى؛ إعداد Firebase Web مخصص للواجهة، والحماية الفعلية تتم بقواعد Firestore.
