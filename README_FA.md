# HOSSEIN AI v0.6.9 — سورس اصلاح‌شده برای ادامه ممیزی و ساخت

این ZIP شامل سورس Android با Kotlin و Jetpack Compose، تنظیمات Supabase، workflow ساخت و گزارش وضعیت اصلاحات است.

## تغییرات نسخه 0.6.9

- مهاجرت ورود گوگل از Google Sign-In قدیمی به Android Credential Manager؛ هش SHA-256 nonce به Google و nonce خام به Backend ارسال می‌شود.
- ذخیره امن Access Token و Refresh Token و افزودن تلاش برای تمدید نشست پس از پاسخ 401.
- اصلاح رشته ناقص خطای `GROQ_PROVIDER_NOT_CONFIGURED` که مانع کامپایل Kotlin بود.
- افزودن انتخاب عکس از گالری و ثبت عکس با دوربین از طریق FileProvider.
- اتصال صفحه سهمیه‌ها به `GET /api/usage` و نمایش مصرف روزانه واقعی.
- حذف ابزارهای نمایشی/غیرفعال Office و حذف Helper پاورپوینت از سورس اپ.
- به‌روزرسانی تم رابط به سفید/آبی/مشکی و نسخه برنامه به 0.6.9.
- شناسه عمومی Google Web Client در Gradle تنظیم شده و Workflow ساخت بدون نیاز به Secret کلاینت اجرا می‌شود.
- صفحه تنظیمات بازبینی و مرتب شد؛ پاک‌سازی cache و پنجره درباره برنامه عملیاتی‌اند و خطای ورود گوگل در صفحه چت نمایش داده می‌شود.

## Backend فعال

- پروژه: `thzncajninazarxmlvwx`
- تابع: `hossein-ai-api`
- نسخه زنده در زمان تهیه این بسته: **50 — ACTIVE**
- سلامت عمومی: دیتابیس و provider flags برای Groq chat، image analysis، search و Cloudflare image برابر true گزارش شده‌اند.
- Endpoint محافظت‌شده `/api/me` بدون Bearer token پاسخ 401 داده است.
- سهمیه‌های واقعی در `QUOTA_SETTINGS_FA.md` ثبت شده‌اند.

## وابستگی Backend

تابع Supabase در نسخه 50 فعال است و قرارداد مسیرهای اصلی آن با کلاینت بررسی شده؛ اما ZIP اولیه فایل سورس `index.ts` تابع را شامل نمی‌شد. جزئیات این محدودیت در `SUPABASE_SOURCE_STATUS_FA.md` آمده است. برای Build اپ به سورس تابع نیاز نیست، چون کلاینت به نسخه زنده متصل می‌شود؛ برای بازتولید مستقل Backend باید سورس تابع نیز به مخزن اضافه شود.

## محدودیت اعتبارسنجی

این محیط Android SDK، Gradle و Android build-tools ندارد؛ بنابراین `assembleDebug`, `assembleRelease`, lint و تست روی دستگاه در این نوبت اجرا نشده‌اند. اجرای `kotlinc` بدون Android/Compose dependencies نیز صرفاً برای یافتن خطاهای نحوی استفاده شده و جایگزین Gradle build نیست. به همین دلیل این بسته APK نهایی یا تأییدشده برای انتشار نیست.

Google Provider باید در Supabase با Web Client ID و Client Secret معتبر فعال باشد. Client ID عمومی در Gradle تنظیم شده است؛ Client Secret فقط در Supabase نگهداری می‌شود و نباید در APK یا ZIP قرار گیرد. ورود واقعی همچنان باید روی APK نصب‌شده آزمایش شود.

**هدف تحویل:** پس از اجرای CI و تکمیل OAuth و تست end-to-end، فقط مرحله آماده‌سازی انتشار و امضای نهایی APK باقی بماند.
