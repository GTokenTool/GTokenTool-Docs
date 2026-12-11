---
description: "En la página de capitalización, elige el par y el DEX, importa monederos y ejecuta lotes en modo subida, bajada, volumen o anti-sándwich."
---

# Bot de capitalización

La capitalización permite predefinir y ejecutar órdenes automáticamente en el DEX elegido y en lote. Los tutoriales de volumen anti-sándwich y bajada multihilo, y la entrada de Raydium, abren la misma página de «capitalización»; solo cambia el DEX por defecto o el modo explicado.

Este artículo entra por «capitalización», donde el DEX por defecto es PumpFun AMM, y usa «subida» como ejemplo completo. Los demás están enlazados al final.

## Vídeo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. La dirección del token. La moneda base (de valor) es SOL por defecto.
3. Los monederos que operan, añadidos con «Importar monedero». No envíes claves a nadie ni las expongas.
4. Los monederos importados necesitan SOL para comisión, red y prioridad; al comprar, la moneda base.
5. Comisión: 0,001 SOL por transacción de monedero, 0,0001 SOL con membresía; además red, prioridad, centro y slippage. El monedero conectado valida la membresía y muestra saldos; firma el importado.
6. Mantén la página abierta. Al cerrar la pestaña, no hay servidor que siga operando.

## Pasos

### 1. Entra y confirma la red

