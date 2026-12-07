---
description: Añade liquidez a un pool Uniswap V2.
icon: droplet
---

# Añadir liquidez en Uniswap

Uniswap es el exchange descentralizado más usado en Ethereum. Estos son los pasos estándar para añadir liquidez V2. Las capturas de esta página muestran la interfaz de Uniswap en español (es-ES); se tomaron sin conectar una wallet y sin firmar ni enviar transacciones.

## Pasos para añadir liquidez en Uniswap

### **1. Abre la página de crear posición de Uniswap y pulsa Empezar arriba a la derecha**

Abre la página de añadir liquidez de Uniswap: [Uniswap](https://app.uniswap.org/positions/create/v2)

![connect](.gitbook/assets/uniswap-connect-es.png)

El botón de arriba a la derecha es **Empezar**.

![wallet](.gitbook/assets/uniswap-wallet-picker-es.png)

El título del panel es **Conectar una wallet**.

### **2. Elige Posición v2 (versión anterior, más sencilla)**

![v2](.gitbook/assets/uniswap-v2-create-es.png)

La pantalla muestra crear pool y **Posición v2**.

### **3. Introduce las direcciones del par**

![pair](.gitbook/assets/uniswap-pair-es.png)

**Seleccionar par** (ETH seleccionado; el segundo token sigue mostrando **Elegir token**).

### **4. Introduce las cantidades a depositar**

![amounts](.gitbook/assets/uniswap-amounts-es.png)

Ejemplo de depósito (100 USDC / 0,067174930171934817 ETH).

### **5. Tras introducir las cantidades, el botón principal es Conectar wallet**

Sin una wallet conectada no aparecen Review ni Create. Tras conectar la wallet, revisa la posición y confirma en la wallet.

![review](.gitbook/assets/uniswap-review-es.png)

Tras introducir las cantidades, el botón principal es **Conectar wallet** (no hay pantalla de Review/Create sin wallet).

## Preguntas frecuentes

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

## Conectar con GTokenTool

* **Telegram**: [https://t.me/gtokentool](https://t.me/gtokentool)
* **Twitter (X)**: [https://x.com/gtokentool](https://x.com/gtokentool)
* **Docs**: [https://docs.gtokentool.com/es](https://docs.gtokentool.com/es)
* **GitHub**: [https://github.com/Gtokentool/docs/blob/master/SUMMARY.md](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [https://www.youtube.com/@GTokenTool](https://www.youtube.com/@GTokenTool)

> **Aviso de riesgo y descargo de responsabilidad**
>
> GTokenTool puede modificar, cambiar o retirar este aviso en cualquier momento, a su entera discreción y por cualquier motivo, sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción en esta plataforma. Los precios de los activos virtuales son muy volátiles; operar con ellos conlleva un riesgo significativo. **Invierte con cuidado.**
