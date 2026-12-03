# اتصال Groq و Cloudflare به HOSSEIN AI — وضعیت ۳ دسامبر ۲۰۲۶

## تنظیمات بک‌اند

تابع فعال Supabase: `hossein-ai-api`، نسخه **50**، وضعیت `ACTIVE`.

متغیرهای مورد استفاده:

| نام متغیر | کاربرد |
|---|---|
| `GROQ_API_KEY` | چت و تحلیل تصویر |
| `AI_PROVIDER` | انتخاب `groq` |
| `GROQ_MODEL` | پیش‌فرض `openai/gpt-oss-20b` |
| `VISION_PROVIDER` | انتخاب `groq` |
| `GROQ_VISION_MODEL` | پیش‌فرض `qwen/qwen3.8-27b` |
| `CLOUDFLARE_API_TOKEN` | تولید تصویر |
| `CLOUDFLARE_ACCOUNT_ID` | شناسه حساب Cloudflare |
| `CLOUDFLARE_IMAGE_MODEL` | اختیاری؛ پیش‌فرض `@cf/black-forest-labs/flux-1-schnell` |

این متغیرها را فقط در Supabase → Edge Functions → Secrets تنظیم کن. کلیدها را در چت یا فایل ZIP نفرست.

## آنچه واقعاً بررسی شده

- endpoint عمومی `/health` در ۳ دسامبر پاسخ `ok:true` و `database:"ok"` داد.
- provider flags مربوط به Groq chat، image analysis، search و Cloudflare image برابر true بودند. این فقط وجود تنظیمات لازم را نشان می‌دهد و اعتبار کلیدها را اثبات نمی‌کند.
- درخواست ناشناس به `/api/me` با HTTP 401 رد شد.
- اجرای واقعی چت Groq، تحلیل تصویر و تولید تصویر با Session معتبر در این نوبت انجام نشد؛ برای این تست‌ها Session کاربر معتبر لازم است.

## هشدار هزینه و مدل

سهمیه داخلی اپ، سهمیه سرویس‌دهنده را کنترل نمی‌کند. قبل از انتشار عمومی، سقف و هزینه واقعی هر دو حساب Groq و Cloudflare را در داشبورد همان سرویس بررسی کن. رایگان یا نامحدود بودن API را فرض نکن. اگر مدل Vision انتخابی در وضعیت Preview باشد، برای انتشار عمومی باید مدل پایدار و قابل‌دسترسی حساب انتخاب شود.

## تست end-to-end موردنیاز

پس از فعال‌سازی Google Provider و تکمیل OAuth:
1. ورود واقعی گوگل و دریافت Session را آزمایش کن.
2. یک پیام متنی کوتاه ارسال کن و پاسخ Groq را بررسی کن.
3. یک تصویر JPG/PNG/WEBP آپلود و تحلیل آن را بررسی کن.
4. یک تصویر بساز و ذخیره‌شدن آن در Storage و تاریخچه را بررسی کن.
5. یک جست‌وجوی وب انجام بده و منابع خروجی را بررسی کن.
