---
description: خطوات كاملة لإضافة السيولة وتوليد LP Token لعملات TON على STON.fi.
---

# إنشاء عملة سيولة على STON.fi

STON.fi من أكبر منصات التداول اللامركزية القائمة على AMM في TON، وتدعم إنشاء المجمعات وإضافة السيولة وسحبها باستخدام TON وأي عملة Jetton. بعد إضافة السيولة تحصل على LP Token يمثل حصتك في المجمع؛ وتظهر رسوم التداول في قيمة LP Token نفسها.

يشرح هذا الدرس بالترتيب «ربط المحفظة ← اختيار العملة ← إدخال الكمية ← التأكيد» العملية الكاملة لإضافة السيولة وتوليد LP Token في STON.fi.

## قبل أن تبدأ

1. محفظة TON: Tonkeeper ([درس التثبيت](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)) أو OpenMask أو MyTonWallet.
2. TON على الشبكة الرئيسية لدفع الغاز، ويُفضّل تجهيز 5–10 TON على الأقل.
3. زوج العملات الذي تخطط لتقديم سيولة له، بقيمة متقاربة للجهتين.
4. تحقق من عنوان عقد العملة والكمية؛ فإنشاء المجمع مع الغاز يحتاج عادةً نحو 1.7 TON إضافية، ويجب أن يكون في المحفظة 2.7 TON على الأقل لبدء المعاملة.
5. تنبيه أمني: نزّل المحفظة من المصادر الرسمية، واختبر بمبلغ صغير قبل المبالغ الكبيرة؛ واحفظ العبارة الاستردادية دون إنترنت.

## الخطوات

### 1. اربط المحفظة

افتح موقع STON.fi: [https://app.ston.fi/pools](https://app.ston.fi/pools) ، واضغط `Connect Wallet` أعلى اليمين لربط المحفظة.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

تظهر قائمة بالمحافظ للاختيار، فاختر محفظة Tonkeeper، ثم تظهر إضافة المحفظة واضغط ربط المحفظة.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. أنشئ السيولة

اضغط `Add liquidity` في الصفحة واختر العملة التي تريد إضافتها إلى المجمع.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

أدخل عنوان عقد العملة وحدد كمية العملة التي تريد إضافتها.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. أكد المعاملة

بعد التأكد من صحة البيانات اضغط `Confirm`، فتظهر المحفظة وأكد فيها.

## النتيجة والتنبيهات

* بعد التأكيد في المحفظة، ظهور LP Token المقابل في صفحة المجمع يعني نجاح إضافة السيولة.
* إنشاء المجمع مع الغاز يحتاج عادةً نحو 1.7 TON إضافية؛ ويجب أن يكون في المحفظة 2.7 TON على الأقل لبدء المعاملة.
* تتغير قيمة LP Token مع تغير نسبة الأصول في المجمع، وهذا طبيعي في مجمعات AMM ويشمل الخسارة غير الدائمة؛ وتظهر عائدات الرسوم في نمو قيمة LP Token ولا تعرضها STON.fi منفصلة.
* إن لم ترغب في العمل مباشرة في STON.fi، يوفر موقع GTokenTool لـ TON أدوات سيولة أيضًا، برسوم خدمة 2 TON لكل عملية مع دفع غاز السلسلة منفصلًا: [إنشاء السيولة](https://ton.gtokentool.com/fluidity/create) · [إضافة السيولة](https://ton.gtokentool.com/fluidity/add) · [سحب السيولة](https://ton.gtokentool.com/fluidity/remove) · [حرق السيولة](https://ton.gtokentool.com/fluidity/burn)

## الأسئلة الشائعة

### س: لا تظهر صورة للعملة على STON، ماذا أفعل؟

**ج:** يجب تقديم طلب إلى STON وأن تتجاوز السيولة في المجمع 10 آلاف دولار لتُدرج العملة في القائمة الافتراضية وتحصل على صورة. رابط الطلب: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### س: تظهر رسالة أن الرصيد غير كافٍ عند إنشاء السيولة؟

**ج:** إنشاء المجمع في STON مع الغاز يحتاج نحو 1.7 TON إضافية، ويجب أن يكون في المحفظة 2.7 TON على الأقل لبدء المعاملة.

### س: هل التداول على STON يتطلب دفع رسوم؟

**ج:** كل معاملة تتطلب رسومًا 0.3%، منها 0.2% تزيد حجم المجمع وتُدفع لمزودي السيولة، و0.1% لبروتوكول STON.fi.

### س: لماذا تتغير قيمة LP Token لدي؟

**ج:** هذا طبيعي في مجمعات AMM؛ تتغير القيمة مع نسبة الأصول في المجمع، بما يشمل الخسارة غير الدائمة.

### س: لماذا لا أرى عوائد بعد إضافة السيولة؟

**ج:** تظهر العوائد في نمو قيمة LP Token نفسه، ولا تعرض STON.fi عوائد الرسوم منفصلة.

### س: ما الحد الأدنى لإضافة السيولة؟

**ج:** لا يوجد حد أدنى نظريًا، لكن نسبة رسوم الغاز تصبح مرتفعة وغير مجدية، لذا يُنصح بقيمة 10 TON على الأقل.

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
