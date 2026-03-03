# إعداد إرسال البريد الإلكتروني 📧

## خطوات إعداد EmailJS:

### 1️⃣ إنشاء حساب على EmailJS
- اذهب إلى: https://www.emailjs.com
- اضغط "Sign Up" وأنشئ حسابك مجاناً
- تحقق من بريدك الإلكتروني

### 2️⃣ الحصول على Public Key
1. بعد تسجيل الدخول، اذهب إلى: https://dashboard.emailjs.com/account
2. انسخ **Public Key**
3. ابحث عن السطر في `index.html`:
   ```javascript
   publicKey: 'YOUR_PUBLIC_KEY'
   ```
4. استبدل `YOUR_PUBLIC_KEY` بمفتاحك

### 3️⃣ إضافة خدمة البريد (Email Service)
1. اذهب إلى: https://dashboard.emailjs.com/services
2. اضغط "Create New Service"
3. اختر Gmail أو أي خدمة أخرى
4. انسخ **Service ID** (سيكون مثل: `service_xxxxx`)
5. ابحث عن السطر:
   ```javascript
   emailjs.send('service_scribt', 'template_verification', ...)
   ```
6. استبدل `service_scribt` بـ Service ID الخاص بك

### 4️⃣ إنشاء Email Template
1. اذهب إلى: https://dashboard.emailjs.com/templates
2. اضغط "Create New Template"
3. استخدم هذه المتغيرات:
   - `{{to_email}}` - بريد المستقبل
   - `{{verification_code}}` - الرمز
   - `{{user_email}}` - بريد المستخدم

4. نموذج قالب HTML:
```html
<h2>Email Verification</h2>
<p>Your verification code is:</p>
<h1 style="font-size: 32px; letter-spacing: 5px;">{{verification_code}}</h1>
<p><strong>⚠️ Security Warning:</strong></p>
<ul>
  <li>Do NOT share this code with anyone</li>
  <li>This code will expire in 10 minutes</li>
  <li>This is a one-time use code</li>
</ul>
```

5. انسخ **Template ID** (سيكون مثل: `template_xxxxx`)
6. ابحث عن السطر:
   ```javascript
   emailjs.send('service_scribt', 'template_verification', ...)
   ```
7. استبدل `template_verification` بـ Template ID الخاص بك

### 5️⃣ تحديث الملف
في `index.html` ابحث عن:
```javascript
emailjs.init({
    publicKey: 'YOUR_PUBLIC_KEY'
});
```

واستبدلها بـ:
```javascript
emailjs.init({
    publicKey: 'pk_live_xxxxxx' // ضع Public Key هنا
});
```

و:
```javascript
emailjs.send('service_scribt', 'template_verification', ...)
```

بـ:
```javascript
emailjs.send('service_abc123', 'template_xyz789', ...)
```

### ✓ تم! الآن سيتم إرسال رسائل البريد الإلكتروني الفعلية ✉️

---

## الخيار البديل: استخدام Gmail SMTP
بدلاً من EmailJS، يمكنك إضافة backend صغير (Node.js) الذي يرسل البريد عبر Gmail.

تواصل إذا احتجت مساعدة في الإعداد! 🚀
