---
description: "درس مساعد لإنشاء سيولة DLMM / DAMM في واجهة Meteora الرسمية أو عبر GTokenTool وسحبها."
---

# Meteora swap: إضافة مجمع وسحبه

توفّر Meteora بنية تحتية للسيولة على Solana (بما في ذلك المجمعات الديناميكية وDLMM وغيرها). وبعد إنشاء المجمع قد توجَّه المعاملات إلى عملتك عبر مجمّعات مثل Jupiter (ويتوقف الظهور على قواعد Jupiter وجودة المجمع).

## قبل أن تبدأ

1. محفظة Solana مع كمية كافية من العملة المستهدفة وعملة التسعير (SOL/USDC وغيرها).
2. إن أردت أن يكون إدراجك في المجمّعات أسهل فيجب تحقيق متطلبات الجهة في حجم السيولة وغيرها (والمرجع وثائق Jupiter).
3. ويمكنك ببساطة استخدام CreatePool من GTokenTool واختيار **DLMM** أو **DAMM V2**.

## الخطوات

### الموصى به: GTokenTool

افتح [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)، واختر **DLMM** أو **DAMM V2**، واملأ البيانات حسب الدرس المقابل. ورسوم المنصة **0.08 SOL لكل مجمع**.

### الواجهة الرسمية (مساعد)

1. افتح تطبيق Meteora: [https://app.meteora.ag](https://app.meteora.ag) (ومداخل أنواع المجمعات حسب تنقّل الموقع). واعثر على Create Pool / إنشاء مجمع:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. اختر Create Pool / إنشاء مجمع، ثم اختر نوع المجمع بحسب المشروع (مجمع متقلب / مجمع مستقر وغيرها؛ وبعض خيارات الميم قد تقفل السيولة نهائيًا، فاقرأ الشرح بدقة).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. اختر Base (عملتك) وQuote (SOL/USDC وغيرها)، وأدخل الكميات الابتدائية لتحديد السعر.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. بعد التأكيد في المحفظة انتقل إلى صفحة المجمع، ويمكنك الإدارة بـ Deposit / Withdraw / Swap.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### سحب المجمع

في صفحة المجمع الرسمية اختر **Withdraw**، أو استخدم [سحب السيولة](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) من GTokenTool (ويجب اختيار نوع المجمع الصحيح مثل DAMM V2).

## الأسئلة الشائعة

### س: هل يجب بلوغ 500 دولار من السيولة؟

**ج:** كان ذلك عتبة خبرة في وثائق قديمة بشأن «سهولة الإدراج في Jupiter»، وليس شرطًا صارمًا على السلسلة لإنشاء المجمع؛ والمرجع متطلبات Jupiter الحالية للإدراج/التوجيه.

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
