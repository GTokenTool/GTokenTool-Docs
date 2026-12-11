---
description: Añadir o retirar liquidez V2 en PancakeSwap, incluyendo conectar el monedero, elegir el par, autorizar y retirar el pool.
---

# PancakeSwap: añadir / retirar liquidez

PancakeSwap es el DEX más usado en BSC. Este artículo sigue el flujo estándar de V2: combinar tu token con una moneda base como BNB o USDT en un par de trading y añadir liquidez; la retirada se hace en la misma página de liquidez.

## Preparación

1. Un monedero EVM ([Cómo instalar el monedero MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) y cambia a BSC.
2. Algo de BNB en el monedero para el gas y los dos tokens que vas a añadir.
3. La dirección del contrato del token. Evita tokens falsos con el mismo nombre.
4. Decide el precio inicial: el pool V2 fija el precio según la proporción de lo depositado en cada lado.
5. Los tokens con impuesto de transferencia, dividendos o límite por dirección solo pueden usar V2, no V3.

## Pasos

### 1. Conecta el monedero

Abre PancakeSwap: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc) y pulsa conectar monedero arriba a la derecha.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>Abre PancakeSwap</p></figcaption></figure>

Elige MetaMask y confirma en el monedero.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Elige el monedero</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Conexión correcta</p></figcaption></figure>

### 2. Abre la página de liquidez y elige V2

En el menú busca «Earn» → «Farms / Liquidity», o abre directamente la [página de posiciones de liquidez](https://pancakeswap.finance/liquidity/positions).

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Entra en liquidez</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Página de posiciones de liquidez</p></figcaption></figure>

Pulsa «Añadir liquidez».

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Añadir liquidez</p></figcaption></figure>

### 3. Elige el par de trading

Elige dos tokens: normalmente BNB o USDT a la izquierda y tu token a la derecha.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Elige el par de trading</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Busca tu token</p></figcaption></figure>

Tras elegir el par, asegúrate de seleccionar «Añadir liquidez V2». V3 solo sirve para tokens estándar; los tokens con mecanismos deben ir a V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>Elige V2</p></figcaption></figure>

### 4. Introduce las cantidades, autoriza y añade

Rellena la cantidad de cada token según tu plan. La proporción entre ambas es el precio inicial: por ejemplo, 1000 USDT + 1000 tokens significa un precio de salida de 1U.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Introduce las cantidades de ambos lados</p></figcaption></figure>

Autoriza USDT y tu token uno por uno.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Autoriza el token</p></figcaption></figure>

Cuando la autorización termine, pulsa «Añadir» y confirma en el monedero. Al volver a la página de liquidez verás el pool.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Añadido</p></figcaption></figure>

### 5. Retira la liquidez (retirar el pool)

En la página de liquidez busca tu posición y pulsa «Gestionar este par».

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Gestiona la posición</p></figcaption></figure>

Pulsa «Retirar».

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Retirar liquidez</p></figcaption></figure>

Elige el porcentaje: 50% retira la mitad y `Máx` retira el 100%.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Elige el porcentaje a retirar</p></figcaption></figure>

Pulsa autorizar y aprueba en el monedero.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Autorizar</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Confirma en el monedero</p></figcaption></figure>

Vuelve a pulsar «Retirar» y confirma los pasos para sacar la liquidez. Al volver a la página de liquidez, la posición desaparece.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Confirma la retirada</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Espera a que se registre</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Completado</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Confirma en el monedero</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Posición retirada</p></figcaption></figure>

## Resultado y avisos

* Al añadir el pool recibes token LP y ganas comisiones de ese par según tu parte.
* Solo puedes retirar tu parte; la liquidez de otros no se toca.
* No transfieras tokens directamente a la dirección del pool; para añadir liquidez usa solo «Añadir liquidez».
* Cuanto más grande el pool, más fluido el trading. En PancakeSwap una operación no suele superar el 25% de la reserva del pool; si es muy pequeño, aparece «liquidez insuficiente».
* Los tokens con impuesto de transferencia, dividendos o callback solo pueden usar V2; en V3 pueden no funcionar.

## Preguntas frecuentes

### P: ¿Cuántos tokens hay que añadir la primera vez?

**R:** No hay una cifra obligatoria; depende de la tokenomics y del precio previsto. Se recomienda un pool de al menos 300U o 1 BNB para que el trading sea fluido.

### P: ¿Qué significa «liquidez insuficiente»?

**R:** El pool es pequeño y una operación supera la proporción que puede soportar. Reduce el importe o añade más liquidez.

### P: ¿Se puede retirar la liquidez de otros al retirar el pool?

**R:** No. Solo puedes retirar tu parte de LP; la de los demás no se ve afectada.

### P: ¿Se pueden enviar tokens directamente a la dirección del pool?

**R:** No. La transferencia directa puede ser aprovechada por bots de arbitraje; lo correcto es «Añadir liquidez» en PancakeSwap.

### P: ¿Cómo elijo V2 o V3?

**R:** Los tokens con impuesto de transferencia, dividendos u otros mecanismos solo pueden usar V2; V3 hoy solo sirve para tokens estándar.

## Conecta con GTokenTool

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para las últimas novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación de GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriales en vídeo**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de riesgo y exención de responsabilidad**
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. El precio de los activos virtuales es muy volátil y operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**
