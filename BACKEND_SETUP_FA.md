> **یادداشت وضعیت:** این راهنما مربوط به Backend قدیمی Node/Render و نسخه‌های قبلی است؛ اپ فعلی به Edge Function فعال Supabase متصل است. برای تنظیم فعلی به `SUPABASE_GROQ_SETUP_FA.md` مراجعه کن.

# راه‌اندازی Backend پروژه HOSSEIN AI v0.6.3

## سرویس‌های پیاده‌سازی‌شده
- تأیید Google ID Token و صدور نشست JWT هفت‌روزه.
- چت با API سازگار با OpenAI Chat Completions و نگهداری تاریخچه گفتگو.
- ساخت فهرست گفتگوها، ایجاد گفتگوی جدید، دریافت پیام‌ها و سنجاق/برداشتن سنجاق.
- سهمیه روزانه مستقل برای چت، تولید تصویر و جست‌وجوی وب.
- تولید تصویر از API سازگار با OpenAI Images.
- جست‌وجوی وب از طریق Tavily.
- ویدئو، تحلیل تصویر، اجرای کد و تولید فایل عمومی تا زمان پیاده‌سازی مسیر امن غیرفعال هستند.

## استقرار Backend
1. Node.js نسخه 20 یا جدیدتر را روی یک میزبان Node فعال کنید.
2. محتوای پوشه `backend` را روی میزبان قرار دهید.
3. `npm install` و سپس `npm start` را اجرا کنید.
4. متغیرهای نمونه در `.env.example` را در بخش Secrets/Environment میزبان وارد کنید؛ فایل `.env` را در ZIP یا Git قرار ندهید.
5. برای Google یک OAuth 2.0 Web Client ID بسازید و در `GOOGLE_CLIENT_ID` قرار دهید.
6. برای چت، `AI_API_BASE_URL`، `AI_API_KEY` و `AI_MODEL` را تنظیم کنید.
7. برای تصویر، `IMAGE_MODEL` را به مدل تصویری فعال همان ارائه‌دهنده تنظیم کنید.
8. برای جست‌وجو، `SEARCH_API_KEY` را از Tavily تنظیم کنید.
9. میزبان باید HTTPS داشته باشد و `DATA_DIR` باید به فضای ذخیره‌سازی پایدار متصل شود.

## پیکربندی Android بدون قراردادن کلید در APK
هنگام Build می‌توان مقادیر عمومی اتصال را از Gradle دریافت کرد:

```bash
gradle :app:assembleDebug \
  -PBACKEND_BASE_URL=https://YOUR_BACKEND_HOST \
  -PGOOGLE_SERVER_CLIENT_ID=YOUR_WEB_CLIENT_ID.apps.googleusercontent.com
```

این دو مقدار شناسه/نشانی عمومی‌اند؛ کلید خصوصی سرویس هوش مصنوعی، کلید Tavily و راز JWT فقط باید روی سرور باشند.

## APIهای محافظت‌شده با Bearer Session
- `GET /api/quota`
- `GET /api/chats`
- `POST /api/chats` با `{ "title": "..." }`
- `PATCH /api/chats/:id` با `{ "is_pinned": true }`
- `GET /api/chats/:id/messages`
- `POST /api/chat/message` با `{ "chat_id": "...", "text": "..." }`
- `POST /api/tools/image/generate` با `{ "prompt": "...", "size": "1024x1024" }`
- `POST /api/tools/web-search` با `{ "query": "..." }`

## سهمیه نمونه
- چت: ۵۰ پیام در روز
- تصویر: ۳ تصویر در روز
- جست‌وجو: ۲۰ جست‌وجو در روز

مقادیر با `FREE_CHAT_DAILY_LIMIT`، `FREE_IMAGE_DAILY_LIMIT` و `FREE_SEARCH_DAILY_LIMIT` قابل تغییرند. قبل از انتشار عمومی، سقف‌ها را با توجه به هزینه واقعی سرویس‌ها تنظیم کنید.

## محدودیت‌های انتشار
ذخیره‌سازی فعلی JSON روی دیسک پایدار برای نمونه اولیه است؛ برای مقیاس واقعی به PostgreSQL نیاز است. قبل از انتشار عمومی باید تست امنیتی، پشتیبان‌گیری، سیاست حریم خصوصی، کنترل هزینه و تست دستگاه واقعی انجام شود.
