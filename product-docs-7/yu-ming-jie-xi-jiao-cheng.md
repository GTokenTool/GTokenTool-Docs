---
description: "شراء نطاق من GoDaddy وتوجيهه إلى موقع IDO."
---

# درس توجيه النطاق

ينقسم هذا الدرس إلى جزأين: شراء نطاق من GoDaddy، ثم توجيهه إلى موقع IDO من GTokenTool، وأخيرًا ربط النطاق في لوحة تحكم IDO.

## قبل أن تبدأ

1. حساب على GoDaddy ووسيلة دفع صالحة.
2. مشروع IDO مُنشأ بالفعل (وتستطيع فتح «إعدادات النطاق» في لوحة التحكم).
3. النطاق المطلوب، مثل `اسمعلامتك.com`.

## أولًا: شراء نطاق من GoDaddy

### 1. افتح موقع GoDaddy وسجّل حسابًا

[اضغط للدخول إلى موقع GoDaddy](https://www.godaddy.com/)

### 2. انزل إلى أسفل الصفحة واختر وسيلة الدفع

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>اختيار وسيلة الدفع</p></figcaption></figure>

### 3. اختر النطاق المطلوب وأضفه إلى السلة

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>اختيار النطاق</p></figcaption></figure>

### 4. اضغط متابعة للانتقال إلى السلة

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>الدخول إلى السلة</p></figcaption></figure>

### 5. اضغط «أنا جاهز للدفع»

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>الاستعداد للدفع</p></figcaption></figure>

### 6. أكمل الدفع

أكمل الدفع حسب ما تطلبه الصفحة، ويظهر النطاق في «منتجاتي».

## ثانيًا: توجيه النطاق إلى موقع IDO

### 1. افتح صفحة «منتجاتي»

[اضغط للدخول إلى صفحة منتجاتي](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>منتجاتي</p></figcaption></figure>

### 2. اختر النطاق الذي اشتريته للتو واضغط DNS

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>الدخول إلى إعدادات DNS</p></figcaption></figure>

### 3. اضغط «إضافة سجل جديد»

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>إضافة سجل جديد</p></figcaption></figure>

### 4. أدخل بيانات السجل كما في الصورة واضغط حفظ

* النوع: `CNAME`
* الاسم: `ido`
* القيمة: `dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>إدخال سجل CNAME</p></figcaption></figure>

### 5. اربط النطاق في لوحة تحكم IDO

افتح «إعدادات النطاق» في لوحة تحكم IDO، وأدخل `ido.نطاقك` (مثل `ido.example.com`)، واضغط تأكيد.

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>ربط النطاق من لوحة التحكم</p></figcaption></figure>

### 6. انتظر تفعيل التوجيه

قد يحتاج النطاق الجديد نحو ساعة ليتفعّل، والعادة 10 دقائق تقريبًا. وبعد التفعيل يُفتح موقع IDO على `ido.نطاقك`.

## النتيجة والتنبيهات

* نوع سجل التوجيه `CNAME`، ولا تجعله سجل A؛ والقيمة ثابتة `dns.gtokentool.com`.
* اسم السجل `ido` فقط دون لاحقة النطاق؛ أما في لوحة التحكم فتربط العنوان الكامل `ido.نطاقك`.
* توجيه النطاق الجديد يحتاج وقتًا، من 10 دقائق إلى ساعة، وهذا طبيعي؛ فلا تعد السجل مرارًا إن لم يفتح خلال هذه المدة.
* إذا لم يفتح بعد أكثر من ساعة، تحقق أولًا من حفظ CNAME بنجاح، ثم أبلغ في مجموعة Telegram الرسمية.

## الأسئلة الشائعة

### س: كم يستغرق تفعيل توجيه النطاق؟

**ج:** عادة نحو 10 دقائق، وقد يحتاج النطاق الجديد ساعة كحد أقصى.

### س: ما القيمة التي أكتبها في CNAME؟

**ج:** القيمة ثابتة `dns.gtokentool.com`؛ واسم السجل `ido`.

### س: لماذا لا يُفتح الموقع بعد الربط؟

**ج:** انتظر تفعيل DNS أولًا، ثم تأكد من أنك ربطت `ido.نطاقك` في لوحة التحكم، وأن سجل CNAME غير مغطى بسجل آخر.

## تواصل مع GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **مجتمع Telegram**: [انضم إلى المجموعة الرسمية](https://t.me/gtokentool)
* **Twitter (X)**: [تابعنا لآخر المستجدات](https://x.com/gtokentool)
* **الوثائق الرسمية**: [اطلع على وثائق GitBook](https://docs.gtokentool.com/)
* **الكود المفتوح**: [زر مستودع GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **فيديوهات تعليمية**: [اشترك في قناة YouTube](https://www.youtube.com/@GTokenTool)

> **تنبيه المخاطر وإخلاء المسؤولية**
>
> تحتفظ GTokenTool بحق تعديل هذا الإعلان أو تغييره أو إلغائه في أي وقت ولأي سبب، دون إشعار مسبق.
>
> المعلومات أعلاه للاطلاع فقط؛ ولا توصي GTokenTool بأي أصل رقمي أو منتج أو نشاط على هذه المنصة ولا تضمنه. أسعار الأصول الرقمية شديدة التقلب، ويحمل الاستثمار والتداول مخاطر كبيرة. **استثمر بحذر.**
