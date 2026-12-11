---
description: "إضافة السيولة أو سحبها على SushiSwap: اختيار الزوج والرسوم والموافقة ثم سحب السيولة."
---

# SushiSwap: إضافة/سحب السيولة

SushiSwap منصة لامركزية تعمل بآلية صانع السوق الآلي (AMM)، وتضع إضافة السيولة وسحبها في مدخل واحد باسم المجمعات. يتبع هذا الدرس المسار الكامل لمركز بأسلوب V2.

## قبل أن تبدأ

1. محفظة EVM ([درس تثبيت MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. العملة الأصلية للشبكة في المحفظة لدفع الغاز، مع العملتين اللتين ستضيفهما.
3. تحديد الشبكة وزوج التداول. SushiSwap منشور على عدة سلاسل، واختيار شبكة خاطئة يعني عدم العثور على المجمع.
4. عنوان عقد العملة وعملة المجمع الأساسية، لتجنب عملة مقلدة بنفس الاسم.

## الخطوات

### 1. افتح المجمعات واربط المحفظة

ادخل إلى [https://www.sushi.com/pools](https://www.sushi.com/pools)، واضغط `Create Position`، ثم اربط المحفظة.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>فتح مجمعات SushiSwap</p></figcaption></figure>

### 2. اختر الشبكة والزوج

تأكد من صحة الشبكة أعلى اليمين، ثم اختر العملتين اللتين ستضيف السيولة بهما.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>اختيار الشبكة والزوج</p></figcaption></figure>

### 3. اختر الرسوم ونطاق السعر

اختر فئة الرسوم حسب نوع الأصل، واضبط نطاق السعر.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>اختيار الرسوم والنطاق</p></figcaption></figure>

### 4. أدخل كمية السيولة ووافق

املأ كمية كل من العملتين، وأكمل الموافقة كما تطلب الصفحة.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>إدخال الكمية والموافقة</p></figcaption></figure>

### 5. راجع وأكّد

اضغط `Preview` لعرض التفاصيل.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>معاينة</p></figcaption></figure>

بعد المراجعة اضغط `Add Liquidity` وأكّد المعاملة في المحفظة. عند الانتهاء تصل رموز LP إلى محفظتك.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>إضافة السيولة</p></figcaption></figure>

### 6. سحب السيولة

اضغط `Pools` ← `My Positions`، ثم اعثر على المركز وافتحه.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>مراكزي</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>تفاصيل المركز</p></figcaption></figure>

اضغط `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>تقليل السيولة</p></figcaption></figure>

املأ الكمية المراد سحبها، واضغط `Remove`، وأكّد في المحفظة.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>تأكيد السحب</p></figcaption></figure>

## النتيجة والتنبيهات

* بعد نجاح الإضافة تحصل على رموز LP وتكسب نصيبك من رسوم الزوج حسب حصتك.
* يمكنك سحب حصتك أنت فقط، ولا تستطيع سحب سيولة الآخرين.
* أول إضافة أو سحب يحتاج عادة إلى موافقة، وبعدها لا تحتاج إلى تكرارها غالبًا.
* العملات ذات ضريبة التحويل أو الأرباح أو الاستدعاء المرتد تُضاف بطريقة V2، لا بمركز نطاقي في V3.
* كل خطوة تتطلب غازًا؛ تحقق من الشبكة وعنوان العقد قبل الإرسال.

## الأسئلة الشائعة

### س: ما السلاسل التي يدعمها SushiSwap؟

**ج:** SushiSwap منشور على عدة سلاسل EVM. قبل إضافة السيولة تأكد أن الشبكة أعلى اليمين مطابقة للشبكة التي تقع عليها العملة.

### س: هل تعود الكمية المسحوبة كما كانت عند الإيداع؟

**ج:** لا. تستعيد العملتين بالنسب الحالية، وتتغير الكمية مع السعر وأرباح الرسوم، وقد تتعرض للخسارة غير الدائمة.

### س: هل يمكن السحب في أي وقت بعد الإضافة؟

**ج:** نعم، سحب السيولة لا يحمل رسوم منصة، وتدفع الغاز فقط.

### س: لماذا لا أجد مركزي؟

**ج:** تأكد أولًا من عنوان المحفظة والشبكة وصفحة المجمعات؛ فتبديل الشبكة أو المحفظة يخفي المركز.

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
