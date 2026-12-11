---
description: "Accede al mismo gestor de capitalización desde Raydium; el DEX por defecto es Raydium AMM."
---

# Bot de capitalización de Raydium

La entrada de Raydium abre la misma herramienta de «capitalización»; solo cambia la navegación de la izquierda a Raydium, el panel derecho a «Este módulo · zona Raydium» y el DEX por defecto a Raydium AMM. El título sigue siendo «Capitalización», y los cuatro modos, la lista de monederos y el registro son los mismos que en la entrada de Jup. La explicación completa de pares, modos y comisiones está en [Bot de capitalización](jup-volume-bot.md).

## Vídeo

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. La dirección del token objetivo y los monederos que ejecutan las operaciones.
3. Los monederos importados necesitan SOL para la comisión de la plataforma, la red y la prioridad; al comprar, también la moneda base.
4. Comisiones iguales que en Jup: 0,001 SOL por transacción de monedero, 0,0001 SOL con membresía; además red, prioridad, comisión del centro y slippage.
5. Mantén la página abierta durante la ejecución.

## Pasos

### 1. Entra en capitalización desde Raydium

Abre [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

Confirma que la navegación izquierda es Raydium, el panel derecho es «Este módulo · zona Raydium» y «Selección de DEX» es Raydium AMM. Pulsa **Connect** y confirma **Solana Mainnet** y el idioma. Las capturas están en estado vacío.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Entrada de Raydium"><figcaption><p>El título sigue siendo capitalización; por defecto, Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Par de tokens"><figcaption><p>Mismo par que en Jup; por defecto, Raydium AMM</p></figcaption></figure>

No hay controles RaydiumV2, RaydiumV3 ni «tipo de pool». Para cambiar de pool dentro de Raydium, elige Raydium AMM, Raydium CPMM o Raydium CLMM en «Selección de DEX». La lista completa de 11 opciones y la incoherencia entre «Raydium Auto» y el desplegable están en [Bot de capitalización](jup-volume-bot.md).

### 2. Elige el par, importa monederos y elige el modo

Igual que en el tutorial principal: elige el token objetivo y la moneda base, pulsa «Importar monedero» en la lista y elige subir, bajar, generar volumen o volumen anti-sándwich. También aplica el aviso «Uso imprescindible»: no pongas un slippage muy alto ni compres demasiado rápido; si hay varios pools, elige el DEX correspondiente.

### 3. Pulsa «Iniciar» y mantén la página abierta

El registro tiene «Iniciar», «Detener», «Vaciar registro» y «Consultar pool»; a la derecha se muestra «Comisión: 0,001 SOL». Tras iniciar, deja la página abierta; para parar, «Detener».

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Registro"><figcaption><p>Mismo registro que en Jup; comisión 0,001 SOL</p></figcaption></figure>

## Resultado y avisos

* Es la entrada de Raydium de la misma herramienta, no otro producto. El DEX por defecto es Raydium AMM, no PumpFun AMM.
* No hay controles RaydiumV2, RaydiumV3 ni «tipo de pool».
* 0,001 SOL por transacción de monedero, 0,0001 SOL con membresía; además red, prioridad, centro y slippage.
* Mantén la página abierta. Cada operación es real.

## Preguntas frecuentes

### P: ¿A dónde apunta la antigua marketManagement?

**R:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` redirige a la entrada de Jup `https://sol.gtokentool.com/zh-CN/market/jupMarket`. Para entrar por Raydium con Raydium AMM por defecto, usa `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`.

### P: ¿Se puede elegir Raydium V2 o V3?

**R:** Ahora no hay controles RaydiumV2, RaydiumV3 ni «tipo de pool»; elige Raydium AMM, Raydium CPMM o Raydium CLMM en «Selección de DEX».

### P: ¿Comisiones y modos son los mismos que en Jup?

**R:** Sí. Los cuatro modos, la lista, el registro y las comisiones están en la misma página. Consulta [Bot de capitalización](jup-volume-bot.md).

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
