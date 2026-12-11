---
description: Añadir o retirar posiciones en la liquidez concentrada de Uniswap V3, configurando comisión y rango de precios.
---

# Uniswap V3: añadir / retirar liquidez

Uniswap V3 usa «liquidez concentrada»: puedes aportar liquidez solo en un rango de precios, con mayor eficiencia de capital que V2, pero cuando el precio sale del rango la posición deja de generar comisiones. Los tokens con dividendos, impuesto de transferencia y similares solo pueden usar V2, no V3.

## Preparación

1. Un monedero EVM ([Cómo instalar el monedero MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) y cambia a la red correspondiente.
2. Moneda nativa en el monedero para el gas y los dos tokens que vas a añadir.
3. Define el par, el nivel de comisión y el rango de precios.
4. Los tokens con mecanismos (dividendos, impuesto de transferencia, etc.) no deben ir a V3.

## Pasos

### 1. Abre Pools y crea una posición nueva

Pulsa «Pools» → «+ New Position» y elige dos tokens.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Nueva posición V3</p></figcaption></figure>

### 2. Elige la comisión

0,05% es adecuado para pares de stablecoin, 0,3% para activos normales y 1% para activos minoritarios. Cuanto mayor la comisión, más ingresos por operación, pero puede haber menos volumen.

### 3. Configura el rango de precios

Min Price es el precio mínimo, Max Price el máximo y Current Price el precio actual. Cuanto más estrecho el rango, mayor eficiencia de capital, pero más fácil que el precio salga y deje de generar comisiones.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Configura el rango de precios</p></figcaption></figure>

### 4. Introduce cantidades y autoriza

La primera vez que aportas un token hay que autorizarlo. Con USDT, por ejemplo: pulsa «Approve USDT» y, cuando termine, «Add».

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Autoriza e introduce cantidades</p></figcaption></figure>

### 5. Confirma la operación

Pulsa «Add» de nuevo y espera a que se registre. Cuando termine, la posición aparece en la página Pools.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Confirma la liquidez</p></figcaption></figure>

### 6. Consulta el comprobante de la posición

Pulsa «In range» para ver el NFT que representa la posición. Muestra el par, la comisión, el ID y el rango de precios.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>NFT de la posición V3</p></figcaption></figure>

### 7. Retira liquidez

En la página Pools pulsa «Remove Liquidity» y elige la cantidad; para retirar todo pulsa `Max` y después «Remove».

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Retirar liquidez</p></figcaption></figure>

Confirma otra vez y espera. El NFT de la posición puede permanecer, pero en Uniswap aparecerá como Inactive (no activa).

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Confirma la retirada</p></figcaption></figure>

## Resultado y avisos

* La posición V3 es un NFT que representa tu liquidez en un rango de precios; al retirar puede seguir existiendo, pero queda inactivo.
* V3 no admite contratos complejos como dividendos LP o para tenedores; solo tokens estándar. Los tokens con mecanismos deben usar V2.
* Cuando el precio sale del rango, la posición deja de generar comisiones y puede quedar solo con un activo; hay que ajustar el rango.
* Los pools V3 no se bloquean tan fácilmente como V2 en plataformas de lock de terceros; compruébalo antes de comprometerte a largo plazo.
* Uniswap en Arbitrum solo tiene V3; si necesitas V2, usa SushiSwap V2.

## Preguntas frecuentes

### P: ¿Cómo elijo V3 o V2?

**R:** Para tokens estándar y mayor eficiencia de capital, V3; para tokens con dividendos, impuesto de transferencia u otros mecanismos, V2.

### P: ¿Un rango más estrecho siempre es mejor?

**R:** Cuanto más estrecho, mayor eficiencia, pero el precio sale del rango con más facilidad y deja de generar comisiones. Ajusta según tu visión del precio.

### P: ¿Por qué sigo viendo el NFT de la posición tras retirar?

**R:** La posición V3 es un NFT. Al retirar la liquidez puede permanecer, pero Uniswap la marca como inactiva y ya no genera comisiones.

### P: ¿Se pueden bloquear pools V3?

**R:** El soporte de plataformas de lock de terceros para V3 es limitado. Si necesitas un compromiso a largo plazo, crea el pool en V2 y usa la herramienta de bloqueo.

### P: ¿Por qué un token con dividendos no puede ir a V3?

**R:** V3 solo admite ERC-20 estándar; los mecanismos como dividendos o impuesto de transferencia pueden no funcionar en V3 y hacer fallar las transacciones.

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
