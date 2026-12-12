---
description: Как создать и вывести ликвидность в официальном интерфейсе Orca или через GTokenTool.
---

# Orca: добавить / вывести ликвидность

**[Открыть инструмент](https://sol.gtokentool.com/ru/liquidityManagement/CreatePool)** <!-- tool-cta -->

Orca — одна из основных DEX на Solana. Пул можно создать в официальном интерфейсе Orca либо в [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) на GTokenTool, выбрав **Orca**.

## Что понадобится

1. Кошелёк Solana; заранее предусмотрите плату за услугу платформы (на GTokenTool — **0.08 SOL за пул**) и комиссии за аккаунты и сеть на стороне Orca.
2. Балансы целевого и котируемого токена; понимание того, что означают параметры стейбл-пула и концентрированной ликвидности.

## Пошаговая инструкция

### Рекомендуем GTokenTool

1. Откройте [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Выберите **Orca**.
3. Укажите на странице начальную цену и суммы для внесения → подпишите. Подробнее см. в [руководстве по созданию пула Orca](../liquidity-management/orca-create-stable-liquidity.md).

### Официальный интерфейс (вспомогательный вариант)

1. Откройте раздел ликвидности и пулов на [https://www.orca.so](https://www.orca.so) (в старых материалах часто встречается `orca.so/create-pool`) и подключите кошелёк. Заполните данные токена:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. Выберите торговую пару и тип пула, введите количество или диапазон цен.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. Подтвердите транзакцию; сохраните данные позиции. Посмотреть её можно в разделе ликвидности / Portfolio:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. Для вывода уменьшите ликвидность или закройте позицию на странице позиции — итог зависит от подтверждения в кошельке.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## Частые вопросы (FAQ)

### Q: Можно ли использовать позицию совместно с пулом Raydium?

**A:** Нет. Позиции разных DEX несовместимы, при выводе нужно выбрать правильную платформу.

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
