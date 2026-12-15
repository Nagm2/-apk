# خطوات بناء ملف APK لتطبيق «مجهري»

ملاحظة: في بيئة المحادثة هذه يتم توليد الحزمة البرمجية كاملة (ملف `index.html` المعدّل + ملفات أندرويد وCapacitor)، ويتم تجميع ملف `.apk` النهائي على جهازك عبر Android SDK / Gradle في خطوة واحدة.

## 1. المتطلبات على جهازك
- **Node.js** (الإصدار 18 أو أحدث)
- **Android Studio** (مع Android SDK و Java JDK 17)

## 2. تجهيز المشروع وبناء الـ APK
1. فك ضغط الملف `mijhari-apk-project.zip` في مجلد جديد.
2. افتح موجه الأوامر (Terminal / CMD) داخل المجلد ونفّذ:
   ```bash
   npm install
   npx cap add android
   ```
3. انسخ الملفات الجاهزة من مجلد `android-overrides/` إلى مساراتها داخل مجلد `android/` الناتج:
   - `android-overrides/AndroidManifest.xml` -> `android/app/src/main/AndroidManifest.xml`
   - `android-overrides/MainActivity.java` -> `android/app/src/main/java/com/mijhari/microscope/MainActivity.java`
   - `android-overrides/file_paths.xml` -> `android/app/src/main/res/xml/file_paths.xml`
4. (اختياري للعمل 100% بدون إنترنت عند قراءة PDF/OCR): ضع ملفات `pdf.min.js` و `pdf.worker.min.js` و `tesseract.min.js` داخل `www/libs/` (التطبيق مبرمج الآن لقراءتها محلياً أولاً والرجوع إلى الإنترنت تلقائياً إن لم توجد).
5. مزامنة وبناء الـ APK:
   ```bash
   npx cap sync android
   cd android
   ./gradlew assembleDebug
   ```
   (على ويندوز استخدم: `gradlew.bat assembleDebug`)

## 3. مكان ملف الـ APK الناتج
ستجد ملف التثبيت جاهزاً في:
`android/app/build/outputs/apk/debug/app-debug.apk`
