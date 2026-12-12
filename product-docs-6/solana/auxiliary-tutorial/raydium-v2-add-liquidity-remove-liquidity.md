---
description: "Как создать и вывести ликвидность в старом интерфейсе Raydium (V2 / AMM); по возможности используйте CreatePool на GTokenTool."
---

# Raydium V2: добавить / вывести ликвидность

**[Открыть инструмент](https://sol.gtokentool.com/ru/Token/management)** <!-- tool-cta -->

Здесь описан общий порядок создания и вывода пула в **старом официальном интерфейсе ликвидности Raydium** (его часто называют V2 / стандартный AMM, он работает через рынок OpenBook). Если вы в основном работаете с GTokenTool, проще сразу использовать страницу создания пула платформы: комиссии и шаги смотрите на текущем сайте.

## Что понадобится

1. Кошелёк Solana, например Phantom, в мейннете.
2. У целевого токена, как правило, должно быть уже **отозвано право заморозки** (иначе официальное создание пула может выдать ошибку `freeze authority enabled`). Сделать это можно в разделе [управления токеном](https://sol.gtokentool.com/zh-CN/Token/management).
3. Если идти через официальный старый путь V2, обычно сначала нужен **OpenBook Market ID**. На GTokenTool лучше сразу использовать [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) и выбрать **AMM V4** (рынок создаётся автоматически, отдельная страница про «создание и поиск Market ID» не нужна).
4. Заранее предусмотрите официальную плату за создание пула, аренду рынка и комиссию сети (суммы зависят от настроек Raydium и OpenBook, ориентируйтесь на то, что показывают страницы).

## Пошаговая инструкция

### Рекомендуемый вариант: создание пула на GTokenTool в одном месте

Откройте [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), выберите **AMM V4** (или CPMM и т. п.) и действуйте по соответствующему руководству в разделе [управления ликвидностью](../liquidity-management/). Плата за услугу платформы — **0.08 SOL за пул**.

### Создание пула в официальном интерфейсе V2 (вспомогательный вариант)

1. Подготовив Market ID, откройте страницу ликвидности Raydium (официальный домен и входы могут меняться — ориентируйтесь на текущую навигацию [raydium.io](https://raydium.io); в старых материалах часто встречается `v2.raydium.io/pools`). Если Market ID не сохранили вовремя, найдите хеш создания в обозревателе Solana и посмотрите его в деталях транзакции:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Подключите кошелёк → создайте пул → укажите OpenBook market ID.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Задайте количество с обеих сторон и время запуска → подтвердите инициализацию. Обычно в кошельке нужно одобрить **несколько** транзакций; пропуск подписи приведёт к ошибке.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. Сохраните AMM / ID пула. Пока время запуска не наступило, позиция может быть не видна в интерфейсе.

### Вывод ликвидности в официальном интерфейсе

1. Найдите свою позицию в разделе «Liquidity / Portfolio» на Raydium.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Выберите вывод, введите количество LP-токенов или долю (MAX — вся сумма) → подтвердите в кошельке.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

Можно также воспользоваться [выводом ликвидности](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) на GTokenTool (плата за услугу — **0.005 SOL**).

## Результат и важные замечания

* Периодические зависания официального интерфейса — обычное дело; если долго нет отклика, обновите страницу, смените ноду или перейдите на GTokenTool.
* «Блокировка пула» в Solana обычно делается через [сжигание LP](../liquidity-management/burn-liquidity.md) или [создание блокировки](../lock/create-lock.md), а не через централизованные сервисы блокировки.

## Частые вопросы (FAQ)

### Q: Появляется ошибка base token freeze authority enabled?

**A:** Сначала отзовите право заморозки, затем создавайте пул.

### Q: Появляется ошибка base lot size is zero?

**A:** Недостаточно средств на стороне котируемого токена или слишком маленькое количество — увеличьте количество котируемого токена.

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
