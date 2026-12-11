---
description: "Bot de capitalización (versión antigua): interfaz y flujo de la versión anterior."
---

# Bot de capitalización (versión antigua)

> Este es el tutorial de la versión antigua del bot. La versión nueva ya está disponible; consulta la interfaz y las funciones en [Bot de capitalización](market-cap-robot.md).

## Videotutorial del bot de capitalización

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## Cadenas y swaps compatibles

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4 (CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## Flujo de uso del bot de capitalización

### 1. Conectar el monedero

Bot de capitalización: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Entra en la página del bot, pulsa conectar monedero arriba a la derecha (elige MetaMask) y luego selecciona la cadena; la demostración usa la red de prueba de BSC. Asegúrate de que la red del monedero coincide con la cadena elegida para evitar pérdidas innecesarias.

<mark style="color:purple;">Comisión sin membresía: 0,0001 BNB por transacción; varía según la cadena y manda la cifra indicada en la página.</mark> Pulsa «Desbloquear ventajas de membresía» para ir a la página de activación.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Conectar el monedero</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Elegir la cadena</p></figcaption></figure>

### 2. Configuración básica

Elige el exchange, indica el token y selecciona o escribe el tipo de pool correspondiente. Si eliges PancakeSwap V3, también hay que seleccionar el nivel de comisión del pool.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Configurar los datos del token</p></figcaption></figure>

Después pulsa «Buscar pool» y confirma que los datos del pool son correctos. Si falla, revisa la información del pool.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Buscar pool</p></figcaption></figure>

### 3. Elegir el modo y ajustar los parámetros

Hay cuatro modos: subir el precio, bajarlo, generar volumen y compraventa por bandas.

#### Modo subida:

* **Cálculo de compra:** importe o cantidad (si se indican los dos, el valor es fijo)
* **Intervalo:** 8–15 segundos por defecto, modificable
* **Slippage:** obligatorio, ajústalo según tu necesidad
* **Ajustes avanzados:** opcionales
* **Uso de monederos:** secuencial o aleatorio
* **Precio objetivo:** el programa se detiene al alcanzarlo (<mark style="color:purple;">en el modo subida, el precio objetivo debe ser mayor que el actual</mark>)
* **gasLimit**_**gasPrice**_**trading simultáneo:** varios monederos compran y venden a la vez (<mark style="color:purple;">el modo subida solo admite compra en un clic y el cálculo debe ser por importe</mark>), con número de ejecuciones (1 por defecto)

Para usar el trading simultáneo, pulsa primero «Autorizar» y luego «Comprar en un clic».

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Parámetros del modo subida</p></figcaption></figure>

#### Modo bajada:

* **Cálculo de venta:** porcentaje, importe o cantidad (si se indican los dos, el valor es fijo)
* **Intervalo:** 8–15 segundos por defecto, modificable
* **Slippage:** obligatorio, ajústalo según tu necesidad
* **Ajustes avanzados:** opcionales
* **Uso de monederos:** secuencial o aleatorio
* **Precio objetivo:** el programa se detiene al alcanzarlo (<mark style="color:purple;">en el modo bajada, el precio objetivo debe ser menor que el actual</mark>)
* **gasLimit**_**gasPrice**_**trading simultáneo:** varios monederos compran y venden a la vez (<mark style="color:purple;">el modo bajada solo admite venta en un clic y el cálculo debe ser por cantidad o porcentaje</mark>), con número de ejecuciones (1 por defecto)

Para usar el trading simultáneo, pulsa primero «Autorizar» y luego «Vender en un clic».

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Parámetros del modo bajada</p></figcaption></figure>

#### Modo volumen:

* **Probabilidad de compra:** al indicarla, la de venta se calcula sola (40 % de compra equivale a 60 % de venta)
* **Cálculo de compra:** importe o cantidad (si se indican los dos, el valor es fijo)
* **Cálculo de venta:** porcentaje, importe o cantidad (si se indican los dos, el valor es fijo)
* **Intervalo:** 8–15 segundos por defecto, modificable
* **Precio mínimo:** si durante la ejecución el precio baja de este valor, se detiene; 0 por defecto (opcional)
* **Precio máximo:** si durante la ejecución el precio sube de este valor, se detiene; infinito por defecto (opcional)
* **Slippage:** obligatorio, ajústalo según tu necesidad
* **Ajustes avanzados:** opcionales
* **Uso de monederos:** secuencial o aleatorio
* **gasLimit**_**gasPrice**_**trading simultáneo:** varios monederos compran y venden a la vez (<mark style="color:purple;">el modo volumen no lo admite</mark>), con número de ejecuciones (1 por defecto)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Parámetros del modo volumen</p></figcaption></figure>

#### Modo compraventa por bandas:

* **Cálculo de compra:** importe o cantidad (si se indican los dos, el valor es fijo)
* **Cálculo de venta:** porcentaje, importe o cantidad (si se indican los dos, el valor es fijo)
* **Intervalo:** 8–15 segundos por defecto, modificable
* **Precio mínimo:** por debajo de este precio se empieza a comprar, para sostener el precio en la gestión de capitalización
* **Precio máximo:** por encima de este precio se empieza a vender, como límite superior en la gestión de capitalización
* **Slippage:** obligatorio, ajústalo según tu necesidad
* **Ajustes avanzados:** opcionales
* **Uso de monederos:** secuencial o aleatorio
* **gasLimit**_**gasPrice**_**trading simultáneo:** varios monederos compran y venden a la vez (<mark style="color:purple;">el modo compraventa por bandas no lo admite</mark>), con número de ejecuciones (1 por defecto)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Parámetros del modo compraventa por bandas</p></figcaption></figure>

### 4. Importar monederos

Pulsa «Importar monederos», pega la clave privada y pulsa «Importar».

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Importar monederos</p></figcaption></figure>

Tras importar, abajo aparecen el saldo nativo, el saldo de la moneda del pool y el saldo del token. Si no aparecen, pulsa «Refrescar» para leer los saldos más recientes. <mark style="color:purple;">Conviene refrescar antes de cada operación para que no falle por saldo insuficiente.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Monederos importados</p></figcaption></figure>

### 5. Empezar a operar

Pulsa «Empezar» para lanzar las operaciones. Si no has fijado un precio objetivo ni has activado el trading simultáneo, tendrás que pulsar «Detener» a mano. Cuando una operación sale bien, aparece el hash, que puedes abrir en el explorador de bloques para ver el detalle.

#### Modo subida:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Registro del modo subida</p></figcaption></figure>

Pulsa «Refrescar» para ver si la compra se ejecutó.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Resultado del modo subida</p></figcaption></figure>

#### Modo bajada:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Registro del modo bajada</p></figcaption></figure>

Pulsa «Refrescar» para ver si la venta se ejecutó.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Resultado del modo bajada</p></figcaption></figure>

#### Modo volumen:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Registro del modo volumen</p></figcaption></figure>

Pulsa «Refrescar» para ver si la operación se ejecutó.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Resultado del modo volumen</p></figcaption></figure>

#### Modo compraventa por bandas:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Registro del modo compraventa por bandas</p></figcaption></figure>

Pulsa «Refrescar» para ver si la operación se ejecutó.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Resultado del modo compraventa por bandas</p></figcaption></figure>

### 6. Otras funciones

#### Generar monederos:

Pulsa «Generar monederos», indica la cantidad y pulsa «Aceptar». <mark style="color:purple;">Ojo: generar monederos sobrescribe los existentes y no se pueden recuperar; guarda antes las claves de los que ya tengas.</mark> <mark style="color:purple;background-color:purple;">Uso gratuito.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Generar monederos</p></figcaption></figure>

Cuando termine, pulsa «Exportar claves privadas». <mark style="color:purple;">Comprueba que el archivo se ha descargado completo para evitar pérdidas.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Exportar claves privadas</p></figcaption></figure>

#### Transferir:

Pulsa «Transferir» junto al token y envía los tokens del monedero conectado a cada monedero. <mark style="color:purple;">Cada transferencia cuesta 0,02 BNB, la paga el monedero conectado y los miembros pagan la mitad.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Transferencia en lote</p></figcaption></figure>

Si sale bien, aparece un aviso; también puedes pulsar «Refrescar» para ver el estado.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Transferencia en lote completada</p></figcaption></figure>

#### Vender desde un solo monedero:

Pulsa «Vender» junto a un monedero para vender por separado todos los tokens que tiene. <mark style="color:purple;">La comisión es la misma que en el modo bajada,</mark> <mark style="color:purple;background-color:purple;">y es gratis para miembros.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Vender desde un solo monedero</p></figcaption></figure>

#### Liquidar todo:

Pulsa «Liquidar todo» para vender los tokens de todos los monederos. <mark style="color:purple;">La comisión es la misma que en el modo bajada,</mark> <mark style="color:purple;background-color:purple;">y es gratis para miembros.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Liquidar todo</p></figcaption></figure>

#### Recolectar:

Pulsa el botón de recolección junto al token para reunir en una dirección los tokens de todos los monederos. <mark style="color:purple;background-color:purple;">Uso gratuito.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Recolección en lote</p></figcaption></figure>

## Preguntas frecuentes

### P: ¿Los monederos que compran y venden en lote se detectan como sándwich o bots?

**R:** No. El sándwich y los bots explotan el adelantamiento de bloques y son fáciles de detectar; todas las operaciones del sistema de gestión de capitalización son transacciones normales y no se identifican como bot.

### P: ¿La plataforma obtiene tu clave privada?

**R:** Nunca. Tu clave no se guarda en la plataforma; todas las operaciones se ejecutan en el frontend. Puedes usarlo con tranquilidad.

### P: ¿Cuántos monederos puedo importar?

**R:** Para mantener estabilidad y fluidez, es mejor importar menos de 100 monederos a la vez.

### P: ¿Cuánto cuesta transferir en cada cadena (con membresía, la mitad)?

**R:** Cambia según la cadena; manda lo indicado en la página.

* Ethereum: 0,002 ETH
* BSC: 0,02 BNB
* Arbitrum: 0,002 ETH
* Base: 0,002 BSAE
* Polygon: 0 POL
* X Layer: 0,05 OKB
* Robinhood: 0,002 ETH

### P: ¿Cuánto cuesta sin membresía en cada cadena?

**R:** Cambia según la cadena; manda lo indicado en la página.

* Ethereum: 0,00003 ETH
* BSC: 0,0001 BNB
* Arbitrum: 0,00003 ETH
* Base: 0,00003 BSAE
* Polygon: 0,2 POL
* X Layer: 0,001 OKB
* Robinhood: 0,00003 ETH

### P: ¿Cuáles son los errores habituales?

* Hay gas pero faltan monedas del pool

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Hay monedas del pool pero falta gas

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Faltan gas y monedas del pool

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

### Conecta con GTokenTool

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para ver las novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación en GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutoriales**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de riesgo y exención de responsabilidad**
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo, sin previo aviso.
>
> La información anterior es solo orientativa; GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. Los activos virtuales son muy volátiles e invertir o operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**
