---
description: "Crear un pool de stablecoin en PancakeSwap V3 con un solo token: elegir moneda base, precio y cantidad; el pool se crea en un paso on-chain."
---

# Crear un stable pool V3

El stable pool V3 de GTokenTool deposita solo el token del proyecto y coloca la liquidez en un lado de un rango estrecho «token del proyecto × stablecoin» según el precio que indiques. Está optimizado para PancakeSwap V3 con una comisión fija del 0,01%, ideal para stablecoins y activos similares con poca volatilidad.

El stable pool solo admite **tokens estándar**; los tokens con impuesto u otros mecanismos deben usar el añadido de liquidez V2.

## Preparación

1. Un ordenador o un móvil.
2. Monedero de BSC ([Cómo instalar el monedero MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. La dirección del token del proyecto, que debe ser token estándar (sin impuesto ni mecanismos de transferencia).
4. En el monedero: token del proyecto + tarifa de 0,02 BNB + gas.
5. Moneda base: stablecoin como USDT / USDC / DAI según el desplegable.

## Pasos

### 1. Conecta el monedero y comprueba la red

Abre [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56), pulsa «Conectar monedero», elige un monedero de navegador (por ejemplo Injected / MetaMask) y cambia a **BNB Chain**.

Cuando conectes, tu dirección aparecerá arriba a la derecha.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>Página de crear stable pool V3</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Conecta el monedero: elige uno de navegador y cambia a BNB Chain</p></figcaption></figure>

### 2. Elige la moneda base

«Elegir exchange» está fijado en **PancakeSwap V3**; en «Elegir moneda base» selecciona USDT, USDC o DAI (según el desplegable).

La moneda base es la stablecoin del otro lado del pool; los precios se calculan en esa moneda.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Elige exchange y moneda base</p></figcaption></figure>

### 3. Introduce la dirección del token del proyecto

Escribe la dirección del contrato en «Dirección del token». Cuando la lea, debajo aparecerán el «símbolo · decimales» y el saldo del monedero.

{% hint style="info" %}
El stable pool solo admite tokens estándar. Los tokens con impuesto, descuento por transferencia u otros mecanismos deben crear un pool de liquidez V2, no un stable pool.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Introduce la dirección del token y comprueba símbolo, decimales y saldo</p></figcaption></figure>

### 4. Rellena el precio y la cantidad

* **Precio de trading**: `1 token del proyecto = ? moneda base`. Por ejemplo, 1 significa 1 token = 1 USDT.
* **Cantidad a añadir**: tokens del proyecto que entran al pool; pulsa «Todo» para usar el saldo actual.

Con la comisión del 0,01%, la página coloca la liquidez solo en el lado del token del proyecto: si el token es token0, el rango se abre por encima del precio actual; si es token1, por debajo. Antes de rellenar, comprueba el orden de los tokens para no invertir el rango.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Elige moneda base, introduce la dirección, el precio y la cantidad</p></figcaption></figure>

### 5. Pulsa «Añadir pool ahora»

Comprueba «Comisión: 0,02 BNB» y la cantidad, y pulsa «Añadir pool ahora».

La primera vez con este token hay que autorizar la ruta de creación; el monedero pedirá dos confirmaciones: **autorización** y **creación del pool**. Cuando la transacción termine, la página muestra «Pool creado» y el hash.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Pool creado: se muestra el hash de la transacción</p></figcaption></figure>

## Resultado y avisos

* Al crear el pool recibes una posición V3 con el precio en el rango estrecho que indicaste; el orden del token y la stablecoin determina la dirección del rango.
* El stable pool solo admite tokens estándar. Los tokens con impuesto u otros mecanismos deben usar V2; no fuerces un stable pool.
* Un precio incorrecto abre el rango en el lado opuesto y hay que retirar y repetir; revisa la dirección y la cantidad antes de enviar.
* Comisión fija del 0,01%; cuando el precio sale del rango, la posición deja de generar comisiones. Solo sirve para activos con poca volatilidad.
* Tarifa de plataforma 0,02 BNB, más el gas de autorización y creación; la fila «Comisión» muestra el importe actual.

## Preguntas frecuentes

### P: ¿Qué es un stable pool V3 de un solo token?

**R:** Un pool de liquidez concentrada de PancakeSwap V3 que permite depositar solo el lado del token del proyecto, concentrando la liquidez en un rango estrecho frente a una stablecoin. Mejora la eficiencia de capital frente a V2 y reduce el slippage.

### P: ¿Solo sirve para stablecoins?

**R:** El stable pool encaja en pares de activos anclados con precios cercanos a 1:1; los tokens muy volátiles encajan mejor en V2 o en un pool V3 de rango normal.

### P: ¿Hacen falta dos tokens para crear el pool?

**R:** No. La página solo pide depositar el token del proyecto y convierte el otro lado según el precio; la moneda base solo sirve de referencia y par.

### P: ¿Un token con impuesto puede crear un stable pool?

**R:** No. El stable pool solo admite tokens estándar; los tokens con impuesto u otros mecanismos deben crear un pool de liquidez V2.

### P: ¿Qué significa poner precio 1?

**R:** Que 1 token del proyecto = 1 moneda base. El precio define la posición del rango; si lo pones al revés, el rango se abre en el lado opuesto y hay que retirar y repetir.

### P: ¿Cuánto cuesta?

**R:** La creación cuesta 0,02 BNB de plataforma, más el gas de autorización y creación. La fila «Comisión» muestra el importe actual.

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
