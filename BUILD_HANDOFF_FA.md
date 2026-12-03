# راه تحویل ساخت APK — HOSSEIN AI 0.6.9

## تنظیمات آماده
- Backend URL پروژه Supabase در Gradle تنظیم شده است.
- Google Web Client ID عمومی در `app/build.gradle` ثبت شده است.
- Client Secret فقط در Supabase Auth Provider نگهداری می‌شود.
- کلیدهای Groq و سایر سرویس‌ها نباید داخل APK یا مخزن قرار بگیرند.
- سورس تابع Supabase نسخه 51 در مخزن GitLab ثبت شده است.

## ساخت با GitLab CI
مخزن پروژه:
https://gitlab.com/hossein_ai_video/hossein-ai

فایل `.gitlab-ci.yml` مخزن به‌روزرسانی شده و نسخه 0.6.9 را در اولویت انتخاب می‌کند.
1. فایل `HOSSEIN_AI_v0.6.9_RELEASE_CANDIDATE_SOURCE.zip` را در ریشه مخزن GitLab بارگذاری کن.
2. پس از ثبت فایل، GitLab باید pipeline را اجرا کند.
3. در صورت موفقیت، از بخش Jobs / Artifacts فایل‌های Debug و Release unsigned را دریافت کن.
4. Debug برای نصب آزمایشی است؛ Release unsigned هنوز برای انتشار مایکت امضا نشده است.

## مانع فعلی GitLab
در تلاش برای اجرای pipeline، GitLab پیام داد:
`Identity verification is required in order to run CI jobs`
این محدودیت حساب است و با تغییر کد قابل رفع نیست. فقط از فرایند رسمی خود GitLab استفاده کن؛ راه دور زدن آن ارائه نمی‌شود.

## امضای انتشار
برای انتشار عمومی در مایکت، APK نهایی باید با keystore خصوصی مالک برنامه امضا شود. کلید خصوصی و رمز آن را داخل ZIP یا Git commit نکن.

## وضعیت آزمون
- بررسی ایستای سورس: 17/17 موفق.
- XML و YAML: معتبر.
- `backend/server.js`: بررسی نحوی Node.js موفق.
- Gradle build، lint، unit tests، نصب روی گوشی و تراکنش end-to-end در این نوبت اجرا نشده‌اند.
- بنابراین این بسته سورس اصلاح‌شده و آماده اجرای CI است، نه APK تأییدشده.
