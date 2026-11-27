# دليل تجهيز وبناء تطبيق الأندرويد (APK) والـ PWA — BAFRA CHALLENGE

## 1. الحالة الفعلية داخل البيئة السحابية (Google AI Studio)
- الخادم التطويري على المنفذ `3000` وحزمة الويب التقدمية (**PWA**) وبنية تغليف الموبايل (**Capacitor Android Wrapper**) مهيّأة بالكامل داخل المشروع بتكلفة صفر (`$0`).
- حاوية Linux السحابية في Google AI Studio لا تتضمن Java JDK أو Android SDK/Gradle؛ لذلك يتم توليد وتحديث مشروع الأندرويد الجاهز (`android/` + `capacitor.config.ts` + `dist/`) هنا بالكامل، بينما يتم استخراج ملف `.apk` القابل للتثبيت على الهاتف (مثل **OPPO A94**) في خطوة واحدة على الكمبيوتر عبر Android Studio أو عبر GitHub Actions مجاناً.

## 2. الإعدادات الجاهزة داخل المشروع
- **`capacitor.config.ts`**:
  - `appId`: `com.bafrachallenge.game`
  - `appName`: `BAFRA CHALLENGE`
  - `webDir`: `dist`
  - إعدادات الأمان: `androidScheme: "https"`, `cleartext: false`, `allowMixedContent: false`
- **`mobile/store-metadata/store-config.json`**:
  - `minSdkVersion: 24` (Android 7.0+) — متوافق بالكامل مع **OPPO A94** وأغلب هواتف الأندرويد الحديثة.
  - `targetSdkVersion: 35` / `compileSdkVersion: 35`.
- **`vite.config.ts` (PWA)**:
  - ملف Manifest عربي كامل (`dir: "rtl"`, `lang: "ar"`, `display: "standalone"`) وأيقونات `192x192` و`512x512` و`maskable` مع Workbox للتخزين والعمل أوفلاين.
- **`.github/workflows/mobile-build.yml`**:
  - مسار CI/CD مجاني جاهز لبناء `app-debug.apk` تلقائياً على سحابة GitHub عند الرفع.

## 3. أسرع 3 طرق للحصول على التطبيق على موبايلك (مثل OPPO A94) والكمبيوتر

### الطريقة الأولى (الأسرع والأسهل — بدون أي تثبيت أو أوامر): تطبيق PWA مباشر
1. افتح رابط التطبيق من متصفح **Google Chrome** على هاتف **OPPO A94** (أو Chrome / Edge على الكمبيوتر).
2. اضغط زر **«تثبيت التطبيق»** من تبويب الإعدادات، أو من قائمة المتصفح (`⋮`) اختر **«تثبيت التطبيق / Install App»** أو **«إضافة إلى الشاشة الرئيسية»**.
3. سيُثبّت تطبيق **تحدي بافرا** بأيقونته المستقلة ويعمل بملء الشاشة مع دعم اللعب المحلي أوفلاين.

### الطريقة الثانية (بناء ملف APK مجاناً تلقائياً عبر GitHub Actions)
1. فك ضغط حزمة التسليم `exports/bafra-challenge-bundle.zip` وارفع المشروع إلى مستودع GitHub (خاص أو عام).
2. من تبويب **Actions** شغّل المسار **`BAFRA Challenge Web & Android APK`** واختر `android-debug`.
3. بعد اكتمال البناء، حمّل ملف `app-debug.apk` من قسم **Artifacts** وانقله لهاتف OPPO A94 ثم اضغط لتثبيته (بعد تفعيل التثبيت من هذا المصدر عند الطلب).

### الطريقة الثالثة (بناء APK محلياً عبر Android Studio على الكمبيوتر)
1. فك ضغط حزمة `exports/bafra-challenge-bundle.zip` على جهاز كمبيوتر يحتوي على Node.js 22 وJava 17 وAndroid Studio.
2. افتح مجلد المشروع وشغّل:
   ```bash
   npm ci && npm run build
   npx cap sync android
   ```
3. افتح مجلد `android/` داخل Android Studio واختر من القائمة العلوية:
   **Build → Build Bundle(s) / APK(s) → Build APK(s)** (أو نفّذ `cd android && ./gradlew assembleDebug`).
4. خذ الملف الناتج `android/app/build/outputs/apk/debug/app-debug.apk` وثبّته مباشرة على هاتفك.

## 4. إعدادات الأمان في AndroidManifest & Network Security Config
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```
- `android:allowBackup="false"`
- `android:fullBackupContent="false"`
- `android:usesCleartextTraffic="false"`
- `android:networkSecurityConfig="@xml/network_security_config"`
