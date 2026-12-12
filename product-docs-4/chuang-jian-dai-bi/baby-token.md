---
description: "Token de dividendos para tenedores: el impuesto se convierte en la moneda de dividendos y se reparte según la tenencia; tarifa de despliegue en BSC 0,05 BNB"
---

# Token de dividendos para tenedores

El token de dividendos para tenedores convierte parte de las comisiones de compra y venta en la moneda de dividendos elegida y la reparte según el peso de tenencia entre quienes cumplen el mínimo. Cuanto más y durante más tiempo mantengas, mayor será tu parte.

## Videotutorial

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

Los dividendos vienen de transacciones reales; el volumen determina cuánto se reparte. La lógica del contrato es más compleja que un token estándar y el gas es más alto.

## Preparación

1. Un monedero EVM: MetaMask o cualquier monedero de extensión compatible. Los pasos están en [Cómo instalar el monedero MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Tarifa: en BSC, la tarifa de despliegue es **0,05 BNB**; otras redes, según la página. El gas se paga aparte.
3. Datos del token: nombre, símbolo, decimales (18 por defecto) y suministro total. No se pueden cambiar una vez on-chain.
4. Monedero de marketing: dirección que recibe el impuesto; puedes rellenarla con «Usar el monedero actual».
5. Ajustes de dividendos: exchange/ruta, moneda del pool base y moneda de dividendos. Usa ERC-20 estándar sin impuesto.

## Pasos

### 1. Elige la red y conecta el monedero

Abre [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), elige la red, pulsa «Conectar monedero» y selecciona **Injected**.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Elige la red en el menú superior</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

### 2. Elige dividendos para tenedores y rellena los datos básicos

En «Seleccionar tipo de token» pulsa **Dividendos para tenedores** y rellena nombre, símbolo, decimales, suministro total y la dirección del monedero de marketing.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Elige dividendos para tenedores y rellena los datos básicos</p></figcaption></figure>

### 3. Rellena el par y los ajustes de dividendos

En «Par de trading y dividendos» elige exchange/ruta, moneda del pool base y moneda de dividendos. La moneda de dividendos es el token que se entrega a los tenedores, por ejemplo BNB o una stablecoin.

En «Opciones de funciones» abre «Ajustes de comisión de compra/venta» y configura el impuesto de compra/venta y la proporción de dividendos; el umbral y otros detalles se rellenan en los ajustes desplegados. En los tokens de dividendos, una vez activadas las comisiones, el impuesto de dividendos de compra y de venta no pueden ser ambos 0, o no se generarían dividendos.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Elige la moneda de dividendos y configura las comisiones</p></figcaption></figure>

### 4. Revisa las tarifas y despliega

Comprueba que la tarifa de plataforma es **0,05 BNB** y que la comisión de red se calcula aparte. Pulsa «Crear token», revisa red, tarifa y gas, confirma y espera.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Revisa la tarifa de plataforma y pulsa «Crear token»</p></figcaption></figure>

### 5. Después del despliegue

La página muestra la dirección del contrato y el acceso a «Gestión de tokens». Para operar, añade liquidez con la herramienta de creación de pools; los dividendos empiezan a generarse cuando hay volumen.

## Resultado y avisos

* Los dividendos se reparten por peso de tenencia; las direcciones que no alcanzan el mínimo no reciben.
* Los dividendos vienen de las comisiones de compra/venta; con poco volumen son muy bajos.
* Las comisiones no repartidas o que no se pudieron convertir vuelven al monedero de marketing.
* Por defecto solo se cobra en operaciones de DEX; si activas la comisión de transferencia, también entre monederos.
* Los contratos con dividendos usan más gas; no son ideales para operar con frecuencia en cadenas con gas caro.

## Preguntas frecuentes

### P: ¿Cómo recibo dividendos?

**R:** Mantén el token y cumple el mínimo de tenencia configurado en la página; cuando las transacciones generan comisiones, se reparten automáticamente según el peso de tenencia.

### P: ¿Se puede cambiar la moneda de dividendos?

**R:** Se elige al desplegar; después, los elementos modificables son los que muestran el contrato y la consola.

### P: ¿Por qué no hay dividendos?

**R:** Comprueba que el token tiene volumen real, que la comisión de dividendos no está a 0 y que tu tenencia alcanza el mínimo.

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

