---
description: "Token con dividendos NFT + dividendos LP: el impuesto de transacción se reparte entre tenedores de NFT y LP; tarifa de despliegue en BSC 0,05 BNB"
---

# Token con dividendos NFT + dividendos LP

El token con dividendos NFT + LP reparte las comisiones de compra y venta entre dos grupos: las direcciones que tienen una colección NFT concreta y los LP que han añadido liquidez al pool. Es ideal para proyectos que ya tienen comunidad NFT y quieren vincular NFT y token.

## Videotutorial

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

El contrato NFT debe ser una colección emitida por la plataforma y no quemable; usar otro ERC-721 puede hacer que la tarjeta se pase por alto en el escaneo o que los dividendos no se envíen.

## Preparación

1. Un monedero EVM: MetaMask o cualquier monedero de extensión compatible. Los pasos están en [Cómo instalar el monedero MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Tarifa: en BSC, **0,05 BNB**; otras redes, según la página. El gas se paga aparte.
3. Datos del token: nombre, símbolo, decimales (18 por defecto) y suministro total. No se pueden cambiar una vez on-chain.
4. Dirección del contrato NFT: solo admite colecciones emitidas por la plataforma y no quemables.
5. Ajustes de dividendos: dividendo por NFT y por reparto (en moneda de dividendos, 0,005 por defecto), importe mínimo para añadir liquidez, exchange/ruta, moneda del pool base y moneda de dividendos.

## Pasos

### 1. Elige la red y conecta el monedero

Abre [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), elige la red, pulsa «Conectar monedero» y selecciona **Injected**.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Elige la red en el menú superior</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

### 2. Elige dividendos NFT + LP y rellena los datos básicos

En «Seleccionar tipo de token» pulsa **Dividendos NFT + dividendos LP** y rellena nombre, símbolo, decimales, suministro total y dirección del monedero de marketing.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>Elige dividendos NFT + LP y rellena los datos básicos</p></figcaption></figure>

### 3. Rellena NFT, par de trading y ajustes de dividendos

Rellena en orden:

* **Dirección del contrato NFT**: solo colecciones emitidas por la plataforma y no quemables.
* **Dividendo por NFT y reparto**: en moneda de dividendos, 0,005 por defecto; al comprar/vender o transferir se comprueba el saldo de la ruta de dividendos y se reparte automáticamente.
* **Importe mínimo para añadir liquidez**: según la cantidad real de moneda par que entra en el Pair; por debajo de ese importe la operación se revierte.
* **Exchange/ruta, moneda del pool base y moneda de dividendos**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>Rellena el contrato NFT, el importe de dividendos y el par</p></figcaption></figure>

### 4. Revisa las tarifas y despliega

Comprueba la tarifa de **0,05 BNB** y que la comisión de red se calcula aparte. Pulsa «Crear token», revisa red, tarifa y gas, confirma y espera.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Revisa la tarifa de plataforma y pulsa «Crear token»</p></figcaption></figure>

### 5. Después del despliegue

La página muestra la dirección del contrato y el acceso a «Gestión de tokens». Para operar, añade liquidez con la herramienta de creación de pools; los dividendos NFT y LP aparecen cuando hay volumen.

## Resultado y avisos

* El contrato NFT debe ser una colección emitida por la plataforma y no quemable; si no, el escaneo puede fallar o los dividendos no se envían.
* Los dividendos NFT y LP se pagan a la vez; las proporciones se configuran en los ajustes de comisión.
* Los dividendos vienen de las comisiones de compra/venta; con poco volumen son muy bajos.
* Por defecto solo se cobra en operaciones de DEX; si activas la comisión de transferencia, también entre monederos.

## Preguntas frecuentes

### P: ¿Puedo usar mi propio contrato NFT?

**R:** No se recomienda. Solo se admiten colecciones emitidas por la plataforma y no quemables; usar otro ERC-721 puede hacer que se pase por alto o que los dividendos no se repartan.

### P: ¿Cómo se envían los dividendos NFT?

**R:** Al comprar/vender o transferir se comprueba el saldo de la ruta de dividendos y se reparte automáticamente el importe configurado por NFT a los tenedores.

### P: ¿Se puede ajustar la proporción de NFT y LP?

**R:** Sí, en «Ajustes de comisión de compra/venta» se configuran por separado las proporciones de dividendos NFT y LP.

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

