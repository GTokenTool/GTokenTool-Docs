---
description: "Crea un pool de liquidez PancakeSwap V2 y compra en el acto con varios monederos: el pool y las compras se empaquetan en el mismo bloque."
---

# Crear el pool y comprar a la vez (solo BNB)

Un token recién emitido no tiene precio porque todavía no existe un par de trading: el precio solo existe dentro del pool de liquidez. **Crear el pool y comprar a la vez** agrupa «crear el pool de liquidez V2» y «la primera compra desde varios monederos» en un solo paquete de transacciones, de forma que el pool y las compras de cada monedero caigan, en lo posible, en el mismo bloque y se reduzca la ventana en la que un bot puede colarse.

En todo el proceso **no hace falta conectar un monedero del navegador**: el pool y la comisión de la plataforma se pagan con la clave privada del monedero creador que tú pegas, y los monederos de compra se añaden importando su clave privada o generándolos. Las claves privadas solo se firman en local.

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de BSC ([cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. La clave privada del monedero creador: crea el pool y paga la comisión de la plataforma y el gas.
4. Las direcciones y las cantidades para el pool de TokenA (moneda de cotización) y TokenB (tu token).
5. Las claves privadas de los monederos que participan en la primera compra y el importe de compra de cada uno.
6. Comisión de la plataforma: 0,005 BNB por dirección, la paga el monedero creador; reserva además unos 0,001 BNB de gas en cada monedero de compra.

## Pasos

### 1. Abre la página y confirma la red

Entra en [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56) y comprueba que la red de la esquina superior derecha sea **BNB Chain**.

La página no requiere conectar monedero: el monedero que crea el pool se importa con su clave privada en el paso 2.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Crear el pool y comprar a la vez: pool y primeras compras en el mismo bloque</p></figcaption></figure>

### 2. Introduce la clave privada del monedero creador

Pega la clave privada en «Clave privada del monedero que crea la liquidez» (64 caracteres hexadecimales, con o sin 0x).

Debajo verás la **dirección** y el **saldo de BNB** de esa clave. El pool, la comisión de la plataforma y el gas de las compras del propio monedero creador salen de ese saldo, así que debe ser suficiente.

{% hint style="danger" %}
Usa un monedero nuevo solo para crear el pool, nunca uno donde guardes fondos a largo plazo; la clave privada solo se firma en local, no se sube ni se guarda.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>Introduce la clave privada y la página muestra la dirección y el saldo de BNB</p></figcaption></figure>

### 3. Rellena los parámetros de liquidez

* **TokenA**: la moneda de cotización, WBNB por defecto; elige otra habitual en el desplegable o pega directamente su contrato ERC-20.
* **Cantidad de TokenA**: cuánto de la moneda de cotización entra en el pool.
* **Dirección de TokenB**: el contrato de tu token.
* **Cantidad de TokenB**: cuántos de tus tokens entran en el pool.

Las dos cantidades fijan el precio de apertura: `cantidad de TokenA ÷ cantidad de TokenB` es el precio inicial. Al rellenarlas, la página muestra el símbolo, los decimales y el saldo del monedero.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>Rellena las direcciones y las cantidades de TokenA y TokenB</p></figcaption></figure>

### 4. Configura el interruptor de trading (opcional)

Si el contrato de TokenB tiene un método sin parámetros del tipo «abrir trading» (por ejemplo `openTrading`), marca «Interruptor de trading» e indica el nombre del método. Se llamará después de crear el pool, así no tendrás que abrir el trading a mano.

Si no sabes si TokenB tiene ese método, déjalo sin marcar.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>Interruptor de trading: llama al método sin parámetros de TokenB tras crear el pool</p></figcaption></figure>

### 5. Importa o genera los monederos de compra

En «Parámetros de compra · Caja de herramientas» pulsa «Generar monederos» o «Importar monederos»:

* El importe de compra de cada monedero se escribe directamente en la columna «Importe de compra» de la tabla, fila por fila;
* Si todos compran lo mismo, usa «Importe de compra unificado» + «Aplicar a todos»;
* Reserva unos 0,001 BNB de gas en cada monedero;
* La comisión de la plataforma y el coste de crear el pool los paga el monedero creador de arriba; los de la tabla solo asumen su compra y su gas.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>Genera 3 monederos de compra y rellena el importe de cada fila</p></figcaption></figure>

### 6. Pulsa «Confirmar»

Revisa el «Total de comisiones» (0,005 BNB por dirección) y el total de compras, y pulsa «Confirmar».

La página simula primero todo el paquete: si alguna transacción falla, se detiene sin gastar nada. Si la simulación pasa, firma en local y envía en este orden:

1. La comisión de la plataforma;
2. La aprobación de TokenB (si hace falta);
3. La creación del pool V2;
4. La primera compra de cada monedero.

Si todo va bien, el «Estado» muestra **En cadena** y debajo aparece cada transacción del paquete (con 3 monederos, 6 en total); puedes abrir cada hash en el «Explorador de bloques».

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Pool y compras completados: comisión, pool y compras empaquetados en el mismo bloque</p></figcaption></figure>

## Resultado y avisos

* El pool y la primera compra de cada monedero se empaquetan, en lo posible, en el mismo bloque para conseguir una posición de compra más temprana; esto reduce la diferencia de tiempo, no garantiza comprar al precio más bajo.
* Comisión de la plataforma: 0,005 BNB por dirección, la paga el monedero creador; cada monedero de compra reserva además gas.
* Antes de crear el pool se simula todo el paquete: si algo falla se detiene sin gastar; solo se envía si la simulación pasa.
* Las claves privadas solo se firman en local, nunca se suben al servidor. Usa monederos nuevos y cámbialos al terminar.
* La página admite la red principal y la red de prueba de BNB Chain, pero la red de prueba no ofrece el empaquetado real en un mismo bloque; para emitir de verdad, usa la red principal.

## Preguntas frecuentes

### P: ¿Por qué falla la compra simultánea al crear el pool?

**R:** Lo habitual es que el monedero creador no tenga BNB suficiente para la comisión, el pool y el gas, o que a algún monedero de compra le falte BNB. La página indica qué transacción falló; la fase de simulación no gasta dinero.

### P: ¿Cómo se calcula la comisión?

**R:** 0,005 BNB por dirección, la paga el monedero creador; el gas del pool y el de cada monedero de compra van aparte. Se admiten hasta 46 monederos.

### P: ¿Hay una proporción obligatoria para las cantidades del pool?

**R:** No hay límite. `cantidad de TokenA ÷ cantidad de TokenB` es el precio inicial; ajústalo según tu modelo económico y el precio de apertura que esperas.

### P: ¿Es obligatorio rellenar el interruptor de trading?

**R:** Solo si el contrato de TokenB tiene un método sin parámetros para abrir el trading; si no lo tiene, déjalo vacío y no afecta al pool ni a las compras.

### P: ¿La página funciona en la red de prueba?

**R:** Admite la red principal y la de prueba de BNB Chain, pero para emitir de verdad usa la principal; la red de prueba no tiene empaquetado real en el mismo bloque y el comportamiento puede variar.

### P: ¿Son seguras las claves privadas?

**R:** Solo se firman en local y nunca se suben al servidor. Usa un monedero nuevo y cámbialo al terminar de crear el pool.

## Conecta con GTokenTool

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
