---
description: Compra un token de pump.fun con varios monederos importados en el mismo Jito Bundle.
---

# Compra en un clic en Pump

La «compra en lote con monederos importados» permite que varios monederos compren juntos a través de una ruta en el mismo Jito Bundle. La página indica: Pump pool interno y PumpSwap hasta unos **10** monederos, Raydium unos **15**; comisión **0,005 SOL por monedero** (0,001 con membresía) que, junto con la propina de Jito, paga el **primer monedero importado**; slippage fijo del 100 %.

## Videotutorial

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), en **Solana Mainnet**.
2. El contrato del token a comprar y los monederos importados.
3. En cada monedero, según la guía: importe de la fila × 1,01 más unos 0,007 SOL de gas; el primero debe cubrir además la comisión total y la propina de Jito.
4. **Comisiones (manda la página)**: **0,005 SOL**; propina por defecto **0,0001** / rápida **0,0003** / máxima **0,0008** SOL.

## Pasos

### 1. Abre la página

Abre [https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

El título es «Compra en lote con monederos importados». Pulsa **Connect**.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="Página"><figcaption><p>Sin conectar: token, monederos y propina</p></figcaption></figure>

### 2. Indica el token

En «01 Token a comprar», con «Elige o introduce la dirección del token», indica o elige el token.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Token"><figcaption><p>Elige o introduce el token</p></figcaption></figure>

### 3. (Opcional) Comprar a una dirección concreta

«Comprar el token a una dirección concreta (opcional)»: los tokens van a esa dirección; si se deja vacío, van a la cuenta correspondiente. Puedes usar «Monedero actual» según la página.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Destino"><figcaption><p>Opcional; si se deja vacío, compra a cada monedero importado</p></figcaption></figure>

### 4. Importa monederos e indica los importes

En «02 Lista de monederos» pulsa «Importar monedero». Vacío avisa. La tabla muestra #, dirección, saldo SOL, cantidad y acciones. El resumen da direcciones, saldo SOL y total a comprar.

{% hint style="warning" %}
La clave solo se usa para firmar en local. No la envíes a nadie. Tras importar, refresca para revisar saldos y rellena la cantidad de cada fila.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Monederos"><figcaption><p>Importa y rellena cada fila; sin importar, la lista está vacía</p></figcaption></figure>

### 5. Propina y envío

En «03 Propina de aceleración» elige por defecto / rápida / máxima o personalizada. Sin conectar, el botón es **Connect**; al conectar, revisa el total y envía, confirmando en el monedero. Si el bundle no entra, según la guía no se cobran comisión ni propina.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Propina"><figcaption><p>Elige el nivel; la comisión es 0,005 SOL</p></figcaption></figure>

## Resultado y avisos

* Todas las compras van como un Jito Bundle: todo o nada.
* El primer monedero importado debe cubrir comisión × monederos, propina y el alquiler de cuentas si se indica destino.
* Cada monedero puede comprar una cantidad distinta; con filas vacías normalmente no se envía.
* La página distingue si el token sigue en la curva o ya está en PumpSwap; uno en migración puede no comprarse.

## Preguntas frecuentes

### P: ¿Cuánto SOL necesita cada monedero?

**R:** La guía dice al menos importe de la fila × 1,01 más 0,007 SOL de gas. El primero paga además comisión y propina.

### P: ¿Todos compran lo mismo?

**R:** No; cada monedero tiene su campo de cantidad.

### P: ¿Cuántos monederos caben?

**R:** La introducción y la guía dicen 10 en Pump interno y PumpSwap, y 15 en Raydium. Manda la página.

### P: Si falla el bundle, ¿se cobra comisión y propina?

**R:** Según la página, comisión y propina van dentro del paquete; si no entra, no se cobran. Solo las transacciones que entran pagan su red.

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
> La información anterior es solo orientativa; GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. Los activos virtuales son muy volátiles e invertir o operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**
