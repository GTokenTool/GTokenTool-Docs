---
description: "Token con dividendos LP: el impuesto se reparte según el peso de LP entre quienes aportan liquidez; tarifa de despliegue en BSC 0,05 BNB"
---

# Token con dividendos LP (añadir liquidez)

El token con dividendos LP reparte parte de las comisiones de compra y venta según el peso de LP entre quienes realmente aportan liquidez: las direcciones que han añadido liquidez y tienen LP reciben dividendos en proporción. Encaja en proyectos que quieren profundizar el pool, reducir el slippage y fomentar el market making a largo plazo.

## Videotutorial

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

Los dividendos solo van a los LP, así que primero debe existir liquidez; el «importe mínimo para añadir liquidez» de la página sirve para bloquear operaciones por debajo del umbral.

## Preparación

1. Un monedero EVM: MetaMask o cualquier monedero de extensión compatible. Los pasos están en [Cómo instalar el monedero MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Tarifa: en BSC, **0,05 BNB**; otras redes, según la página. El gas se paga aparte.
3. Datos del token: nombre, símbolo, decimales (18 por defecto) y suministro total. No se pueden cambiar una vez on-chain.
4. Monedero de marketing: dirección que recibe el impuesto; puedes usar «Usar el monedero actual».
5. Ajustes de dividendos: importe mínimo para añadir liquidez, exchange/ruta, moneda del pool base y moneda de dividendos.

## Pasos

### 1. Elige la red y conecta el monedero

Abre [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), elige la red, pulsa «Conectar monedero» y selecciona **Injected**.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Elige la red en el menú superior</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

### 2. Elige añadir liquidez (dividendos LP) y rellena los datos básicos

En «Seleccionar tipo de token» pulsa **Añadir liquidez (token con dividendos LP)** y rellena nombre, símbolo, decimales, suministro total y dirección del monedero de marketing.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Elige añadir liquidez (dividendos LP) y rellena los datos básicos</p></figcaption></figure>

### 3. Rellena el par de trading y los ajustes de dividendos

Rellena «Importe mínimo para añadir liquidez» según la cantidad real de moneda par que entra en el Pair, por ejemplo 5 si es USDT o el importe equivalente si es BNB; las operaciones por debajo de esa cantidad se revierten.

Después elige exchange/ruta, moneda del pool base y moneda de dividendos. Tras abrir «Ajustes de comisión de compra/venta», configura el impuesto de compra/venta y la proporción de dividendos LP.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Rellena el importe mínimo y elige el par de trading</p></figcaption></figure>

### 4. Revisa las tarifas y despliega

Comprueba la tarifa de **0,05 BNB** y que la comisión de red se calcula aparte. Pulsa «Crear token», revisa red, tarifa y gas, confirma y espera.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Revisa la tarifa de plataforma y pulsa «Crear token»</p></figcaption></figure>

### 5. Después del despliegue

La página muestra la dirección del contrato y el acceso a «Gestión de tokens». Para operar, crea el pool y añade liquidez; los dividendos aparecen cuando hay LP y volumen.

## Resultado y avisos

* Los dividendos solo van a los tenedores de LP; una dirección que no añade liquidez no recibe dividendos LP.
* Las operaciones por debajo del mínimo se revierten; comprueba la cantidad real de la moneda par antes de rellenar.
* Los dividendos vienen de las comisiones de compra/venta; con poco volumen son muy bajos.
* Por defecto solo se cobra en operaciones de DEX; si activas la comisión de transferencia, también entre monederos.

## Preguntas frecuentes

### P: ¿Qué significa el importe mínimo para añadir liquidez?

**R:** Se calcula con la cantidad de moneda par que realmente entra en el Pair; las operaciones por debajo de ese importe fallan y se revierten.

### P: ¿Quién recibe los dividendos LP?

**R:** Las direcciones que han añadido liquidez en el pool correspondiente y tienen LP, repartido según su proporción de LP.

### P: ¿Hay dividendos sin añadir liquidez?

**R:** No. Los dividendos LP solo se pagan a quienes aportan liquidez.

### P: ¿Se puede operar justo después de emitirlo?

**R:** No. Antes hay que añadir liquidez con la herramienta de creación de pools.

## Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para las últimas novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación de GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriales en vídeo**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> Aviso de riesgo y exención de responsabilidad
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. El precio de los activos virtuales es muy volátil y operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**

