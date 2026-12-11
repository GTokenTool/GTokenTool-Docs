---
description: "إنشاء مجمع سيولة Cetus على سلسلة Sui: إنشاء مجمع CLMM وإضافة السيولة الأولية."
---

# إنشاء مجمع سيولة وإضافة السيولة على Cetus في سلسلة Sui

Cetus من أكبر منصات التداول اللامركزية (DEX) في منظومة Sui، وتعتمد آلية قريبة من Uniswap V3، وبروتوكولها الأساسي هو CLMM (صانع سوق بالسيولة المركزة). يعرض هذا المقال العملية الكاملة لإنشاء مجمع سيولة على Cetus وإدخال السيولة الأولية فيه.

تنبيه: لا يمكن لـ Cetus إنشاء مجمعات AMM، بل مجمعات CLMM فقط.

## فيديو تعليمي

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## قبل أن تبدأ

1. تثبيت محفظة Sui Wallet (واسمها الآن Slush) وإكمال النسخ الاحتياطي: [درس تثبيت واستخدام محفظة Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. تجهيز رصيد SUI كافٍ في المحفظة لدفع الغاز.
3. تجهيز العملتين اللتين ستشكلان الزوج، والتأكد من كفاية الرصيد لإدخال السيولة الأولية.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## الخطوات

### 1. اربط المحفظة

افتح موقع Cetus الرسمي: [https://app.cetus.zone/](https://app.cetus.zone/)، واضغط زر «ربط المحفظة» أعلى اليمين.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

اختر تطبيق المحفظة الذي تستخدمه:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

بعد نجاح الربط يظهر عنوان المحفظة أعلى اليمين. اضغط **Earn** ← **Pools** أعلى اليسار، أو افتح مباشرة [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. انتقل إلى صفحة إنشاء المجمع

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. اختر زوج العملات

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

لتعديل الزوج: اضغط العملة التي تريد تغييرها لاختيار عملة أخرى، ويمكن البحث بإدخال عنوان العملة؛ والمثال يختار SUI وGToken (عملة مُصدرة خاصة).

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

بعد الاختيار اضغط continue للانتقال إلى الخطوة التالية:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. حدد مبلغ الإيداع وأدخل العملات في المجمع

حدد مبلغ الإيداع، وستُدخل هذه الكمية في المجمع عند اكتمال الإنشاء:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

اضغط إنشاء:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

راجع معلومات المجمع التي حددتها للتو، وبعد التأكد اضغط الزر:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

بعد الضغط تظهر نافذة تأكيد المعاملة في المحفظة:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

وبعد تأكيد المعاملة يكتمل إنشاء المجمع وإضافة السيولة:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. ابحث عن المجمع الجديد

عُد إلى صفحة الخطوة الأولى، وأدخل عنوان العملة واضغط «جميع المجمعات». وتحتاج واجهة Cetus عادةً إلى نحو 3 دقائق لعرض المجمع الجديد:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

ويمكنك العثور على معلومات المجمع الذي أنشأته للتو:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## النتيجة والتنبيهات

* بعد تأكيد المعاملة يُنشأ المجمع، وتُضاف السيولة عند تأكيد المعاملة.
* لا يمكن لـ Cetus إنشاء إلا مجمعات CLMM؛ وإن احتجت مجمع AMM فاستخدم منصة أخرى.
* قد يتأخر ظهور المجمع الجديد في الواجهة نحو 3 دقائق، وهذا طبيعي.
* تجري هذه العملية على منصة Cetus الخارجية، والغاز وقواعد إنشاء المجمع حسب ما تعرضه صفحات Cetus.

## الأسئلة الشائعة

### س: لماذا لا يمكن إنشاء مجمع AMM؟

**ج:** يدعم Cetus مجمعات CLMM ذات السيولة المركزة فقط، ولا يدعم مجمعات AMM التقليدية؛ وإن احتجت مجمع AMM فاستخدم منصة تدعمه.

### س: أنشأت المجمع ولا أراه في الواجهة؟

**ج:** واجهة Cetus تتأخر نحو 3 دقائق، فانتظر قليلًا ثم ابحث عن عنوان العملة مرة أخرى.

### س: هل يدخل مبلغ الإيداع المجمع فورًا؟

**ج:** نعم. عند تأكيد معاملة الإنشاء تُدخل كمية العملات المحددة في المجمع معها.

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
