# گزارش بازیابی و ممیزی HOSSEIN AI v0.6.0

## نتیجه بازیابی
- آرشیو ورودی با موفقیت باز و استخراج شد.
- سلامت CRC آرشیو: موفق.
- تعداد فایل‌های اصلی: ۳۶.
- نسخه اعلام‌شده در `app/build.gradle`: `0.6.0`، کد نسخه `600`.
- این بسته شامل پروژه Android/Kotlin و فایل‌های رابط کاربری است؛ صرفاً یک بسته تنظیمات نیست.

## اصلاحات قبلی که در سورس واقعاً وجود دارند
1. `BackendApi.kt` هدر `Authorization: Bearer $token` را می‌سازد.
2. `SettingsScreen.kt` از `Spacer` استفاده می‌کند.
3. `ChatsScreen.kt`، `IconButton` را import کرده است.
4. `TokenStore.kt` از `EncryptedSharedPreferences` با طرح‌های AES256_SIV و AES256_GCM استفاده می‌کند.
5. وابستگی `androidx.credentials:credentials-play-services-auth:1.3.0` در Gradle وجود دارد.
6. `AndroidManifest.xml` دارای `android:supportsRtl="true"` است.

## ایرادهای مهمی که در بررسی ایستا دیده شدند
این موارد باید پیش از ادعای Build موفق اصلاح و سپس با Gradle واقعی آزموده شوند:

### 1. ProGuard
فایل فعلی `app/proguard-rules.pro` شامل دستور `-adddontoandroidjar` است که دستور استاندارد معتبر ProGuard نیست.
همچنین قواعد OkHttp از namespace قدیمی `com.squareup.okhttp` استفاده می‌کنند، در حالی که وابستگی پروژه `com.squareup.okhttp3:okhttp:4.12.0` و package آن `okhttp3` است.

### 2. تداخل احتمالی BuildConfig
پروژه یک کلاس دستی به نام `com.hosseinai.app.BuildConfig` دارد. Android Gradle Plugin نیز به‌طور پیش‌فرض کلاس BuildConfig تولید می‌کند. باید تولید خودکار BuildConfig غیرفعال شود یا مقادیر به روش استاندارد Gradle منتقل شوند؛ در غیر این صورت احتمال برخورد نام کلاس وجود دارد.

### 3. خطاهای آشکار در importهای Compose
در چند فایل، importها با APIهای استفاده‌شده همخوان نیستند. نمونه‌های قابل مشاهده:
- `MessageBubble.kt`، import مشکوک/نامعتبر `androidx.compose.foundation.layout.Size` دارد.
- `ChatScreen.kt` از `collectAsState` و چند extension مربوط به layout استفاده می‌کند، اما importهای متناظر در ابتدای فایل دیده نمی‌شوند.
- `MainActivity.kt` از `Modifier.padding` و `fillMaxWidth` استفاده می‌کند، اما importهای متناظر در ابتدای فایل دیده نمی‌شوند.
- `ToolsPanel.kt` از `Row`، `Color` و چند extension مربوط به layout استفاده می‌کند، بدون آنکه importهای متناظر در ابتدای فایل دیده شوند.
- در چند فایل از `Default.*` برای آیکون‌ها استفاده شده، اما importهای آیکون‌های filled در فایل‌ها دیده نمی‌شوند؛ ممکن است به وابستگی و importهای تکمیلی نیاز باشد.

### 4. قابلیت‌هایی که هنوز واقعی/کامل نیستند
- `ChatViewModel.kt` پاسخ نمونه محلی تولید می‌کند و هنوز `BackendApi.sendMessage` را فراخوانی نمی‌کند.
- `PowerPointHelper.kt` فایل متنی `.txt` می‌سازد، نه فایل واقعی `.pptx`.
- `ChatScreen.kt` انتخاب ابزار را دریافت می‌کند اما عملیات ابزار را اجرا نمی‌کند.
- `ChatsScreen.kt` از داده‌های نمونه استفاده می‌کند؛ کلیک روی چت‌ها عملیاتی ندارد و سنجاق‌کردن در حافظه موقت UI است.
- `BuildConfig.kt` هنوز دارای placeholder برای Google Server Client ID و Backend URL است.
- در آرشیو، Gradle Wrapper (`gradlew` و `gradle/wrapper`) وجود ندارد.

## فایل ProGuard پیشنهادی (جدا از سورس اصلی)
محتوای پیشنهادی در `PATCHES/proguard-rules.pro.recommended` قرار دارد. این فایل عمداً جایگزین خودکار فایل اصلی نشده است.

## وضعیت اعتبارسنجی
- استخراج آرشیو: موفق.
- بررسی ساختار و محتوای فایل‌ها: انجام شد.
- اجرای Gradle build و تولید APK: انجام نشده؛ محیط فعلی فاقد Gradle Wrapper/Gradle نصب‌شده در بسته است و سورس نیز ایرادهای ایستای بالا دارد.
- بنابراین این آرشیو را نباید «APK ساخته‌شده» یا «Build موفق» معرفی کرد.


---

## الحاقیه نسخه اصلاحی 0.6.1
در بسته اصلاحی 0.6.1، موارد زیر تغییر کرده‌اند: پاسخ نمونه ChatViewModel حذف و مسیر واقعی Backend متصل شده؛ مولد اولیه OOXML برای PPTX اضافه شده؛ خطاهای ایستای Compose/Gradle/Manifest که در ممیزی مشخص شده بود اصلاح شده‌اند؛ Backend نمونه و Workflow ساخت APK در GitHub Actions اضافه شده‌اند. این تغییرات هنوز در این محیط با Android SDK/Gradle کامپایل نشده‌اند؛ وضعیت قطعی Build فقط پس از اجرای Workflow یا ساخت محلی مشخص می‌شود.
