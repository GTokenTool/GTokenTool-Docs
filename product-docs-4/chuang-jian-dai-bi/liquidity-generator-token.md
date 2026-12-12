---
description: "Token de marketing con recompra: el impuesto entra automáticamente en el monedero de marketing y vuelve a la liquidez; tarifa de despliegue en BSC 0,05 BNB"
---

# Token de marketing con recompra

El token de marketing con recompra cobra una comisión en las compras y ventas, la envía automáticamente al monedero de marketing, la devuelve al pool de liquidez o la quema. El fondo de marketing se acumula con las transacciones reales sin cobrar manualmente en cada operación, ideal para proyectos con presupuesto de promoción a largo plazo.

## Videotutorial

{% embed url="https://youtu.be/St1s7sSG4ug" %}

Las tasas de compra y venta se configuran por separado; la parte de recompra sigue reforzando el pool para que la liquidez crezca con el volumen.

## Tutorial en vídeo

## Preparación

1. Un monedero EVM: MetaMask o cualquier monedero de extensión compatible con la red de destino. Los pasos están en [Cómo instalar el monedero MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Tarifa: en BSC, la tarifa de despliegue del token de marketing con recompra es **0,05 BNB**; otras redes, según la página. El gas on-chain se paga aparte.
3. Datos del token: nombre, símbolo, decimales (18 por defecto) y suministro total. Decimales y suministro no se pueden cambiar una vez on-chain.
4. Monedero de marketing: dirección que recibe el impuesto; pulsa «Usar el monedero actual» para rellenarla rápido.
5. Par de trading: exchange/ruta y moneda del pool base; se recomienda un ERC-20 estándar sin impuesto.

## Pasos

### 1. Elige la red y conecta el monedero

Abre la página de emisión [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), elige la red, pulsa «Conectar monedero» y selecciona **Injected**.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Elige la red en el menú superior</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

### 2. Elige marketing con recompra y rellena los datos básicos

En «Seleccionar tipo de token» pulsa **Token de marketing con recompra** y rellena nombre, símbolo, decimales, suministro total y la dirección del monedero de marketing.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Elige marketing con recompra y rellena los datos básicos</p></figcaption></figure>

### 3. Rellena el par de trading y las opciones

En «Par de trading y dividendos» elige el exchange/ruta y la moneda del pool base, por ejemplo PancakeSwap V2 + BNB. La comisión de recompra se añade automáticamente a este pool.

Abre «Opciones de funciones» según necesites: apertura, comisión de compra/venta (proporción de marketing/recompra/quema), antibots, añadir tenedores, límite de compra, comisión de transferencia y recompensas por referidos. Si no abres «Ajustes de comisión de compra/venta», no hay impuesto de compra/venta y las opciones de límite tampoco se aplican.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>Elige el par y configura comisiones y funciones según necesites</p></figcaption></figure>

### 4. Revisa las tarifas y despliega

Comprueba que «Tarifa de servicio de despliegue de esta operación» es **0,05 BNB** y que la comisión de red se calcula aparte. Pulsa «Crear token», revisa red, tarifa y gas en el monedero, confirma y espera.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Revisa la tarifa de plataforma y pulsa «Crear token»</p></figcaption></figure>

### 5. Después del despliegue

La página muestra la dirección del contrato y el acceso a «Gestión de tokens». Para que el token se pueda operar, añade liquidez con la herramienta de creación de pools.

## Resultado y avisos

* La comisión de venta entra en el monedero de marketing; la parte de recompra refuerza la liquidez; la proporción de quema la defines en los ajustes de comisión.
* Las tasas de compra y venta pueden ser distintas; se rellenan por separado en los ajustes de comisión.
* Por defecto solo se cobra en operaciones de DEX; si activas la comisión de transferencia, también se cobra entre monederos.
* Los parámetros que se pueden cambiar tras el despliegue son los que muestra la consola del token.

## Preguntas frecuentes

### P: ¿Cómo se reparte la comisión de marketing?

**A:** En «Ajustes de comisión de compra/venta» configura por separado las proporciones de marketing, recompra y quema: marketing va al monedero, recompra vuelve al pool base y quema se envía a la dirección black hole.

### P: ¿Qué pasa si no abro las comisiones de compra/venta?

**A:** No hay impuesto de compra/venta ni recompra de marketing; ajustes como el límite de compra por operación tampoco se aplican.

### P: ¿Las transferencias pagan impuesto?

**A:** Por defecto solo las operaciones de DEX; si activas «Comisión de transferencia», también entre monederos.

### P: ¿Se puede operar justo después de emitirlo?

**A:** No. Antes hay que añadir liquidez con la herramienta de creación de pools.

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

