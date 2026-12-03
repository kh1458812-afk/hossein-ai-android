# فعال‌سازی ورود گوگل — HOSSEIN AI 0.6.7

کد اپ اکنون از Android Credential Manager استفاده می‌کند؛ برای ورود واقعی هنوز باید OAuth Provider در پنل‌ها فعال شود.

## ۱. Google Cloud

1. در Google Cloud Console پروژه HOSSEIN AI را انتخاب یا ایجاد کن.
2. Google Auth Platform و صفحه Branding / Audience را تکمیل کن.
3. در حالت Testing، حساب گوگل آزمایشی را به Test users اضافه کن.
4. یک OAuth Client از نوع Web application بساز.
5. در Authorized redirect URIs این آدرس را اضافه کن:

`https://thzncajninazarxmlvwx.supabase.co/auth/v1/callback`

6. Web Client ID و Client Secret را دریافت کن.
7. یک Android OAuth Client برای package `com.hosseinai.app` بساز و SHA-1 گواهی Debug را ثبت کن. پس از ساخت کلید Release، SHA-1 همان گواهی را هم اضافه کن.

## ۲. Supabase

در Authentication → Sign In / Providers → Google:
- Google Provider را فعال کن.
- Web Client ID و Client Secret را وارد کن.
- Redirect URL باید با callback بالا سازگار باشد.

## ۳. Build

در GitHub repository → Settings → Secrets and variables → Actions یک Secret با نام `GOOGLE_SERVER_CLIENT_ID` بساز و Web Client ID را در آن قرار بده. Client Secret هرگز نباید در GitHub Android build secret یا APK قرار بگیرد؛ محل آن فقط Supabase است.

برای ساخت محلی نیز:

```bash
gradle -PBACKEND_BASE_URL=https://thzncajninazarxmlvwx.supabase.co/functions/v1/hossein-ai-api -PGOOGLE_SERVER_CLIENT_ID="YOUR_WEB_CLIENT_ID" :app:assembleDebug
```

برای استخراج SHA-1 گواهی Debug پس از آماده‌شدن Android SDK و Gradle:

```bash
gradle :app:signingReport
```

## ۴. معیار تست

- دکمه ورود باید Credential Manager را باز کند.
- اپ باید nonce خام بسازد، SHA-256 hex آن را به Google بدهد و nonce خام را به Supabase بفرستد؛ Supabase این دو را تطبیق می‌دهد.
- Backend باید آن را از مسیر `/api/auth/google` به Supabase Auth بفرستد.
- پاسخ باید access token و refresh token داشته باشد.
- اپ باید نشست را در EncryptedSharedPreferences ذخیره کند و بعد از انقضای access token بتواند از `/api/auth/refresh` استفاده کند.

**وضعیت فعلی:** کد این جریان آماده شده و مسیر backend نسخه 50 از nonce پشتیبانی می‌کند؛ Google Provider و Client ID واقعی هنوز فعال/ثبت نشده‌اند، پس ورود واقعی هنوز تأیید نشده است.
