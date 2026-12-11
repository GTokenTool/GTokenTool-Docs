---
description: Pasos completos del bot de capitalización de Pump.fun
hidden: true
---

# Bot de capitalización de Pump.fun

El bot de Pump.fun es un sistema que opera y hace lotes en el pool interno de pump.fun, comprando y vendiendo según el precio objetivo. Gestiona varias cuentas, ejecuta lotes con eficiencia y reduce costes y tiempo.

## Vídeo

{% embed url="https://youtu.be/wwexq1wDYP0" %}

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Las claves privadas de los monederos que van a operar.
4. Los tokens necesarios para el lote.
5. SOL para el gas.

## Avisos

1. El bot es de **ruta única**: en un pool de SOL solo se opera con SOL.
2. Hoy admite pools de pump.
3. Al abrir, el precio es inestable; a menudo hay que **subir el slippage**.
4. La mayoría de fallos son: saldo insuficiente (revisa parámetros), transacción caducada (nodo lento), no seguir el flujo (por ejemplo, operar sin consultar el pool) o gas bajo.
5. Las claves no se guardan en la plataforma; todo se ejecuta en el frontend. Si te preocupa, usa monederos nuevos.

## Pasos

### 1. Conecta el monedero

Abre [https://sol.gtokentool.com/zh-CN/market/pumpMarket](https://sol.gtokentool.com/zh-CN/market/pumpMarket), pulsa conectar arriba a la derecha y elige Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-33-41.png" alt=""><figcaption></figcaption></figure>

### 2. Indica el token

Busca por el contrato y elige el token objetivo.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-36-33.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-13.png" alt=""><figcaption></figcaption></figure>

### 3. Consulta el precio actual del pool

Baja al registro: verás el precio actual. «Vaciar registro» lo borra; para volver a consultar el precio, pulsa «Consultar pool».

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-38-28.png" alt=""><figcaption></figcaption></figure>

### 4. Importa los monederos

Importa los monederos y consulta saldos; «Refrescar monederos» actualiza. «Eliminar todos» los borra. Marca monederos y pulsa «Vender todo» para vender todo el token objetivo de los seleccionados. «Eliminar» borra uno; «Vender» vende todo el token de ese monedero. El icono de refresco junto al token actualiza su saldo.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-39-42.png" alt=""><figcaption></figcaption></figure>

### 5. Ajusta los parámetros

**Modo:** subir → comprar; bajar → vender; volumen → comprar y vender al azar.

**Precio objetivo:** al subir, <mark style="color:purple;">debe ser mayor que el actual</mark>; al bajar, <mark style="color:purple;">menor</mark>.

**Importe:** al subir, el SOL gastado; al bajar, la cantidad de tokens a vender.

* **Todo:** vende todo de una vez, sin precio ni slippage.
* **Aleatorio:** compra/vende al azar dentro del rango.
* **Fijo:** compra una cantidad fija de SOL o vende una cantidad fija de tokens.

**Probabilidad de compra/venta (%):** en volumen.

**Importe de compra:** rango de SOL.

**Porcentaje de venta (%):** porcentaje de tokens.

**Umbral mínimo de venta:** cuánto token debe quedar para dejar de vender y solo comprar.

**Intervalo:** segundos entre compras o ventas.

**Slippage:** desviación máxima por operación; en tokens nuevos, súbelo.

**Gas:** más gas, en principio más rápido.

* Por defecto: 500.000 extra, unos 0,000175 SOL.
* Rápido: 1.000.000 extra, unos 0,00035 SOL.
* Otro: personalizado.

**Rondas:** número de operaciones; al alcanzarlo se detiene solo. Todos los monederos una vez = una ronda.

**Multihilo:** los monederos compiten; que falle uno nuevo es normal y se corrige tras una ronda.

{% hint style="warning" %}
Si el nodo no cumple los requisitos de hilos, compra un nodo privado.

Si al pulsar detener el hilo no para, pulsa varias veces; «vender todo» lo detiene automáticamente.
{% endhint %}

Parámetros del modo subida:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-41-57.png" alt=""><figcaption></figcaption></figure>

Modo bajada:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-49-31.png" alt=""><figcaption></figcaption></figure>

Modo volumen:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-51-18.png" alt=""><figcaption></figcaption></figure>

### 6. Empieza el lote

Marca monederos y pulsa «Iniciar»; el registro es en tiempo real. Al terminar, pulsa «Ver hash» y ábrelo en [Solscan](https://solscan.io/), o refresca el token para ver si funcionó.

Ejemplo con modo subida:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-47-29.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Nota:** el bot opera sobre todo tokens del pool interno de PUMP. Si el token ya saltó a Raydium, usa el otro bot y elige Raydium AMM.
{% endhint %}

## Preguntas frecuentes

### P: ¿Por qué no encuentra mi pool?

**R:** No admite Token2022; puede que no encuentre el pool de ese tipo.

### P: Con varios monederos, ¿las rondas son por monedero o totales?

**R:** Son el total. Cada monedero compra y vende una vez cuenta como una. Se rotan todos hasta alcanzar el total.

### P: ¿Sirve para sniping?

**R:** El bot es para que el proyecto controle el mercado, no para sniping. Puede operar, pero no es un bot rápido tipo PEPE BOT.

### P: ¿Cuántos monederos puedo importar?

**R:** Para estabilidad, mejor menos de 100 a la vez.

### P: ¿La plataforma obtiene mi clave privada?

**R:** Nunca; no se guardan en la plataforma y todo se ejecuta en el frontend. Si te preocupa, usa monederos nuevos.

[_**GTokenTool | Herramientas de Solana: crear tokens, airdrops y bots**_](https://sol.gtokentool.com)

**Seguro, abierto y la experiencia todo en uno más cómoda para los usuarios de Solana.**

Comunidad de GTokenTool:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)

<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;"> se reserva el derecho de modificar, cambiar o cancelar este anuncio sin previo aviso. La información es solo orientativa; no recomienda ni garantiza ningún activo virtual, producto o promoción. Los activos virtuales son muy volátiles; invierte con prudencia.</mark>_
