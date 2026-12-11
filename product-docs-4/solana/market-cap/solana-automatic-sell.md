---
hidden: true
---

# 📤 Venta automática en Solana

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Las claves privadas de los monederos que van a operar.
4. Los tokens necesarios.
5. SOL para el gas.

## Avisos

1. El bot es de **ruta única**: en un pool de SOL solo se opera con SOL.
2. Admite todos los tipos de pool.
3. Al abrir, el precio es inestable; a menudo hay que **subir el slippage**.
4. La mayoría de fallos son: saldo insuficiente (parámetros), transacción caducada (nodo lento), no seguir el flujo (operar sin consultar el pool) o gas bajo.
5. Las claves no se guardan en la plataforma; todo se ejecuta en el frontend. Si te preocupa, usa monederos nuevos.

## Pasos

### 1. Conecta el monedero

Abre [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell), pulsa conectar arriba a la derecha y elige Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Indica el token

Busca por el contrato y elige el token objetivo.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Después elige la moneda base.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. Consulta el ID del pool

Baja al registro: verás el ID del pool y el precio actual. «Vaciar registro» lo borra; para volver a confirmar el ID, pulsa «Consultar pool».

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. Configura los parámetros

**Modo:** comprar y vender; solo vender.

**Importe:** cuatro opciones.

* Todo: compra todo de una vez, sin precio ni slippage.
* Aleatorio: compra al azar dentro del rango.
* Fijo: compra una cantidad fija de SOL.
* Porcentaje aleatorio: compra al azar dentro de un rango de porcentaje.

**Cantidad de venta (%):** porcentaje del importe a vender.

**Variación de precio (%):** precio de venta. **Comprar y vender:** si es 2 % y compras a 100, vende a 102. **Solo vender:** con precio actual 100 y variación 2 %, todos venden a 102. <mark style="color:purple;">Si no se alcanza el precio dentro del tiempo de venta, se vende al precio del momento de expirar.</mark>

**Tiempo de venta:** segundos entre la compra y la venta.

**Intervalo:** segundos entre monederos.

**Slippage:** desviación máxima por operación; en tokens nuevos, súbelo.

**RPC:** el nodo por defecto es público y lento; si necesitas más velocidad, indica tu nodo RPC.

**PUMP no puede consultar pool:** activa esta opción cuando PUMP no encuentre el pool.

**Elegir DEX automáticamente:** si conoces el DEX, elígelo a mano; si no, activa esta opción. <mark style="color:purple;">Si con el DEX manual falla, cambia a automático y reintenta.</mark>

**Gas:** más gas, en principio más rápido.

* Por defecto: 500.000 extra, unos 0,000175 SOL.
* Rápido: 1.000.000 extra, unos 0,00035 SOL.
* Otro: personalizado.

{% hint style="warning" %}
Si el nodo no cumple los requisitos de hilos, compra un nodo dedicado.

Si pulsas «Detener» y el hilo no para, pulsa varias veces; «vender todo» lo detiene automáticamente.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Importa monederos y ajusta

Importa los monederos y consulta saldos; «Refrescar monederos» actualiza, «Eliminar» borra uno y «Vender» vende desde un monedero. Rellena «Variación de precio» y «Tiempo de venta». <mark style="color:purple;">Si ya lo configuraste arriba, puedes no repetirlo: todos usan esos parámetros, o puedes ajustar cada monedero por separado.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Empieza el lote

El registro es en tiempo real.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | Herramientas de Solana: crear tokens, airdrops y bots**_](https://sol.gtokentool.com)

**Seguro, abierto y la experiencia todo en uno más cómoda para los usuarios de Solana.**

Comunidad de GTokenTool:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)

<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;"> se reserva el derecho de modificar, cambiar o cancelar este anuncio sin previo aviso. La información es solo orientativa; no recomienda ni garantiza ningún activo virtual, producto o promoción. Los activos virtuales son muy volátiles; invierte con prudencia.</mark>_
