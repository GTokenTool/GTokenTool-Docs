---
description: "شرح مساعد لإضافة المجمع وسحبه في واجهات Raydium الرسمية القياسية/CPMM، مع المقارنة بـ CreatePool من GTokenTool."
---

# Raydium V3: إضافة السيولة وسحبها

يشير «Raydium V3» في وثائق المجتمع غالبًا إلى مسار **المجمعات القياسية التي لا تحتاج إلى إنشاء OpenBook يدويًا وتكون رسومها أقل (CPMM وغيرها)**. أما نصوص الأزرار بالتحديد فهي حسب واجهة موقع Raydium الحالية؛ وفي GTokenTool يقابلها خيار **CPMM** (وCLMM وغيرها) في CreatePool.

## فيديو تعليمي

{% embed url="https://youtu.be/AEkgk44asBI" %}

## قبل أن تبدأ

1. محفظة Solana؛ وتُعالج صلاحيات التجميد/السك في العملة حسب متطلبات Raydium (والشائع التخلي عن التجميد).
2. احتفظ برسوم إنشاء المجمع (الشائع في CPMM الرسمي نحو **0.2 SOL**) ورسوم الشبكة؛ ويحتسب GTokenTool رسوم منصة **0.08 SOL لكل مجمع** إضافية.
3. اعرف أن بعض أدوات القنص والمراقبة من طرف ثالث لا تدعم CPMM/CLMM بشكل كامل.

## الخطوات

### الموصى به: GTokenTool

1. افتح [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. اختر **CPMM** (الضرب الثابت القياسي) أو **CLMM**.
3. أدخل زوج العملات والكميات/السعر ← وقّع. التفاصيل في [درس Raydium CPMM](../liquidity-management/raydium-cpmm-create-liquidity.md) و[درس CLMM](../liquidity-management/raydium-clmm-create-liquidity.md).

### إضافة مجمع في الواجهة الرسمية (مساعد)

1. افتح [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (أو مدخل السيولة في تنقّل الموقع)، واربط المحفظة. ويمكنك الضغط على الإعدادات أعلى اليمين لتغيير اللغة:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. اختر الإنشاء ← AMM قياسي / CPMM (وللسيولة المركّزة اختر CLMM، لكن خطواته أعقد).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. أدخل كمية العملة وكمية التسعير ووقت الافتتاح والسعر الابتدائي ← اهيّئ وأكّد في المحفظة.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

وبخصوص وقت الافتتاح، يعرض Raydium عادة المقارنة بين UTC والمنطقة الزمنية المحلية:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. احفظ بيانات المجمع من رسالة النجاح.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### سحب السيولة

* رسميًا: اعثر على المجمع القياسي في Portfolio / مراكزي واسحب حسب النسبة.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* أو استخدم [سحب السيولة](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) من GTokenTool.

وإذا حددت وقت افتتاح في المستقبل فقد لا يظهر المركز قبل الافتتاح.

## الأسئلة الشائعة

### س: ما مزايا V3/CPMM مقارنة بـ V2 القديم؟

**ج:** عادة لا تحتاج إلى إنشاء Market ID يدويًا، وكلفة إنشاء المجمع أقل، ودعم Token-2022 أسهل. أما العيب فقد لا تتوافق معه بعض سلاسل الأدوات القديمة.

### س: لم أُغلق صلاحية التجميد؟

**ج:** اذهب إلى [إدارة العملات](https://sol.gtokentool.com/zh-CN/Token/management) وتخلَّ عن التجميد ثم أعد المحاولة؛ وإن استمر الفشل فامسح ذاكرة التخزين المؤقت أو غيّر الشبكة وأعد المحاولة.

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
