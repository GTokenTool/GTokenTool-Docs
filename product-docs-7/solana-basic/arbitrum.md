---
description: "إضافة سيولة على Uniswap V3 في Arbitrum: اضبط الرسوم ونطاق السعر ثم أكّد المركز."
---

# إضافة السيولة على Arbitrum

Arbitrum شبكة Layer 2 على Ethereum، ورسوم الغاز فيها أقل من الشبكة الرئيسية. Uniswap منشور على Arbitrum بنسخة V3 فقط، وهذا الدرس يضيف مركز سيولة مركّزة عبر Uniswap V3.

## قبل أن تبدأ

1. محفظة EVM ([درس تثبيت MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) مضبوطة على Arbitrum One.
2. ETH في المحفظة لتغطية الغاز على Arbitrum، مع العملتين اللتين ستضيفهما إلى المجمع.
3. تحديد زوج التداول وفئة الرسوم ونطاق السعر.
4. العملات ذات آليات الأرباح أو ضريبة التحويل لا تُضاف إلى مجمعات Uniswap V3؛ استخدم SushiSwap V2 بدلًا منها.

## الخطوات

### 1. اربط المحفظة وافتح مجمعات V3

افتح [صفحة التبديل في Uniswap](https://app.uniswap.org/swap?chain=arbitrum)، وحوّل شبكة المحفظة إلى Arbitrum، واربط المحفظة، ثم افتح صفحة مجمعات V3.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>ربط شبكة Arbitrum</p></figcaption></figure>

### 2. أنشئ مركزًا جديدًا

اضغط «New Position» واختر العملتين اللتين ستوفّر بهما السيولة.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>إنشاء مركز جديد</p></figcaption></figure>

### 3. أدخل نطاق السعر

اضبط Min Price وMax Price. كلما ضاق النطاق ارتفعت كفاءة رأس المال، لكن احتمال خروج السعر من النطاق يصبح أكبر.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>ضبط نطاق السعر</p></figcaption></figure>

### 4. اختر فئة الرسوم

0.05% مناسبة لأزواج العملات المستقرة، و0.3% للأصول العادية، و1% للأصول قليلة التداول.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>اختيار الرسوم</p></figcaption></figure>

### 5. أدخل كميات الطرفين

املأ كمية كل عملة كما تطلب الصفحة، وراجع النسبة وبيانات المركز المتوقعة.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>إدخال الكميات</p></figcaption></figure>

### 6. وافق وأرسل

أول استخدام لعملة معينة يتطلب موافقة أولًا، ثم أكّد الإضافة في المحفظة. بعد النجاح يظهر مركز NFT في صفحة المجمعات.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>تأكيد الإضافة</p></figcaption></figure>

سحب السيولة يتم من إدارة المراكز في صفحة المجمع نفسها.

## النتيجة والتنبيهات

* Uniswap على Arbitrum متاح بنسخة V3 فقط ولا يوجد V2؛ إن كنت تحتاج آلية V2 فاستخدم SushiSwap V2.
* مركز V3 هو NFT؛ وعندما يخرج السعر من النطاق يتوقف كسب الرسوم وقد يبقى أصل واحد فقط.
* لا تُضف عملات الأرباح أو ضريبة التحويل إلى V3، فقد لا تعمل بشكل صحيح.
* الإضافة والموافقة والسحب كلها تتطلب غازًا على Arbitrum؛ تحقق من الشبكة وعنوان العقد قبل الإرسال.

## الأسئلة الشائعة

### س: لماذا لا يوجد Uniswap V2 على Arbitrum؟

**ج:** Uniswap نشر على Arbitrum نسخة V3 فقط. إن كنت بحاجة إلى طريقة إضافة V2 فاستخدم DEX يدعم V2 مثل SushiSwap V2.

### س: كيف أضبط نطاق السعر؟

**ج:** حسب توقعك للسعر. النطاق الأضيق يرفع كفاءة رأس المال لكنه يوقف كسب الرسوم عند خروج السعر منه، والنطاق الأوسع أقل متابعة لكن كفاءة رأس المال فيه أقل.

### س: هل يبقى مركز NFT بعد السحب؟

**ج:** قد يبقى مركز NFT موجودًا، لكنه يظهر غير نشط ولا يدرّ رسومًا.

### س: هل يمكن إضافة عملة ذات أرباح؟

**ج:** غير مُستحسن. Uniswap V3 مناسب للعملات القياسية فقط؛ والعملات ذات الآليات تحتاج مجمع V2.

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
