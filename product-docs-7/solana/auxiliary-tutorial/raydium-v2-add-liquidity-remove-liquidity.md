---
description: "شرح مساعد لإنشاء السيولة وسحبها في واجهة Raydium القديمة (V2 / AMM)؛ ويُفضّل استخدام CreatePool من GTokenTool أولًا."
---

# Raydium V2: إنشاء السيولة وسحبها

توضح هذه الصفحة المسار التقريبي لإضافة مجمع وسحبه في **واجهة السيولة القديمة الرسمية من Raydium** (وتُعرف غالبًا بـ V2 / AMM القياسي، وتعتمد على سوق OpenBook). وإن كنت تستخدم GTokenTool أساسًا فالأفضل الذهاب مباشرة إلى صفحة إنشاء المجمع في المنصة، والرسوم والخطوات حسب الموقع الحالي.

## قبل أن تبدأ

1. محفظة Solana مثل Phantom على الشبكة الرئيسية.
2. تحتاج العملة المستهدفة عادة إلى **التخلي عن صلاحية التجميد** أولًا (وإلا فقد يظهر خطأ `freeze authority enabled` عند إنشاء المجمع رسميًا). ويمكن ذلك من [إدارة العملات](https://sol.gtokentool.com/zh-CN/Token/management).
3. إن سلكت مسار V2 القديم الرسمي فستحتاج عادة إلى **OpenBook Market ID** مسبقًا. وعلى GTokenTool يُفضّل استخدام [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) واختيار **AMM V4** (فالمسار ينشئ السوق تلقائيًا، دون الحاجة إلى صفحة منفصلة لـ«إنشاء/الاستعلام عن معرّف السوق»).
4. احتفظ برسوم إنشاء المجمع الرسمية وإيجار السوق ورسوم الشبكة (وتتغير القيم بحسب إعدادات Raydium/OpenBook، والمرجع ما تعرضه كل صفحة).

## الخطوات

### الخيار الموصى به: إنشاء المجمع في GTokenTool من مكان واحد

افتح [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) واختر **AMM V4** (أو CPMM وغيرها)، واتبع الدرس المقابل في [إدارة السيولة](../liquidity-management/). ورسوم خدمة المنصة **0.08 SOL لكل مجمع**.

### إضافة مجمع في واجهة V2 الرسمية (مساعد)

1. بعد تجهيز Market ID افتح صفحات السيولة في Raydium (قد يتغير النطاق الرسمي والمدخل، فاعتمد تنقّل [raydium.io](https://raydium.io) الحالي؛ وتذكر الوثائق القديمة `v2.raydium.io/pools`). وإن لم تحفظ Market ID في الوقت المناسب فيمكنك البحث عن تجزئة الإنشاء في مستكشف Solana والعثور عليه في تفاصيل المعاملة:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. اربط المحفظة ← أنشئ المجمع ← أدخل معرّف سوق OpenBook.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. اضبط كميات الجانبين ووقت الافتتاح ← أكّد التهيئة. وتحتاج عادة إلى الموافقة على **عدة معاملات** في المحفظة؛ وتخطي توقيع واحد يؤدي إلى الفشل.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. احفظ معرّف AMM/المجمع. وقبل وصول وقت الافتتاح قد لا يظهر المركز في الواجهة.

### سحب السيولة في الواجهة الرسمية

1. اعثر على مركزك في «السيولة / Portfolio» في Raydium.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. اختر السحب وأدخل كمية LP أو النسبة (MAX للسحب الكامل) ← أكّد في المحفظة.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

ويمكنك أيضًا استخدام [سحب السيولة](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) من GTokenTool (رسوم الخدمة **0.005 SOL**).

## النتيجة والتنبيهات

* تعثّر الواجهة الرسمية أحيانًا أمر شائع؛ وإذا طال عدم الاستجابة يمكنك التحديث أو تغيير العقدة أو استخدام GTokenTool.
* الطريقة الشائعة لـ«قفل المجمع» على Solana هي [حرق LP](../liquidity-management/burn-liquidity.md) أو [إنشاء قفل](../lock/create-lock.md)، لا منصات القفل المركزية.

## الأسئلة الشائعة

### س: تظهر رسالة base token freeze authority enabled؟

**ج:** تخلَّ عن صلاحية التجميد أولًا ثم أنشئ المجمع.

### س: تظهر رسالة base lot size is zero؟

**ج:** رصيد الجانب التسعيري غير كافٍ أو الكمية منخفضة جدًا؛ فزد كمية عملة التسعير.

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
