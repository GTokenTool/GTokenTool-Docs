---
description: Añadir o retirar liquidez V2 en GTokenTool; si el pool no existe, se crea según la proporción depositada.
---

# Añadir / retirar liquidez V2

La herramienta de añadir liquidez V2 de GTokenTool reúne «crear pool» y «retirar pool» en una sola página: introduces la dirección del token de la plataforma, se leen automáticamente la moneda base y la ruta, rellenas las cantidades de ambos lados y añades liquidez; el LP también se retira en la misma página. Si el pool no existe, la operación crea el par según la proporción que deposites.

## Videotutorial

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Tutorial en vídeo

## Preparación

1. Un monedero EVM ([Cómo instalar el monedero MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) con moneda nativa para la tarifa de plataforma y el gas.
2. La dirección del contrato del token ya emitido.
3. Moneda base: preferiblemente un token estándar sin impuesto como USDT, USDC o WBNB.
4. Cantidades de ambos tokens. El pool V2 fija el precio por la proporción; en la primera operación, la proporción de ambos tokens es el precio inicial.
5. Tarifa de plataforma (según la página): añadir pool en BSC 0,01 BNB; retirar no cobra tarifa, solo gas.

{% hint style="warning" %}
Los tokens con impuesto de transferencia, callback, dividendos o límite por dirección pueden hacer fallar la operación de añadir liquidez, el reembolso o los dividendos. No elijas ese tipo de token como moneda base; si el token de la plataforma tiene mecanismos, prueba primero con un importe pequeño.
{% endhint %}

## Pasos

### 1. Abre la página y conecta el monedero

Abre: [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56)

Conecta el monedero arriba a la derecha y comprueba que la red es la cadena donde quieres añadir liquidez. Arriba hay dos pestañas: «Añadir liquidez» y «Retirar liquidez».

### 2. Introduce la dirección del token y lee la moneda base / ruta

Pega la dirección de tu token ERC-20 en «Dirección del token» y pulsa `Leer moneda base / ruta`.

* Si el token estándar creado en la plataforma tiene registrada una moneda base, se rellenan automáticamente la moneda y la ruta.
* Si no hay moneda base registrada, la página te pedirá elegirla y elegir la ruta.
* Si el par ya existe, se muestra su dirección; si no, se crea al añadir liquidez según la proporción.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>Añadir liquidez V2: dirección del token, ruta, cantidades y tarifa de plataforma</p></figcaption></figure>

### 3. Elige la moneda base, rellena cantidades y slippage

* **Dirección de la moneda base**: elige una moneda habitual del desplegable o introduce la dirección del contrato ERC-20.
* **Cantidad de token / cantidad de moneda base**: rellena las cantidades de ambos lados. Si el pool ya existe, al cambiar un lado se calcula el otro según la reserva on-chain.
* **Slippage (%)**: vacío o 0 significa sin cantidad mínima; normalmente basta con 1.

La página muestra el precio actual y la estimación de LP.

### 4. Autoriza y añade liquidez

La primera vez con un ERC-20 hay que autorizar; el lado de moneda nativa no necesita autorización y se paga con la transacción. Cuando termine la autorización, pulsa `Añadir liquidez` y confirma en el monedero.

### 5. Retira liquidez (opcional)

Cambia a la pestaña «Retirar liquidez»:

1. Rellena la dirección del LP (par), pulsa `Leer pool` y la página muestra las monedas, tu saldo de LP y la cantidad a recuperar según tu parte.
2. Introduce la cantidad de LP a retirar; pulsa `Todo` para retirar el 100%.
3. La primera retirada requiere autorizar el token LP; después pulsa `Retirar liquidez` y confirma en el monedero.

La ruta convierte la moneda nativa en BNB y te la devuelve.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>Retirar liquidez V2: tras leer el LP, se recuperan ambos activos según la proporción</p></figcaption></figure>

## Resultado y avisos

* Al añadir el pool recibes token LP que representa tu parte; al retirar, el LP se quema y recuperas los dos tokens según la proporción actual.
* Si el pool no existe, la operación crea el par; la proporción del primer depósito fija el precio inicial. Revísalo antes de enviar.
* Tarifa de plataforma para añadir pool en BSC: 0,01 BNB; otras cadenas según la página; retirar no cobra tarifa.
* La cantidad que recuperas al retirar cambia con el precio y las comisiones del pool; el valor se mantiene aproximadamente, pero puede haber pérdida impermanente.
* Cada paso requiere gas; en tokens con impuesto o dividendos, asegúrate de que la moneda base es un token estándar para evitar fallos.

## Preguntas frecuentes

### P: ¿Cuántos tokens de cada lado necesito?

**R:** Si el pool ya existe, ambos lados se ajustan a la reserva on-chain; si es nuevo, se crea con la proporción que indiques. La página muestra la cantidad esperada.

### P: ¿Puedo retirar justo después de añadir?

**R:** Sí; retirar no cobra tarifa de plataforma, solo gas. Recuperas los dos tokens con la proporción actual, que puede diferir del depósito.

### P: ¿Por qué se recomienda USDT, USDC o WBNB como moneda base?

**R:** Son tokens estándar sin impuesto, los más estables para añadir liquidez y hacer swap después. Los tokens con impuesto, callback o límite por dirección pueden hacer fallar la operación, el reembolso o los dividendos.

### P: ¿El token tiene precio automáticamente al añadir el pool?

**R:** Sí. El pool V2 fija el precio por la proporción de reservas; la proporción del primer depósito es el precio de salida. Cuanto más profundo el pool, menor el slippage.

### P: ¿La tarifa de plataforma y el gas son lo mismo?

**R:** No. La tarifa de plataforma la cobra GTokenTool por añadir liquidez; el gas es la comisión de la red para procesar la transacción. Hay que preparar ambos.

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

