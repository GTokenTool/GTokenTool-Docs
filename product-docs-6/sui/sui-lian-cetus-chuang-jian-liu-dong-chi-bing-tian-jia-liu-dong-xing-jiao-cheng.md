---
description: "Создание пула ликвидности Cetus в сети Sui: создание пула CLMM и внесение начальной ликвидности."
---

# Руководство по созданию пула ликвидности и добавлению ликвидности в Cetus в сети Sui

Cetus — одна из крупных децентрализованных бирж (DEX) экосистемы Sui, работающая по механике, похожей на Uniswap V3, с ядром CLMM (маркет-мейкер с концентрированной ликвидностью). В этом руководстве показан полный процесс создания пула в Cetus и внесения начальной ликвидности.

Обратите внимание: Cetus не позволяет создавать пулы AMM — только пулы CLMM.

## Видеоурок

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Что понадобится

1. Установленный и сохранённый кошелёк Sui Wallet (сейчас называется Slush): [инструкция по установке и использованию Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Достаточный запас SUI на кошельке для газа.
3. Два токена для торговой пары с балансом, достаточным для начальной ликвидности.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Пошаговая инструкция

### 1. Подключите кошелёк

Откройте официальный сайт Cetus: [https://app.cetus.zone/](https://app.cetus.zone/) и нажмите кнопку «Подключить кошелёк» в правом верхнем углу.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Выберите приложение кошелька, которым пользуетесь:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

После подключения в правом верхнем углу появится адрес кошелька. Нажмите **Earn** → **Pools** в левом верхнем углу или сразу откройте [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Перейдите на страницу создания пула

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. Выберите торговую пару

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

Чтобы изменить пару, нажмите на токен, который хотите заменить, и выберите другой; найти токен можно по адресу. В примере выбраны SUI и GToken (собственный токен).

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

После выбора нажмите continue, чтобы перейти к следующему шагу:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Укажите сумму депозита и внесите токены в пул

Укажите сумму депозита: эти токены поступят в пул при создании:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Нажмите создание:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Проверьте только что заданные параметры пула и нажмите кнопку:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

После нажатия появится запрос на подтверждение транзакции в кошельке:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

После подтверждения пул будет создан и ликвидность добавлена:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Найдите созданный пул

Вернитесь на страницу из первого шага, введите адрес токена и нажмите «Все пулы». Обычно Cetus показывает новый пул примерно через 3 минуты:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Можно проверить данные только что созданного пула:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Результат и важные замечания

* После подтверждения транзакции пул создан, а ликвидность вносится в момент подтверждения.
* Cetus позволяет создавать только пулы CLMM; если нужен пул AMM, используйте другую платформу.
* Новый пул может появиться на фронтенде с задержкой около 3 минут — это нормально.
* Процесс выполняется на сторонней платформе Cetus; газ и правила создания пула определяются подсказками на странице Cetus.

## Часто задаваемые вопросы (FAQ)

### Q: Почему не получается создать пул AMM?

**A:** Cetus поддерживает только пулы концентрированной ликвидности CLMM и не поддерживает классические пулы AMM; для пула AMM используйте платформу с поддержкой AMM.

### Q: После создания пула его не видно на фронтенде?

**A:** У фронтенда Cetus задержка около 3 минут — подождите и повторите поиск по адресу токена.

### Q: Сумма депозита сразу попадает в пул?

**A:** Да. При подтверждении транзакции создания указанные токены вносятся в пул.

## Связь с GTokenTool

* **Telegram-сообщество**: [Присоединиться к официальной группе](https://t.me/gtokentool)
* **Twitter (X)**: [Следить за новостями](https://x.com/gtokentool)
* **Официальная документация**: [Открыть документацию GitBook](https://docs.gtokentool.com/)
* **Открытый исходный код**: [Перейти в репозиторий GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Видеоуроки**: [Подписаться на канал YouTube](https://www.youtube.com/@GTokenTool)

> **Предупреждение о рисках и отказ от ответственности**
>
> GTokenTool вправе по своему усмотрению в любое время изменить, дополнить или отменить это уведомление без предварительного оповещения.
>
> Информация носит справочный характер. GTokenTool не даёт рекомендаций и гарантий в отношении любых виртуальных активов, продуктов или промоакций на платформе. Курс виртуальных активов крайне изменчив, инвестиции и торги связаны с высоким риском. **Инвестируйте осторожно.**
