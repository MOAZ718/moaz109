# Telegram Bot Proxy (واجهة + خادم)

مشروع بسيط لواجهة HTML/CSS متصلة بخادم Node.js يرسل رسائل إلى بوت تيليجرام عبر Bot Token مخفي في متغيرات البيئة.

## ملاحظات أمان مهمة
- لا تضع `BOT_TOKEN` في ملفات الواجهة أو ترفعه إلى GitHub.
- ضع `BOT_TOKEN` في ملف `.env` محلي أو كـ Environment Variable في خدمة الاستضافة.
- لا تشارك توكن البوت علناً.

## تشغيل محلياً (خطوات)
1. أنشئ نسخة من المشروع محلياً وأضف ملف `.env` مستنداً إلى `.env.example`:
   ```
   cp .env.example .env
   # ثم عدّل .env وضع BOT_TOKEN الحقيقي
   ```
2. ثبّت الحزم:
   ```
   npm install
   ```
3. شغّل التطبيق:
   ```
   npm start
   ```
4. افتح المتصفح إلى:
   ```
   http://localhost:3000
   ```

واجهة index.html تستخدم endpoint `/send` لإرسال الرسائل — لذلك واجهتك والخادم يعملان بنفس الدومين عند التشغيل المحلي.

## رفع إلى GitHub
1. أنشئ مستودع على GitHub.
2. أضف الملفات، تأكد أن `.env` في `.gitignore`.
3. ادفع التغييرات:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git branch -M main
   git push -u origin main
   ```

## نشر الخادم (اقتراحات)
الخادم يحتاج إلى متغير بيئة BOT_TOKEN — خدمات سهلة الاستخدام وتدعم GitHub deploy:
- Render (https://render.com)
- Railway (https://railway.app)
- Vercel (serverless functions) — تحتاج تعديل بسيط
- Fly.io أو DigitalOcean App Platform

مثال سريع على Render:
1. اربط حساب GitHub مع Render.
2. اختر المستودع وانشئ خدمة Web Service.
3. في إعدادات الخدمة أضف متغير البيئة:
   - Key: `BOT_TOKEN`
   - Value: `<توكن_البوت>`
4. اضبط الأمر `Start Command` إلى:
   ```
   npm start
   ```
5. Deploy وستحصل على URL عام. إذا كانت الواجهة مستضافة على نفس الخدمة فستعمل fetch('/send') تلقائياً. إذا كانت الواجهة على GitHub Pages غيّر `API_BASE` في `index.html` إلى `https://your-server-url`.

## كيف تحصل على chat_id
- أرسل رسالة للبوت ثم استعلم عن التحديثات:
  ```
  curl -s "https://api.telegram.org/bot<TOCKEN>/getUpdates" | jq
  ```
- أو اطلب من المستخدم استخدام بوتات مثل @userinfobot لمعرفة user id.
- أو اجعل المستخدم يرسل /start ثم اقرأ chat.id من getUpdates.

## توسيع الميزات
إذا أردت أضيف:
- رفع صور (sendPhoto) أو ملفات (sendDocument).
- تحويل endpoint إلى serverless function (Vercel).
- حماية إضافية مثل API key بسيط للواجهة.
أخبرني أي إضافة تريد وسأجهزها.
