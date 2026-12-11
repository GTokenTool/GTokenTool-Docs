---
description: Añadir liquidez en Uniswap V3 de Arbitrum, configurando comisión, rango de precios y confirmando la posición.
---

# Añadir liquidez en Arbitrum

Arbitrum es un Layer 2 de Ethereum con gas más barato que la red principal. Uniswap en Arbitrum solo está disponible en V3; este artículo añade una posición de liquidez concentrada con Uniswap V3.

## Preparación

1. Un monedero EVM ([Cómo instalar el monedero MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) y cambia a Arbitrum One.
2. ETH en el monedero para el gas de Arbitrum y los dos tokens que vas a añadir.
3. Define el par, el nivel de comisión y el rango de precios.
4. Los tokens con dividendos, impuesto de transferencia y similares no deben ir a Uniswap V3; usa SushiSwap V2.

## Pasos

### 1. Conecta el monedero y abre Pools V3

Abre la [página de swap de Uniswap](https://app.uniswap.org/swap?chain=arbitrum), cambia la red del monedero a Arbitrum, conéctalo y abre la página Pools V3.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Conectado a la red Arbitrum</p></figcaption></figure>

### 2. Crea una posición nueva

Pulsa «New Position» y elige los dos tokens.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>Nueva posición</p></figcaption></figure>

### 3. Configura el rango de precios

Define Min Price y Max Price. Cuanto más estrecho el rango, mayor eficiencia de capital, pero más fácil que el precio salga.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>Configura el rango</p></figcaption></figure>

### 4. Elige la comisión

0,05% para pares de stablecoin, 0,3% para activos normales y 1% para activos minoritarios.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>Elige la comisión</p></figcaption></figure>

### 5. Introduce las cantidades

Introduce la cantidad de cada token según la página y revisa la proporción y la estimación de la posición.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>Introduce las cantidades</p></figcaption></figure>

### 6. Autoriza y envía

La primera vez con un token hay que autorizar; después confirma la operación en el monedero. Cuando termine, el NFT de la posición aparece en Pools.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>Confirma la operación</p></figcaption></figure>

La retirada se hace desde la gestión de posiciones en la misma página Pools.

## Resultado y avisos

* Uniswap en Arbitrum solo tiene V3; si necesitas V2, usa SushiSwap V2.
* La posición V3 es un NFT; cuando el precio sale del rango deja de generar comisiones y puede quedar solo un activo.
* Los tokens con dividendos, impuesto de transferencia y similares no deben ir a V3; pueden no funcionar.
* Añadir pool, autorizar y retirar requieren gas en Arbitrum; revisa la red y el contrato antes de enviar.

## Preguntas frecuentes

### P: ¿Por qué no hay Uniswap V2 en Arbitrum?

**R:** Uniswap solo desplegó V3 en Arbitrum. Si necesitas añadir liquidez V2, usa un DEX compatible con V2 como SushiSwap V2.

### P: ¿Cómo configuro el rango de precios?

**R:** Según tu visión del precio. Un rango estrecho da mayor eficiencia pero deja de generar comisiones al salir; uno amplio es más tranquilo pero menos eficiente.

### P: ¿El NFT sigue existiendo tras retirar el pool?

**R:** El NFT de la posición V3 puede permanecer, pero se muestra inactivo y ya no genera comisiones.

### P: ¿Puedo añadir un token con dividendos?

**R:** No se recomienda. Uniswap V3 solo sirve para tokens estándar; los tokens con mecanismos deben usar pools V2.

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
