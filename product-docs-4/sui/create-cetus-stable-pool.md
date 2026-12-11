---
description: "Crear un pool de liquidez en Cetus (Sui): elige el par, el precio inicial y las cantidades."
---

# Crear un pool estable en Cetus (Sui)

La herramienta de creación de liquidez de GTokenTool crea un pool en Cetus para un token: conectas el monedero, eliges la moneda base y la de cotización, indicas el precio inicial y las cantidades, y al confirmar y firmar se crea el pool con la liquidez inyectada.

La comisión de plataforma es de **1 SUI por operación**, más la comisión oficial de Cetus y el gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Ten **los dos tokens** (base y cotización) y SUI suficiente en el monedero.
3. Confirma que tienes saldo de ambos o la aportación fallará.

## Pasos

### 1. Abre la creación y conecta el monedero

Crear liquidez: [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

Confirma que la red es «Mainnet» y pulsa «Conectar monedero»; se recomienda Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Elige la moneda base y la de cotización

* **Moneda base**: tu token o el que vas a añadir (al conectar se elige entre los del monedero);
* **Moneda de cotización**: en el desplegable, SUI, USDC o USDT.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="Par"><figcaption><p>Par: moneda base y de cotización</p></figcaption></figure>

### 3. Fija el precio inicial

«Precio de apertura» es cuántas monedas de cotización vale 1 moneda base; por ejemplo `0.001` significa que 1 token base se valora en 0,001 de cotización.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Precio inicial"><figcaption><p>Precio de apertura: cotización por 1 token base</p></figcaption></figure>

### 4. Indica las cantidades

Rellena la cantidad de la moneda de cotización; la de la base se calcula con el precio inicial. También puedes usar las proporciones 20 % / 50 % / 80 % / 100 %.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Cantidades"><figcaption><p>Cantidades: cotización manual, base automática</p></figcaption></figure>

### 5. Pulsa «Crear» y firma

Revisa el par, el precio inicial, las cantidades y la «Comisión 1 SUI» que muestra la página; pulsa crear y confirma y paga en el monedero.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Crear y comisión"><figcaption><p>Revisa 1 SUI, pulsa el botón y firma</p></figcaption></figure>

## Resultado y avisos

* Si la página muestra el hash y el pool aparece en Suiscan / Cetus, la creación ha ido bien.
* El precio inicial fija la apertura; revísalo antes de enviar. Después lo marcan las operaciones del pool.
* Hacen falta saldos suficientes de ambos tokens; si falta alguno, falla.
* Comisión de **1 SUI por operación**, más la comisión oficial de Cetus y el gas; manda la página.

## Preguntas frecuentes

### P: ¿Qué tipo de pool se crea?

**R:** La herramienta crea un pool de liquidez en Cetus; la página muestra la comisión y los pares admitidos.

### P: ¿Cómo se rellena el precio inicial?

**R:** Con cuántas monedas de cotización vale 1 moneda base; si 1 token base vale 0,01 USDT, escribe 0,01.

### P: ¿Qué hago si falla la creación?

**R:** Lo habitual es saldo insuficiente de alguno de los tokens, un precio inicial anómalo o congestión; recarga, revisa los parámetros y reintenta.

## Conecta con GTokenTool

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para ver las novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación en GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutoriales**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de riesgo y exención de responsabilidad**
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo, sin previo aviso.
>
> La información anterior es solo orientativa; GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. Los activos virtuales son muy volátiles e invertir o operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**
