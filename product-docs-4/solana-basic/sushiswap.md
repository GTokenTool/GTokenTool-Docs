---
description: Añadir o retirar liquidez en SushiSwap, incluyendo elección de par, comisión, autorización y retirada.
---

# SushiSwap: añadir / retirar liquidez

SushiSwap es un exchange descentralizado basado en automated market maker (AMM); la página Pools es el punto de entrada tanto para añadir como para retirar liquidez. Este artículo sigue el flujo de posiciones estilo V2 de principio a fin.

## Preparación

1. Un monedero EVM ([Cómo instalar el monedero MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. Moneda nativa en el monedero para el gas y los dos tokens que vas a añadir.
3. Comprueba la red y el par. SushiSwap está en varias cadenas; con la red equivocada no encontrarás el pool.
4. Dirección del contrato del token y moneda base; evita tokens falsos con el mismo nombre.

## Pasos

### 1. Abre Pools y conecta el monedero

Abre [https://www.sushi.com/pools](https://www.sushi.com/pools), pulsa `Create Position` y conecta el monedero.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>Abre Pools de SushiSwap</p></figcaption></figure>

### 2. Elige red y par

Comprueba que la red de la esquina superior derecha es correcta y elige los dos tokens.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Elige red y par</p></figcaption></figure>

### 3. Elige comisión y rango de precios

Elige la comisión según el tipo de activo y configura el rango.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Elige comisión y rango</p></figcaption></figure>

### 4. Introduce la liquidez y autoriza

Rellena las cantidades de ambos lados y completa la autorización según la página.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Introduce cantidades y autoriza</p></figcaption></figure>

### 5. Previsualiza y confirma

Pulsa `Preview` para ver el detalle.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Previsualización</p></figcaption></figure>

Cuando esté claro, pulsa `Add Liquidity` y confirma en el monedero. Los tokens LP entran en tu monedero.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Añadir liquidez</p></figcaption></figure>

### 6. Retira liquidez

Pulsa `Pools` → `My Positions`, encuentra la posición y ábrela.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>Mis posiciones</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Detalle de la posición</p></figcaption></figure>

Pulsa `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Reducir liquidez</p></figcaption></figure>

Introduce la cantidad, pulsa `Remove` y confirma en el monedero.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Confirma la retirada</p></figcaption></figure>

## Resultado y avisos

* Al añadir el pool recibes token LP y ganas comisiones del par según tu parte.
* Solo puedes retirar tu parte; la liquidez de otros no se toca.
* La primera operación con un token suele requerir autorización; después normalmente no hace falta repetirla.
* Los tokens con impuesto de transferencia, dividendos o callback deben añadirse con el método V2, no con posiciones de rango V3.
* Cada paso requiere gas; revisa la red y el contrato antes de enviar.

## Preguntas frecuentes

### P: ¿Qué cadenas admite SushiSwap?

**R:** SushiSwap está en muchas cadenas EVM. Antes de añadir liquidez, comprueba que la red de la esquina superior derecha coincide con la cadena del token.

### P: ¿La cantidad que recupero es la misma que deposité?

**R:** No. Los dos tokens se recuperan según la proporción actual; la cantidad cambia con el precio y las comisiones, y puede haber pérdida impermanente.

### P: ¿Puedo retirar cuando quiera?

**R:** Sí; la retirada no cobra tarifa de plataforma, solo gas.

### P: ¿Por qué no encuentro mi posición?

**R:** Comprueba la dirección del monedero, la red y la página Pools; con otra red u otro monedero no se ve.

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
