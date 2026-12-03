# وضعیت استقرار Supabase — HOSSEIN AI 0.6.7

پروژه Supabase: `thzncajninazarxmlvwx`
تابع: `hossein-ai-api`
نسخه زنده در ۳ دسامبر ۲۰۲۶: **50 — ACTIVE**.

تابع خودش Bearer token را برای endpointهای کاربری اعتبارسنجی می‌کند؛ درخواست بدون توکن به `/api/me` با 401 رد شد.

قابلیت‌های مستقر و قابل مشاهده در سورس نسخه 50 شامل Groq chat، Groq image analysis، web search، Cloudflare image generation، Storage خصوصی، تاریخچه گفتگو، سهمیه‌ها، Google ID token auth با nonce و `/api/auth/refresh` است.

`/health` دیتابیس سالم و provider flags فعال را گزارش کرد؛ این پاسخ اعتبار واقعی API keys یا موفقیت تراکنش‌های مدل را ثابت نمی‌کند. چت واقعی، Vision، Cloudflare و جست‌وجو باید پس از ورود کاربر و با Session معتبر end-to-end تست شوند.

سهمیه‌های فعال: chat 250/day، search 25/day، image 7/day، file 30/day، tts 40/day، stt 20/day، video 0/day.

برای جزئیات فنی و متغیرهای محیطی به `supabase/DEPLOYED_EDGE_FUNCTION_FA.md` و `SUPABASE_GROQ_SETUP_FA.md` مراجعه کن.
