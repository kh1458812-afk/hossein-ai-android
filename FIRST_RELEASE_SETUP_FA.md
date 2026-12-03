# تنظیمات نسخه اول HOSSEIN AI

## قابلیت‌های نسخه اول
- ورود با Google از طریق Credential Manager و Supabase Auth.
- چت و تحلیل تصویر با Groq.
- جست‌وجوی وب.
- تولید تصویر با Cloudflare Workers AI.
- ذخیره گفتگوها و فایل‌های تصویری در Supabase.
- سهمیه‌های روزانه کنترل‌شده از Backend.

PDF، Word، Excel، PowerPoint و تولید ویدئو در نسخه اول وجود ندارند.

## موارد تنظیمی بیرون از سورس
1. فعال‌سازی Google Provider در Supabase و ثبت Web Client ID/Secret.
2. ثبت Android package `com.hosseinai.app` و SHA-1 گواهی‌های Debug/Release در Google Cloud.
3. ثبت Web Client ID در GitHub Actions Secret با نام `GOOGLE_SERVER_CLIENT_ID` و در تنظیمات Build.
4. کنترل وجود و اعتبار `GROQ_API_KEY` و متغیرهای مدل در Supabase Secrets.
5. کنترل اعتبار `CLOUDFLARE_API_TOKEN` و `CLOUDFLARE_ACCOUNT_ID`.

هیچ API key یا OAuth Client Secret را در چت، ZIP، سورس Android یا APK قرار ندهید. وجود provider flag در `/health` به معنی موفقیت واقعی درخواست سرویس‌دهنده نیست.
