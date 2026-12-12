---
description: "Token de dividendos black hole: parte del impuesto se quema y parte premia a quien quema; tarifa de despliegue en BSC 0,01 BNB"
---

# Tutorial del token de dividendos black hole

El token de dividendos black hole cobra una comisión en las compras y ventas: una parte se envía a la dirección black hole para quemarla y otra se reparte entre los tenedores que envían activamente sus tokens a la dirección black hole. El token con el que se pagan los dividendos y el reparto de tasas se eligen al desplegar; el token de dividendos no se puede cambiar después.

## Videotutorial

{% embed url="https://youtu.be/75-_mQAC8ow" %}

Los dividendos dependen del volumen real y de las quemas de los usuarios; no aparecen de la nada. La lógica del contrato es compleja y el gas es más alto; no se recomienda en cadenas con gas caro como ETH.

## Tutorial en vídeo

## Preparación

1. Un monedero EVM: MetaMask o cualquier monedero de extensión compatible con la red de destino. Los pasos están en [Cómo instalar el monedero MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Tarifa: en BSC, la tarifa de despliegue del token de dividendos black hole es **0,01 BNB**; otras redes, según la página. El gas on-chain se paga aparte.
3. Datos del token: nombre, símbolo, decimales (18 por defecto) y suministro total. Decimales y suministro no se pueden cambiar una vez on-chain.
4. Monedero de marketing: dirección que recibe el impuesto de marketing; pulsa «Usar el monedero actual» para rellenarla rápido.
5. Ajustes de dividendos: exchange/ruta, moneda del pool base y moneda de dividendos. Usa ERC-20 estándar sin impuesto para la moneda base y la de dividendos; la moneda de dividendos no se puede cambiar tras el despliegue.

## Pasos

### 1. Elige la red y conecta el monedero

Abre la página de emisión [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), elige la red en el menú superior, pulsa «Conectar monedero» y selecciona **Injected** (monedero de extensión como MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Elige la red en el menú superior</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

### 2. Elige dividendos black hole y rellena los datos básicos

En «Seleccionar tipo de token» pulsa **Dividendos black hole** y rellena nombre, símbolo, decimales, suministro total y dirección del monedero de marketing.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Elige dividendos black hole y rellena los datos básicos</p></figcaption></figure>

### 3. Rellena el par de trading y los dividendos

En «Par de trading y dividendos» elige el exchange/ruta, la moneda del pool base y la moneda de dividendos, por ejemplo PancakeSwap V2 + BNB + BNB.

Abre «Opciones de funciones» según necesites; cada interruptor despliega sus propios ajustes:

* **Ajustes de apertura**: abrir ahora o programar una hora; si no se abre, el trading sigue cerrado tras emitir y se puede activar después en la consola.
* **Ajustes de comisión de compra/venta**: impuesto de compra y de venta por separado, repartido entre monedero de marketing, black hole, pool de liquidez y dividendos.
* **Antibots**: las direcciones que operen en los primeros segundos tras la apertura quedan bloqueadas.
* **Añadir tenedores**: cada transacción reparte la unidad mínima a varias direcciones aleatorias.
* **Activar límite de compra**: limita la compra/venta por operación y la tenencia máxima por dirección.
* **Comisión de transferencia**: las transferencias entre monederos también pagan impuesto (por defecto solo las operaciones en DEX).
* **Recompensas por referidos**: el usuario transfiere 1 token para vincular a un referidor y recibe recompensas por nivel.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>Elige el par y la moneda de dividendos; abre las opciones según necesites</p></figcaption></figure>

### 4. Revisa las tarifas y despliega

Baja a «Desplegar», comprueba que la tarifa de plataforma es **0,01 BNB** y que la comisión de red del monedero se calcula aparte. Pulsa «Crear token», revisa red, tarifa y gas en el monedero, confirma y espera.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Revisa la tarifa de plataforma y pulsa «Crear token»</p></figcaption></figure>

### 5. Después del despliegue

La página muestra la dirección del contrato y el acceso a «Gestión de tokens». Tras crearlo, el token solo se puede transferir; para operar hay que añadir liquidez con la herramienta de creación de pools.

## Resultado y avisos

* La moneda de dividendos se fija al desplegar y no se puede cambiar.
* La dirección black hole no tiene clave privada (`0x000000000000000000000000000000000000dEaD`); la quema es irreversible.
* Por defecto solo se cobra impuesto en operaciones de DEX; si activas la comisión de transferencia, también se cobra entre monederos.
* Los dividendos dependen del volumen real y de las quemas; con poco volumen son muy bajos.
* La lógica compleja eleva el gas frente al token estándar; no se recomienda en cadenas con gas caro.

## Preguntas frecuentes

### P: ¿Cómo se calculan los dividendos?

**R:** Por la proporción de tokens quemados por el usuario respecto al total quemado en la red: cuanto más quema, mayor peso. La moneda y el reparto se definen al desplegar.

### P: ¿Se puede cambiar la moneda de dividendos?

**R:** No. Se escribe en el contrato al desplegar y no se puede modificar.

### P: ¿Las transferencias pagan impuesto?

**R:** Por defecto solo las operaciones de DEX; entre monederos no se cobra. Si activas «Comisión de transferencia», también se cobra.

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

