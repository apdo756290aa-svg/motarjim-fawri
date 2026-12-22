# مترجم فوري — الكود المصدري

تطبيق أندرويد ياخد صورة الشاشة، يقرأ النص الإنجليزي بـ ML Kit (OCR على الجهاز)، يترجمه عربي
(ML Kit Translate، موديل محلي بعد تحميله مرة واحدة)، ويرسم العربي مكان النص الأصلي في طبقة overlay
فوق أي تطبيق. شغّال أوفلاين بعد أول تحميل للموديل، ومفيش سيرفر ولا حساب.

- Package: `com.macode.fawri`
- آخر نسخة مبنية: **1.5** (versionCode 6)
- minSdk 26 · targetSdk 33 · compileSdk 34 · Java 17 · مفيش AndroidX UI (Views عادية)

## المحتوى

`motarjim-fawri-src.zip` فيه المشروع كامل:

```
fawri/
  build.gradle            (AGP 8.1.4، buildDir محوّل لـ /tmp/gbuild)
  settings.gradle
  gradle.properties
  local.properties        (sdk.dir — عدّله عندك)
  BUILD-NOTES.md          (سجل كل نسخة: السبب والإصلاح)
  app/build.gradle        (deps: mlkit text-recognition 16.0.1 + translate 17.0.3)
  app/src/main/AndroidManifest.xml
  app/src/main/java/com/macode/fawri/
      MainActivity.java           شاشة الإعدادات والصلاحيات
      ScreenTranslateService.java التصوير + OCR + الترجمة + الطبقة العائمة  (القلب)
      TranslationEngine.java      مترجم EN→AR مشترك
      FawriApp.java               crash handler عام
      CrashActivity.java          شاشة الخطأ (نسخ التفاصيل)
      State.java                  حالة الخدمة بدون تحميل كلاسات ML Kit
  app/src/main/res/               الثيم + الأيقونات (mipmap-*)
```

## البناء

محتاج JDK 17 + Android SDK (platform 34 + build-tools 34.0.0) + Gradle 8.5. التفاصيل الكاملة
(روابط التحميل وترتيب التركيب) في `BUILD-NOTES.md` جوه الـzip.

```
export JAVA_HOME=<jdk17>
export ANDROID_HOME=<android-sdk>
gradle --no-daemon assembleRelease
```

## مفتاح التوقيع — مش في الريبو (بشكل مقصود)

`app/fawri.jks` مش مرفوع هنا. ده مفتاح توقيع التطبيق: أي حد معاه المفتاح وكلمة السر يقدر يبني
نسخة معدّلة وأندرويد يقبلها كتحديث شرعي لنفس التطبيق. الريبو public، فرفعه معناه تسليم القدرة دي لأي حد.

مكان المفتاح دلوقتي:
- Google Drive بتاع صاحب التطبيق، فولدر خاص غير مشترك اسمه `MA Code - signing keys`، والملف جواه `fawri.jks`
  (https://drive.google.com/file/d/1kUWw14JlwcZ3F3RS3nHIbf7HR-fY1RL2/view).
- كلمة السر في خزنة Instinct، عنصر اسمه `MA Code fawri keystore` (login). مش مكتوبة في أي ملف هنا.

البناء بيقرأ إعدادات التوقيع من `keystore.properties` في جذر المشروع (مش مرفوع):

```
storeFile=fawri.jks
storePassword=...
keyAlias=fawri
keyPassword=...
```

لو الملف مش موجود، الـbuild ينجح والـAPK يطلع غير موقّع — لازم يتوقّع قبل التوزيع، ولازم يكون بنفس
المفتاح عشان يتركب كتحديث فوق النسخ الموجودة.

alias: `fawri` · RSA 2048 · SHA-256 للشهادة: `73cc27ab9c574602521e163e4552ae830c47df0c507febfb877cb8eba1708ea`

كلمة السر اتغيرت (rotation) يوم 2026-12-23 بعد ما اتكشفت في كوميت قديم؛ المفتاح نفسه ما اتغيرش،
فأي نسخة جديدة بتتركب كتحديث عادي فوق 1.5.

## سجل النسخ (ملخص)

- **1.0** أول نسخة كاملة (تصوير + OCR + ترجمة + overlay + زرار عائم). قفلت عند الفتح على الجهاز.
- **1.1** إصلاح القفلة: مفيش تهيئة تقيلة عند الفتح، crash handler عام + شاشة خطأ، شيل تهيئة androidx.startup.
- **1.2** العربي تلقائي من غير دوسة، بلون الصفحة نفسه، ولون الخط بيتقلب لوحده.
- **1.3** «إيقاف» بيمسح العربي ويرجّع الشاشة زي الأصل، والغطاء أكبر من مربع النص.
- **1.4** الغطاء الفاضي بيترسم قبل الترجمة (مفيش تداخل)، وشريط أسود معتم على خلفيات الفيديو.
- **1.5** إصلاح الإحداثيات: `getCurrentWindowMetrics` بدل `getMaximumWindowMetrics`، إعادة بناء سطح
  التصوير عند الدوران، وتحويل صريح من بكسل الصورة لبكسل الشاشة.

## حدود معروفة

- OCR لاتيني بس (إنجليزي). مفيش ياباني/صيني.
- لو الـOCR ما رصدش سطر (خط مزخرف أو شفاف) مفيش غطاء يتغطى بيه.
- الفقاعات الصغيرة جدًا الخط فيها بيبقى صغير (auto-size من 5sp).
- الوضع التلقائي كل ثانيتين بيشيل الطبقة ~90ms عشان يقرأ الشاشة ⇒ رمشة خفيفة.
