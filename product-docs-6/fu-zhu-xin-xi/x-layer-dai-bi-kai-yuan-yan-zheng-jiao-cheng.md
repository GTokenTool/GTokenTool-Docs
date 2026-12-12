---
description: Как верифицировать исходный код токена X Layer в обозревателе OKLink
---

# Верификация исходного кода токена X Layer

**[Открыть инструмент](https://www.gtokentool.com/ru/managetokens?chainId=196)** <!-- tool-cta -->

Многие создают токен в GTokenTool и не знают, как открыть его код. Это руководство — о том, как пройти верификацию токена в сети X Layer (сеть OK).

## **Что такое открытый код?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Открыть код — значит показать исходный код контракта токена целиком, чтобы любой мог увидеть его в обозревателе блоков. Так сразу понятно, есть ли в коде бэкдоры, — и пользователи больше доверяют токену.

## **Как открыть код токена X Layer** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. Перейдите на страницу управления токенами**

Сначала откройте страницу управления токенами: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

На странице выберите сеть X Layer и подключите кошелёк.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Подключите кошелёк и выберите сеть X Layer</p></figcaption></figure>

### **2. Выберите токен и войдите в консоль**

### **3. Нажмите «Перейти в обозреватель блоков»**

### **4. Нажмите «Контракт»**

### **5. Нажмите «Верифицировать контракт»**

### 6. Заполните параметры

**Адрес контракта:** введите адрес контракта токена.

**Тип компилятора:** Solidity(SingleFile)

**Версия компилятора:** v0.8.6+commit.11564f7e

Когда всё заполнено, нажмите «`Далее`».

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Заполните параметры</p></figcaption></figure>

### 7. Выберите параметры

**Оптимизация:** да

**Число прогонов оптимизатора:** 200

**На основе IR:** нет

**Тип лицензии:** MIT License (MIT)

**Версия виртуальной машины:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Выберите параметры</p></figcaption></figure>

### 8. Скопируйте исходный код

Вернитесь в консоль и нажмите «`Скопировать исходный код`».

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Скопируйте исходный код</p></figcaption></figure>

Вставьте скопированный код на страницу верификации.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Вставьте исходный код контракта</p></figcaption></figure>

### 9. Нажмите «Отправить»

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Нажмите «Отправить»</p></figcaption></figure>

Подождите немного — и верификация пройдёт.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Верификация пройдена</p></figcaption></figure>

Нажмите на адрес контракта, затем на «`Контракт`» — увидите, что код открыт.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Исходный код контракта проверен</p></figcaption></figure>

### Связь с GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-сообщество**: [Вступить в официальную группу](https://t.me/gtokentool)
* **X (Twitter)**: [Следить за обновлениями](https://x.com/gtokentool)
* **Документация**: [Открыть документацию GitBook](https://docs.gtokentool.com/)
* **Открытый код**: [Репозиторий GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Видеоинструкции**: [Канал на YouTube](https://www.youtube.com/@GTokenTool)

> Предупреждение о рисках и отказ от ответственности
>
> GTokenTool оставляет за собой право в любое время по своему усмотрению изменять, дополнять или отменять это уведомление по любой причине и без предварительного уведомления.
>
> Информация выше приведена только для справки. GTokenTool не даёт рекомендаций и не гарантирует какие-либо виртуальные активы, продукты или промоакции на этой платформе. Цены виртуальных активов крайне волатильны, торговля ими сопряжена с высоким риском. **Инвестируйте осторожно.**
