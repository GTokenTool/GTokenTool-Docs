---
description: "فتح الكود لعملة على X Layer عبر مستكشف OKLink."
---

# درس التحقق وفتح الكود لعملات X Layer

كثيرون ينشئون عملة على GTokenTool ثم لا يعرفون كيف يفتحون كودها. هذا الدرس يشرح فتح الكود والتحقق منه لعملات X Layer (سلسلة OK).

## **ما معنى فتح الكود؟** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

فتح الكود يعني عرض كود عقد العملة كاملًا، ليتمكن أي شخص من رؤية كود عملتك عبر مستكشف الكتل، فيتضح إن كان في الكود باب خلفي أم لا. والهدف من فتح الكود هو طمأنة المستخدمين.

## **خطوات فتح كود عملة X Layer** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. ادخل صفحة إدارة العملات** أولًا ننتقل إلى صفحة إدارة العملات: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

وبعد الدخول اختر سلسلة X Layer واربط المحفظة.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>ربط المحفظة واختيار سلسلة X Layer</p></figcaption></figure>

### **2. اختر العملة وادخل لوحة التحكم**

### **3. اضغط «الدخول إلى مستكشف الكتل»**

### **4. اضغط «العقد»**

### **5. اضغط «التحقق من العقد»**

### 6. أدخل المعاملات المطلوبة

**عنوان العقد:** أدخل عنوان عقد العملة.

**نوع المترجم:** Solidity(SingleFile)

**إصدار المترجم:** v0.8.6+commit.11564f7e

بعد الإدخال اضغط «`التالي`».

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>إدخال المعاملات المطلوبة</p></figcaption></figure>

### 7. اختر المعاملات المقابلة

**هل التحسين مفعّل:** نعم

**التحسين:** 200

**هل يعتمد على IR:** لا

**نوع رخصة فتح الكود:** MIT License (MIT)

**إصدار الجهاز الوهمي:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>اختيار المعاملات المقابلة</p></figcaption></figure>

### 8. انسخ الكود المصدري

عد إلى لوحة التحكم واضغط «`نسخ الكود المصدري`».

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>نسخ الكود المصدري</p></figcaption></figure>

بعد النسخ الصقه في صفحة فتح الكود.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>لصق كود العقد</p></figcaption></figure>

### 9. اضغط «إرسال»

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>اضغط «إرسال»</p></figcaption></figure>

انتظر قليلًا ليُفتح الكود بنجاح.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>نجاح فتح الكود</p></figcaption></figure>

اضغط عنوان العقد ثم «`العقد`»، وتجد أن كود العقد مفتوح.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>كود العقد موثّق</p></figcaption></figure>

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
