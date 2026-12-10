# جاسوس مخفی - نسخه Cloudflare

این نسخه برای Cloudflare Workers + Durable Objects + Workers Static Assets آماده شده است.

## انتشار از طریق داشبورد
1. ZIP را Extract کنید.
2. محتویات داخل ZIP را در ریشه یک GitHub repository جدید آپلود کنید؛ پوشه‌های `public` و `src` و فایل‌های `package.json` و `wrangler.toml` باید در ریشه باشند.
3. در Cloudflare بروید به Compute → Workers & Pages → Create application → Import a repository.
4. GitHub را متصل کنید و مخزن را انتخاب کنید.
5. اگر تنظیمات Build خواست: Build command را `npm install` و Deploy command را `npx wrangler deploy` بگذارید؛ Root directory خالی باشد.
6. Save and Deploy را بزنید و آدرس `workers.dev` را باز کنید.

## نکته
پلن رایگان محدودیت مصرف دارد. این نسخه آزمایشی است؛ اتاق‌ها و وضعیت بازی در حافظه Durable Object هستند و با خالی شدن اتاق از بین می‌روند. برای استفاده جدی‌تر باید ذخیره‌سازی پایدار و تست بیشتر اضافه شود.
