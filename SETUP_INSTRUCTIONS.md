# 📧 إعداد البريد الإلكتروني - Scribt

## المعلومات الحالية ✅

```
البريد المستقبل: akas14788@gmail.com ✅
المفتاح العشوائي: pk_live_3k7h9m2n5q8x1w4b (للتطوير)
```

---

## خطوات الإعداد الفعلي 🚀

### الخطوة 1️⃣: إنشاء حساب EmailJS
1. اذهب إلى: **https://www.emailjs.com**
2. اضغط **Sign Up**
3. أنشئ حسابك مجاناً
4. تحقق من بريدك الإلكتروني

---

### الخطوة 2️⃣: الحصول على Public Key
1. بعد تسجيل الدخول، اذهب إلى: **https://dashboard.emailjs.com/account**
2. انسخ **Public Key**
3. افتح `index.html`
4. ابحث عن:
   ```javascript
   publicKey: 'pk_live_3k7h9m2n5q8x1w4b'
   ```
5. استبدله بمفتاحك الحقيقي

---

### الخطوة 3️⃣: ربط خدمة البريد (Gmail)
1. اذهب إلى: **https://dashboard.emailjs.com/services**
2. اضغط **Create New Service**
3. اختر **Gmail**
4. اتبع التعليمات لربط حسابك على Gmail
5. **انسخ Service ID** (سيكون شبيهاً بـ: `service_abc123xyz`)
6. في `index.html` ابحث عن:
   ```javascript
   emailjs.send('service_scribt', 'template_verification', ...)
   ```
7. استبدل `service_scribt` بـ **Service ID الخاص بك**

---

### الخطوة 4️⃣: إنشاء Email Template
1. اذهب إلى: **https://dashboard.emailjs.com/templates**
2. اضغط **Create New Template**
3. في **"From Email"** استخدم: `{{user_email}}`
4. في **"To Email"** استخدم: `akas14788@gmail.com`
5. في **"Subject"** استخدم:
   ```
   🔐 Verification Code: {{verification_code}}
   ```
6. في **"HTML Content"** استخدم هذا الكود:
```html
<div style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto;">
    <div style="background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1);">
        <h2 style="color: #333; margin-top: 0;">✉️ Email Verification</h2>
        <p style="color: #666; font-size: 14px;">Account: <strong>{{user_email}}</strong></p>
        
        <div style="background: #f0f0f0; padding: 20px; border-left: 4px solid #667eea; margin: 20px 0; border-radius: 4px;">
            <p style="color: #999; font-size: 12px; margin: 0 0 10px 0;">Your verification code:</p>
            <h1 style="font-size: 48px; letter-spacing: 10px; color: #667eea; margin: 0; font-family: monospace; text-align: center;">{{verification_code}}</h1>
        </div>
        
        <div style="background: #fffbea; padding: 15px; border-radius: 8px; border: 1px solid #ffc107; margin: 20px 0;">
            <strong style="color: #f57c00;">⚠️ Security Warning:</strong>
            <ul style="color: #666; font-size: 13px; margin: 10px 0 0 20px;">
                <li>🔐 Do NOT share this code with anyone</li>
                <li>⏱️ This code will expire in 10 minutes</li>
                <li>🎯 This is a one-time use code</li>
            </ul>
        </div>
        
        <p style="color: #999; font-size: 11px; border-top: 1px solid #eee; padding-top: 15px; margin-top: 20px;">
            If you didn't request this code, please ignore this email.<br>
            This is an automated message. Please do not reply.
        </p>
    </div>
</div>
```

7. انسخ **Template ID** (سيكون شبيهاً بـ: `template_xyz789`)
8. في `index.html` ابحث عن:
   ```javascript
   emailjs.send('service_scribt', 'template_verification', ...)
   ```
9. استبدل `template_verification` بـ **Template ID الخاص بك**

---

### الخطوة 5️⃣: حفظ التغييرات
تأكد من تحديث `index.html` بـ:
- **Public Key** ✅
- **Service ID** ✅
- **Template ID** ✅

---

## المتغيرات المتاحة في البريد 📋

- `{{user_email}}` - بريد المستخدم الذي يسجل
- `{{verification_code}}` - رمز التحقق (6 أرقام)
- `{{to_email}}` - البريد المستقبل (akas14788@gmail.com)

---

## اختبار 🧪

بعد الإعداد:
1. اذهب للموقع
2. اضغط **Sign Up**
3. أدخل بياناتك
4. ستصل لك رسالة بريد إلى **akas14788@gmail.com**
5. انسخ الرمز من البريد
6. أدخله في الموقع ✅

---

## ملاحظات مهمة ⚡

- البريد `akas14788@gmail.com` سيستقبل **جميع رسائل التحقق**
- تأكد من الاشتراك في EmailJS من هذا البريد أيضاً
- الرمز ينتهي بعد 10 دقائق
- كل محاولة تسجيل تحصل على رمز عشوائي جديد

---

**هل تحتاج مساعدة؟** تواصل معي! 🚀
