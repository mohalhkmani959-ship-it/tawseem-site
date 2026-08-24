# توسيم — دليل التشغيل

## الملفات
| الملف | الوظيفة |
|---|---|
| `index.html` | الموقع العام للزوار |
| `admin.html` | لوحة تحكمك: الرد على العملاء + الزوار + التقييمات |
| `assets/factory-4k.mp4` | فيديو الخلفية (ضعه بنفسك) |

ارفع الملفات كما هي إلى الاستضافة بعد شراء الدومين. لوحة التحكم على:
`https://اسم-موقعك/admin.html`

---

## ١. الوضع التجريبي (يعمل الآن بدون أي إعداد)
- عداد الزوار، التقييمات، والمحادثة تعمل مباشرة، لكن البيانات محفوظة **على جهاز الزائر فقط**.
- رمز دخول لوحة التحكم: `tawseem2026` (غيّره من متغيّر `DEMO_PASSCODE` في `admin.html`).
- استخدمه للتجربة فقط. للنشر الحقيقي أكمل الخطوة ٢.

## ٢. تشغيل النظام الحقيقي (Firebase — مجاني)

1. افتح `console.firebase.google.com` وأنشئ مشروعاً باسم `tawseem`.
2. من **Build ← Firestore Database** اضغط *Create database* واختر الوضع Production ومنطقة قريبة.
3. من **Build ← Authentication ← Sign-in method** فعّل:
   - **Anonymous** (للزوار)
   - **Email/Password** (لك أنت)، ثم من تبويب *Users* أضف بريدك وكلمة مرورك.
4. من **Project settings ← Your apps** اختر Web `</>` وانسخ كائن `firebaseConfig`.
5. الصق القيم في مكانين:
   - `index.html` → متغيّر `FIREBASE` (قرب نهاية الملف)
   - `admin.html` → متغيّر `FIREBASE` (أعلى السكربت)
6. من **Firestore ← Rules** الصق التالي وبدّل البريد ببريدك ثم اضغط Publish:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isAdmin() {
      return request.auth != null && request.auth.token.email == 'admin@tawseem.sa';
    }

    // عداد الزوار: أي زائر يزيده
    match /meta/stats {
      allow read: if true;
      allow write: if request.auth != null;
    }

    // إعدادات الموقع: الجميع يقرأ، وأنت وحدك تعدّل
    match /meta/config {
      allow read: if true;
      allow write: if isAdmin();
    }

    // طلبات عروض الأسعار: الزائر يرسل، وأنت وحدك تقرأ
    match /leads/{leadId} {
      allow create: if request.auth != null;
      allow read, update, delete: if isAdmin();
    }

    // التقييمات: الجميع يقرأ، وكل زائر يكتب تقييمه هو فقط
    match /reviews/{visitorId} {
      allow read: if true;
      allow write: if isAdmin() || (request.auth != null && request.auth.uid == visitorId);
    }

    // المحادثات: الزائر يرى محادثته فقط، وأنت ترى الكل
    match /chats/{visitorId} {
      allow read, write: if isAdmin() || (request.auth != null && request.auth.uid == visitorId);
      match /messages/{msgId} {
        allow read, write: if isAdmin() || (request.auth != null && request.auth.uid == visitorId);
      }
    }
  }
}
```

7. من **Authentication ← Settings ← Authorized domains** أضف دومينك.

بعدها: كل زائر يزيد العداد، التقييمات تظهر للجميع، ورسائل العملاء تصلك في `admin.html` لحظياً وتقدر ترد عليها من نفس الشاشة — ويشوف العميل ردك داخل الموقع بدون تحديث الصفحة.

---

## ٣. حساب الأدمن وتعديل البيانات

**إنشاء حسابك:** Firebase Console ← **Authentication ← Users ← Add user** ← اكتب بريدك وكلمة مرور.
نفس البريد لازم يكون مكتوباً داخل `isAdmin()` في قواعد الأمان بالأعلى.
لتغيير كلمة المرور لاحقاً: نفس الصفحة ← النقاط الثلاث بجانب المستخدم ← Reset password.

**الدخول:** `موقعك.com/admin.html` ← بريدك وكلمة المرور.

**تبويبات اللوحة:**
| التبويب | ماذا تفعل فيه |
|---|---|
| المحادثات | كل من راسلك: اسمه، بريده، رقمه، ورسائله — وترد عليه مباشرة |
| الطلبات | كل من عبّأ نموذج عرض السعر: المطلوب، الكمية، الملاحظات، ورقمه |
| الزوار والتقييمات | عدد الزوار، متوسط النجوم، وكل الآراء المكتوبة |
| الإعدادات | تعدّل الجوال والواتساب والإنستقرام والبريد والعنوان وأوقات العمل والسجل التجاري وعنوان الواجهة — بالعربي والإنجليزي |

أي تعديل في **الإعدادات** ينشر على الموقع مباشرة بدون فتح الكود.
القيم المكتوبة داخل `CONFIG` في `index.html` تبقى كقيم افتراضية فقط إذا لم تُحفظ إعدادات من اللوحة.

## ٤. المحادثة: بيانات إجبارية
لا تُفتح شاشة الكتابة قبل أن يدخل الزائر **الاسم + البريد الإلكتروني + رقم الجوال**.
قائمة الدول تضم 217 دولة مع العلم ومفتاح الاتصال، ويُرفض أي رقم لا يطابق عدد أرقام الدولة المختارة
(مثال: السعودية 9 أرقام، الكويت 8، مصر 10). الأصفار في البداية تُحذف تلقائياً.
كل هذه البيانات تظهر لك في `admin.html` مع كل محادثة.

## ٥. الفيديو
ضع فيديو المصنع باسم `assets/factory-4k.mp4`. إذا لم يوجد، يظهر مشهد متحرك بديل تلقائياً.
