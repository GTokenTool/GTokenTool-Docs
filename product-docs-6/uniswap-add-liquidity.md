---
description: Добавьте ликвидность в пул Uniswap V2.
icon: droplet
---

# Добавление ликвидности на Uniswap

Uniswap — самый распространённый децентрализованный обменник на Ethereum. Ниже — стандартные шаги добавления ликвидности V2. Скриншоты на этой странице сняты в русском интерфейсе Uniswap (ru-RU); кошелёк не подключался, транзакции не подписывались и не отправлялись.

## Шаги добавления ликвидности на Uniswap

### **1. Откройте страницу создания позиции Uniswap и нажмите Начать в правом верхнем углу**

Откройте страницу добавления ликвидности Uniswap: [Uniswap](https://app.uniswap.org/positions/create/v2)

![connect](.gitbook/assets/uniswap-connect-ru.png)

Кнопка в правом верхнем углу — **Начать**.

![wallet](.gitbook/assets/uniswap-wallet-picker-ru.png)

Заголовок панели — **Подключить кошелёк**.

### **2. Выберите Позиция v2 (более ранняя версия, проще в использовании)**

![v2](.gitbook/assets/uniswap-v2-create-ru.png)

На экране — создание пула и **Позиция v2**.

### **3. Введите адреса торговой пары**

![pair](.gitbook/assets/uniswap-pair-ru.png)

**Выбрать пару** (ETH выбран; второй токен всё ещё показывает выбор токена).

### **4. Введите суммы депозита**

![amounts](.gitbook/assets/uniswap-amounts-ru.png)

Пример депозита (100 USDC / 0,067146936487803076 ETH).

### **5. После ввода сумм основная кнопка — Подключить кошелёк**

Без подключённого кошелька кнопки Review/Create не отображаются. После подключения проверьте позицию и подтвердите в кошельке.

![review](.gitbook/assets/uniswap-review-ru.png)

После ввода сумм основная кнопка — **Подключить кошелёк** (экрана Review/Create без кошелька нет).

## Частые вопросы

### **Q: What happens to my assets after I add liquidity?**

**A:** You receive LP tokens and earn a share of the trading fees on that pair (typically 0.3%). Fees accrue in the pool and are included when you withdraw.

### **Q: Why is the add-liquidity button greyed out?**

**A:** Common causes:

* The wallet is not connected (for example, MetaMask).
* The token balance is too low.
* The contract has not been approved to spend the tokens.
* The amount is 0 or invalid.

### **Q: Why did I receive fewer tokens than I deposited when I withdrew?**

**A:** Impermanent loss or price movement can change the ratio. If one token has risen sharply, you typically withdraw more of the token that lagged and less of the token that outperformed.

### **Q: Can I exit at any time after adding liquidity?**

**A:** Yes, but you will pay gas. You withdraw both tokens at the current pool ratio (including any accrued fees).

### **Q: Why does one token in the pair show “-”?**

**A:** It may be a new token or a pool with little liquidity. Be careful — pools like this can be very risky.

## Связаться с GTokenTool

* **Telegram**: [https://t.me/gtokentool](https://t.me/gtokentool)
* **Twitter (X)**: [https://x.com/gtokentool](https://x.com/gtokentool)
* **Docs**: [https://docs.gtokentool.com/ru](https://docs.gtokentool.com/ru)
* **GitHub**: [https://github.com/Gtokentool/docs/blob/master/SUMMARY.md](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [https://www.youtube.com/@GTokenTool](https://www.youtube.com/@GTokenTool)

> **Предупреждение о рисках и отказ от ответственности**
>
> GTokenTool может изменить, скорректировать или отозвать это уведомление в любое время по собственному усмотрению и по любой причине без предварительного уведомления.
>
> Приведённая выше информация носит справочный характер. GTokenTool не рекомендует и не гарантирует какие‑либо виртуальные активы, продукты или акции на этой платформе. Цены на виртуальные активы сильно колеблются; торговля сопряжена со значительным риском. **Инвестируйте осторожно.**
