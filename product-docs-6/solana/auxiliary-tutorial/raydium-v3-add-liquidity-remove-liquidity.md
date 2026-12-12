---
description: "Как создать и вывести пул в официальных интерфейсах Raydium (стандартный AMM / CPMM) и чем это отличается от CreatePool на GTokenTool."
---

# Raydium V3: добавить / вывести ликвидность

**[Открыть инструмент](https://sol.gtokentool.com/ru/liquidityManagement/CreatePool)** <!-- tool-cta -->

В материалах сообщества «Raydium V3» обычно означает путь **стандартного пула без собственного рынка OpenBook и с более низкими издержками (CPMM и т. п.)**. Точные названия кнопок смотрите в текущем интерфейсе сайта Raydium; на GTokenTool этому соответствует вариант **CPMM** (а также CLMM и другие) в CreatePool.

## Видеоинструкция

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Что понадобится

1. Кошелёк Solana; с правами заморозки и эмиссии токена нужно разобраться по требованиям Raydium (обычно право заморозки требуется отозвать).
2. Заранее предусмотрите плату за создание пула (у официального CPMM обычно порядка **0.2 SOL**) и комиссию сети; GTokenTool дополнительно берёт **0.08 SOL за пул**.
3. Учтите: часть сторонних снайпер-ботов и аналитических сервисов поддерживает CPMM/CLMM не полностью.

## Пошаговая инструкция

### Рекомендуем GTokenTool

1. Откройте [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Выберите **CPMM** (стандартный постоянный продукт) или **CLMM**.
3. Укажите торговую пару, количество и цену → подпишите. Подробнее см. в [руководстве по Raydium CPMM](../liquidity-management/raydium-cpmm-create-liquidity.md) и [руководстве по CLMM](../liquidity-management/raydium-clmm-create-liquidity.md).

### Создание пула в официальном интерфейсе (вспомогательный вариант)

1. Откройте [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (или вход в ликвидность из навигации официального сайта) и подключите кошелёк. Язык можно переключить в настройках в правом верхнем углу:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Выберите создание → стандартный AMM / CPMM (для концентрированной ликвидности выбирайте CLMM, но работать с ним сложнее).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Заполните количество токена, количество котируемого токена, время запуска и начальную цену → инициализируйте и подтвердите в кошельке.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Что касается времени запуска, Raydium обычно показывает время в UTC и в вашем часовом поясе:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Сохраните данные пула из сообщения об успехе.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Вывод ликвидности

* В официальном интерфейсе: найдите стандартный пул в Portfolio / «Мои позиции» и выведите средства пропорционально доле.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Или воспользуйтесь [выводом ликвидности](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) на GTokenTool.

Если задано время запуска в будущем, до его наступления позиция может быть не видна.

## Частые вопросы (FAQ)

### Q: В чём преимущества V3/CPMM по сравнению со старым V2?

**A:** Обычно не нужно вручную создавать Market ID, создание пула дешевле, и проще поддерживается Token-2022. Недостаток — часть старых инструментов может быть не адаптирована.

### Q: Не отозвано право заморозки?

**A:** Перейдите в [управление токеном](https://sol.gtokentool.com/zh-CN/Token/management), отзовите право заморозки и попробуйте снова; если не получается, очистите кеш или смените сеть и повторите попытку.

## Связаться с GTokenTool

* **Telegram-сообщество**: [Присоединиться к официальной группе](https://t.me/gtokentool)
* **Twitter (X)**: [Следить за новостями](https://x.com/gtokentool)
* **Официальная документация**: [Открыть документацию GitBook](https://docs.gtokentool.com/)
* **Открытый код**: [Перейти в репозиторий GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Видеоинструкции**: [Подписаться на канал YouTube](https://www.youtube.com/@GTokenTool)

> **Предупреждение о рисках и отказ от ответственности**
>
> GTokenTool оставляет за собой право в любое время по своему единоличному усмотрению изменять, менять или отменять это уведомление по любой причине и без предварительного оповещения.
>
> Вся информация выше приведена исключительно в справочных целях. GTokenTool не рекомендует и не гарантирует никакие виртуальные активы, продукты или промоакции на этой платформе. Цены на виртуальные активы крайне волатильны, инвестиции и торговля виртуальными активами связаны с высоким риском. **Инвестируйте осторожно.**
