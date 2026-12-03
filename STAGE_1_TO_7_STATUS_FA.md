# گزارش تحویل کار تا مرحله ۷ — HOSSEIN AI v0.6.7

## خلاصه تغییرات

1. سورس Kotlin بازبینی شد؛ خطای رشته ناقص Groq برطرف شد.
2. Google Sign-In قدیمی حذف و Credential Manager اضافه شد؛ nonce تصادفی تولید می‌شود؛ هش SHA-256 آن به Google و مقدار خام به Backend ارسال می‌شود.
3. Supabase Edge Function از نسخه 48 به 49 برای nonce و سپس به نسخه 50 برای Refresh Token ارتقا یافت.
4. پاسخ‌های Google، Login و Register اکنون Refresh Token نیز برمی‌گردانند.
5. اپ Refresh Token را رمزگذاری‌شده نگه می‌دارد و برای پاسخ 401 تلاش کنترل‌شده جهت تمدید نشست و تکرار درخواست دارد.
6. انتخاب عکس از گالری و گرفتن عکس با دوربین با FileProvider اضافه شد.
7. صفحه سهمیه به endpoint واقعی `/api/usage` وصل شد.
8. ابزارهای Office غیرفعال و کد PowerPoint از اپ حذف شد؛ ویدئو همچنان غیرفعال است.
9. تم به رنگ‌های روشن و آبی تغییر کرد.
10. workflow ساخت APK برای دریافت Web Client ID از Secret آماده شد.

## وضعیت بک‌اند زنده

- Supabase project: `thzncajninazarxmlvwx`
- Edge Function: `hossein-ai-api`
- نسخه: `50`, وضعیت: `ACTIVE`
- Health: `ok:true`, database=`ok`.
- Auth guard: `/api/me` بدون توکن `401` برگرداند.
- quota: daily; chat 250, search 25, image 7, file 30, tts 40, stt 20, video 0.

## محدودیت‌های باقی‌مانده تا تکمیل مرحله ۷

- در محیط ساخت فعلی Android SDK و Gradle نصب نیست؛ Build واقعی، lint و unit test انجام نشده است.
- Google Provider در Supabase و Google Cloud هنوز به Client ID/Secret و SHA-1 واقعی وابسته است.
- تست تراکنش واقعی Groq، Vision، Cloudflare و web search با Session معتبر اجرا نشده است.
- خطاهای runtime و رفتار واقعی روی دستگاه فیزیکی هنوز قابل تأیید نیستند.

بنابراین ادعای «همه مراحل تا ۷ کاملاً تمام و تست شده» درست نیست. این بسته بیشترین اصلاح قابل‌اعمال و قابل‌بررسی در محیط فعلی را نگه می‌دارد؛ برای بستن مرحله ۷ باید CI/Gradle build و تست end-to-end تکمیل شود.

## هشدار امنیتی ثبت‌شده

Supabase Security Advisor هشدار داد که `Leaked Password Protection` در Auth غیرفعال است. این تنظیم باید پیش از انتشار در داشبورد Auth فعال و دوباره بررسی شود.