Abre [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

La navegación izquierda es «capitalización» y el panel derecho «Este módulo · capitalización». El título es «Capitalización» y el DEX por defecto PumpFun AMM. La antigua `https://sol.gtokentool.com/zh-CN/market/marketManagement` redirige aquí.

Pulsa **Connect** y confirma **Solana Mainnet**. Las capturas están vacías.

Arriba hay «Capitalización», «Historial de ejecución» y «Pantalla completa»; debajo, «Informe de datos» (se actualiza cada 40 s) y «Validar saldo».

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Capitalización"><figcaption><p>Entra por capitalización; conecta y confirma Solana Mainnet</p></figcaption></figure>

### 2. Elige el par y el DEX

En «Par de tokens» (01) pulsa «Elegir token objetivo». «Moneda base (de valor)» es SOL por defecto; al pulsarla aparece una ventana con SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1 y ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Par"><figcaption><p>Elige token objetivo y moneda base; por defecto, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Moneda base"><figcaption><p>Moneda base: SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

«Selección de DEX» es PumpFun AMM por defecto. El desplegable tiene 11 opciones: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca y Believe. No hay Letsbonk, Raydium Auto, RaydiumV2 ni RaydiumV3, ni un control de «tipo de pool».

La ayuda menciona que Raydium Auto elige entre AMM v4 / CPMM / CLMM, pero esa opción no está en el desplegable. Las preguntas frecuentes indican que al operar varios tokens a la vez deben usar el mismo tipo de pool.

Debajo del par está el aviso «Uso imprescindible»: no pongas el slippage de compra demasiado alto ni compres demasiado rápido, o te pueden atacar bots sándwich; si hay varios pools, elige el DEX correcto. La plataforma no responde de pérdidas por configuración o pool incorrectos. Manda la página.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="DEX 1"><figcaption><p>Primera parte: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="DEX 2"><figcaption><p>Segunda parte: PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Importa monederos

En «Lista de monederos» (06) hay «Importar monedero», «Refrescar monederos», «Eliminar todos», «Vender todo», «Transferir» y «Recolectar». La tabla muestra #, dirección, saldo SOL, acciones, compra y venta. El estado vacío avisa; abajo se ven importados y marcados.

«Vender todo» vende el token objetivo de los monederos elegidos. Conviene refrescar antes de usar. No pegues claves en tutoriales ni chats.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Monederos"><figcaption><p>Pulsa «Importar monedero». Sin importar, la lista está vacía</p></figcaption></figure>

### 4. Los cuatro modos y los parámetros de «subida»

«Modo» (02) tiene: subida, bajada, volumen y volumen anti-sándwich. La entrada de Raydium usa los mismos.

* **Subida:** importe «fijo» 0,01 SOL por defecto; también «todo», «aleatorio» o «porcentaje aleatorio». Intervalo 0–1 s, slippage 10 %, GAS «por defecto» 500.000. Ajustes avanzados cerrados: multihilo, varios tokens a la vez, límite máximo de compra, rondas e «inmediato». No hay «precio objetivo».
* **Bajada:** importe «fijo» 1000 por defecto (sin sufijo SOL en la captura). Intervalo, slippage y GAS iguales. Avanzados: multihilo, varios tokens y rondas. Ver [Bajada rápida multihilo](market-cap-multi-threaded-rapid-market-dumping.md).
* **Volumen:** probabilidad de compra 50 %, de venta 50 %, importe 0,01–0,02 SOL, porcentaje de venta 40–60 %, umbral mínimo 1. Avanzados: multihilo, varios tokens y rondas.
* **Anti-sándwich:** importes como subida, por defecto 0,01 SOL. Avanzados: multihilo, varios tokens, token como comisión, préstamo flash y rondas. Ver [Volumen anti-sándwich](pump.fun-market-cap-anti-pinch-brush-amount.md).

La ayuda de avanzados dice: «Las funciones opcionales están aquí, cerradas por defecto; si no las necesitas, no las toques».

Este artículo usa «subida»: confirma el modo, revisa importe, intervalo, slippage y GAS, y abre los avanzados si hace falta.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Subida"><figcaption><p>Subida: 0,01 SOL fijo, 0–1 s, slippage 10 %, GAS 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Bajada"><figcaption><p>Vista del modo bajada; pasos completos en su tutorial</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="Volumen"><figcaption><p>Volumen: probabilidades, importe y porcentaje</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Anti-sándwich"><figcaption><p>Vista del modo anti-sándwich; pasos completos en su tutorial</p></figcaption></figure>

### 5. Pulsa «Iniciar» y consulta el registro

En «Registro de ejecución» (07) hay «Iniciar» y «Detener». Sin token, «precio actual» puede mostrar $ NaN. También hay «Vaciar registro» y «Consultar pool». A la derecha, «Comisión: 0,001 SOL».

Tras iniciar, deja la página abierta; para parar, «Detener». Los resultados aparecen en el registro.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Registro"><figcaption><p>Pulsa «Iniciar». Comisión 0,001 SOL. Sin token, el precio puede ser $ NaN</p></figcaption></figure>

## Resultado y avisos

* Las entradas de capitalización y Raydium y los tutoriales de anti-sándwich y bajada usan la misma página.
* 0,001 SOL por transacción de monedero, 0,0001 con membresía; además red, prioridad, centro y slippage.
* No pongas un slippage alto ni compres rápido, o te atacan bots sándwich. Con varios pools, elige el DEX correcto.
* Mantén la página abierta; al cerrarla no hay servidor que siga operando.
* Cada operación sale de tus monederos importados y deja registro público.
* La página y la ayuda actuales no mencionan Token2022, Ultra, GMGN, RPC ni slippage inteligente.

## Preguntas frecuentes

### P: ¿Hay que conectar monedero? ¿Basta importar la clave?

**R:** El conectado valida la membresía y muestra saldos; firma el importado. Este necesita SOL para red y prioridad y, al comprar, la moneda base. No envíes claves a nadie.

### P: ¿Cuánto cuesta una ronda?

**R:** 0,001 SOL por transacción de monedero, 0,0001 con membresía, más red, prioridad, centro y slippage. Manda la página.

### P: ¿Por qué no aparece Raydium Auto en el desplegable?

**R:** La ayuda lo menciona, pero no está en «Selección de DEX»; elige Raydium AMM, CPMM o CLMM.

### P: ¿Qué pasa al refrescar o cerrar?

**R:** El bucle vive en la página; al salir se detiene. Los parámetros y el historial quedan en local, pero no hay servidor operando.

### P: ¿Las operaciones son públicas?

**R:** Sí, cada una es un swap real con costes y registro público.

### P: ¿Cómo uso anti-sándwich, bajada, Bonk y Raydium?

**R:** Todo está en la misma página: [anti-sándwich](pump.fun-market-cap-anti-pinch-brush-amount.md), [bajada multihilo](market-cap-multi-threaded-rapid-market-dumping.md) y [Raydium](raydium-volume-bot.md). Bonk es una opción de «Selección de DEX», sin página propia.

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
