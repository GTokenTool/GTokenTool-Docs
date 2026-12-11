---
description: "Usa Bonk en la selección de DEX de la página de capitalización. No hay una interfaz Letsbonk aparte."
hidden: true
---

# Tokens Letsbonk con capitalización de Jup

Si el token que quieres operar está en Bonk, sigue usando la misma página de «capitalización»: en «Selección de DEX» elige «Bonk». El desplegable actual no tiene Letsbonk ni LetsBonk, ni existe una interfaz Letsbonk aparte.

Los pasos completos (par, monederos, cuatro modos, comisiones y registro) están en [Bot de capitalización](jup-volume-bot.md). Este artículo solo explica cómo llegar a Bonk.

## Vídeo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. La dirección del token y los monederos que operan. Confirma que el pool del token está en Bonk.
3. Misma comisión: 0,001 SOL por transacción, 0,0001 con membresía; además red, prioridad, centro y slippage.
4. Mantén la página abierta.

## Pasos

### 1. Entra en capitalización

Abre [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket). La navegación izquierda es «capitalización» y el DEX por defecto PumpFun AMM. También puedes entrar por [Raydium](raydium-volume-bot.md). Pulsa **Connect** y confirma **Solana Mainnet**. Las capturas están vacías.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Capitalización"><figcaption><p>Entra en capitalización; no es una interfaz Letsbonk</p></figcaption></figure>

### 2. Elige «Bonk» en la selección de DEX

Abajo en «Par de tokens» abre «Selección de DEX». Hay 11 opciones, incluida «Bonk», pero no Letsbonk. Lista: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca y Believe.

Con Bonk elegido, selecciona token y moneda base, importa monederos y configura subida, bajada, volumen o anti-sándwich. Los pasos son los del tutorial principal.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="DEX"><figcaption><p>Elige «Bonk». El menú no tiene Letsbonk</p></figcaption></figure>

### 3. Sigue el flujo normal

Revisa los parámetros y pulsa «Iniciar» en el registro, manteniendo la página abierta. Para subida, consulta [Bot de capitalización](jup-volume-bot.md); para anti-sándwich, [Volumen anti-sándwich](pump.fun-market-cap-anti-pinch-brush-amount.md); para bajada multihilo, [Bajada rápida multihilo](market-cap-multi-threaded-rapid-market-dumping.md).

## Resultado y avisos

* Bonk es solo una opción de «Selección de DEX», no un producto Letsbonk ni otra interfaz.
* 0,001 SOL por transacción, 0,0001 con membresía; además red, prioridad, centro y slippage.
* Si el token tiene varios pools, elige el DEX correcto; uno equivocado puede hacer fallar la operación o generar pérdidas.
* Mantén la página abierta; cada operación es real.

## Preguntas frecuentes

### P: ¿Hay un DEX llamado Letsbonk?

**R:** El desplegable dice «Bonk», no Letsbonk. Elige según la etiqueta del menú.

### P: ¿Cambian modos y comisiones al elegir Bonk?

**R:** No hay un conjunto distinto: los cuatro modos, la lista, el registro y las comisiones son iguales que en otros DEX; consulta [Bot de capitalización](jup-volume-bot.md).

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
