---
description: Compra tokens directamente en las direcciones indicadas; no pasan antes por el monedero de fondos.
---

# Compra dirigida

La compra dirigida compra el token directamente en las direcciones que indiques, una por línea, sin pasar antes por el monedero de fondos. Se paga con SOL, USDC o USDT y eliges el centro de negociación. Cada compra cuesta 0,001 SOL de servicio, incluido en la transacción. Tras intentar cada dirección de la lista una vez, se detiene.

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. La dirección del token y las direcciones que lo reciben (una por línea).
3. Un monedero de fondos. En «Monedero de fondos» se importa con «clave privada»; no hay botón «importación local». No envíes la clave a nadie ni la expongas en capturas.
4. En el monedero de fondos, suficiente moneda de pago (SOL por defecto, también USDC o USDT) y SOL para la comisión de 0,001, la red y el alquiler de cuentas nuevas.
5. La antigua `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` redirige a la entrada actual.

## Pasos

### 1. Entra y confirma la red

Abre [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

Pulsa **Connect** y confirma **Solana Mainnet**. Las capturas están vacías.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Compra dirigida"><figcaption><p>Entra; conecta y confirma Solana Mainnet</p></figcaption></figure>

### 2. Indica el token, la moneda de pago y el DEX

En «01 Token a comprar» escribe la dirección; el marcador es «Introduce la dirección del token».

Moneda de pago: SOL nativo (por defecto), USDC o USDT.

«Selección de DEX» es Raydium CLMM por defecto. El desplegable tiene 10 opciones: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump oficial, PumpFun Swap, BoopFun, Moonit, Meteora (Believe) y Orca. La ayuda puede escribir Pump.fun o Boop.fun; manda la etiqueta del menú. Al elegir un DEX, «Ruta actual» muestra de la moneda de pago al token objetivo con la insignia del centro.

La ayuda indica que el slippage es fijo del 10 % (1000 bps); esta página no tiene campo para cambiarlo.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Pago y DEX"><figcaption><p>Pago SOL; DEX Raydium CLMM. Primera parte del menú</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="DEX 2"><figcaption><p>Segunda parte: PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca</p></figcaption></figure>

### 3. Importa el monedero de fondos

En «02 Monedero de fondos» el campo es «Clave privada», con insignia «sin importar» y marcador «Introduce la clave privada en Base58». «Leer monedero» no está disponible hasta importar. Después ves dirección, saldo SOL y saldo TOKEN.

Escribe la clave solo en la página oficial y no la envíes a nadie. La captura mantiene el estado sin importar.

Todos los costes los paga el monedero de fondos: 0,001 por compra, red y el alquiler si la dirección no tiene cuenta del token.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Monedero de fondos"><figcaption><p>Importa con «Clave privada». Sin importar, «Leer monedero» está desactivado</p></figcaption></figure>

### 4. Indica las direcciones de compra

En «03 Parámetros de compra», en «Direcciones donde comprar el token», una por línea; el marcador es «Una dirección por línea». Abajo se muestra «una por línea · número sin duplicados», con 0 en el estado vacío.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Destinos"><figcaption><p>Una dirección por línea; abajo, el número sin duplicados</p></figcaption></figure>

### 5. Configura el importe

Por defecto, «Importe de compra · aleatorio» está cerrado y «Importe de compra» es 0,00001 SOL (fijo). Cámbialo según lo que necesites, salvo que quieras comprar tan poco.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Importe fijo"><figcaption><p>Aleatorio cerrado; importe 0,00001 SOL</p></figcaption></figure>

Para importes aleatorios, activa «Importe de compra · aleatorio» y rellena «Mínimo» y «Máximo». La ayuda indica que el aleatorio se sortea una sola vez: en esta ronda todas las direcciones usan el mismo número; para cantidades exactas, usa importe fijo.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Importe aleatorio"><figcaption><p>Activa el aleatorio y define mínimo y máximo</p></figcaption></figure>

### 6. Pulsa «Iniciar» y consulta el registro

En «04 Parámetros de ejecución» el botón es «Iniciar» y a la derecha «Comisión 0,001 SOL». El registro tiene #, hora, dirección y HASH. El estado vacío indica que cada ejecución aparecerá con monedero, hora y hash.

Al iniciar, compra dirección a dirección, en orden; tras la última se detiene solo. También puedes parar a mitad. Si una falla, se registra y se sigue con la siguiente. Mantén la página abierta hasta terminar.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Registro"><figcaption><p>Pulsa «Iniciar». Comisión 0,001 SOL; el registro está vacío</p></figcaption></figure>

## Resultado y avisos

* El token se compra directamente en las direcciones indicadas, sin pasar por el monedero de fondos.
* 0,001 SOL por compra, incluido en la transacción, más la red; si la dirección no tiene cuenta del token, el alquiler lo paga el monedero de fondos.
* El slippage es fijo del 10 % (1000 bps); no se puede cambiar aquí.
* No envíes la clave del monedero de fondos a nadie ni la expongas en capturas.
* Mantén la página abierta durante la tarea; cada operación es real.

## Preguntas frecuentes

### P: ¿Cómo se cobra?

**R:** 0,001 SOL por compra, incluido en la transacción, más la red; si la dirección no tiene cuenta del token, el alquiler lo paga el monedero de fondos.

### P: ¿Con qué se paga y qué DEX hay?

**R:** SOL, USDC o USDT (SOL por defecto). DEX: Raydium AMM, Raydium CPMM, Raydium CLMM (por defecto), Bonk, Pump oficial, PumpFun Swap, BoopFun, Moonit, Meteora (Believe) y Orca. Slippage fijo del 10 %.

### P: ¿Hay botón «importación local»?

**R:** No. En la zona del monedero de fondos están «Clave privada», la insignia «sin importar», el marcador Base58 y «Leer monedero» desactivado hasta importar.

### P: Con importe aleatorio, ¿cada dirección recibe una cantidad distinta?

**R:** No. El rango se sortea una vez antes de la primera compra y todas usan ese número. Para cantidades exactas, usa importe fijo.

### P: ¿Y si falla una dirección?

**R:** Se marca como fallo en el registro y se sigue con la siguiente. La ronda termina al acabar la última o si la paras.

### P: ¿Se sube la clave del monedero de fondos?

**R:** Escríbela solo en la página oficial y no la envíes a nadie.

## Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para ver las novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación en GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutoriales**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de riesgo y exención de responsabilidad**
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo, sin previo aviso.
>
> La información anterior es solo orientativa; GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. Los activos virtuales son muy volátiles e invertir o operar con ellos conlleva un riesgo elevado. **Invierte con precaución.**
