---
description: "El modo «bajada» de la página de capitalización, con la opción multihilo en ajustes avanzados."
---

# Bajada rápida multihilo

«Bajada» es un modo de la página de «capitalización»; «multihilo» es una opción de sus «ajustes avanzados». No son herramientas aparte. Elegir el par, importar monederos y ver el registro está en [Bot de capitalización](jup-volume-bot.md). También puedes entrar por [Raydium](raydium-volume-bot.md) y elegir «bajada».

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Elige antes token, moneda base y DEX, e importa monederos. Bajar es vender: los monederos necesitan el token objetivo y SOL para las comisiones.
3. Misma comisión: 0,001 SOL por transacción, 0,0001 con membresía; además red, prioridad, centro y slippage.
4. Mantén la página abierta.
5. «Vender todo» en la lista es otro botón, para vender el token de los monederos elegidos; este artículo explica el modo «bajada».

## Pasos

### 1. Entra y prepara token y monederos

Abre [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) o la [entrada de Raydium](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0). Pulsa **Connect** y confirma **Solana Mainnet**. Las capturas están vacías.

Elige token y moneda base, el DEX y «Importar monedero». Los pasos completos están en [Bot de capitalización](jup-volume-bot.md).

### 2. Elige «bajada» y el importe

En «Modo» pulsa «bajada». El importe por defecto es «fijo» 1000, sin sufijo SOL en la captura; también puedes elegir «todo», «aleatorio» o «porcentaje aleatorio». Rellena la cantidad que quieres vender; no tomes 1000 como un valor aplicable a todos los tokens.

No hay «precio objetivo», ni RaydiumV2, RaydiumV3 ni «tipo de pool».

Intervalo 0–1 s, slippage 10 %, GAS «por defecto» 500.000. Avanzados cerrados: multihilo, varios tokens y rondas. La ayuda dice: «Las funciones opcionales están aquí, cerradas por defecto; si no las necesitas, no las toques».

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Bajada"><figcaption><p>Elige bajada; importe fijo 1000 por defecto y multihilo cerrado</p></figcaption></figure>

### 3. Para varias transacciones a la vez, activa «multihilo»

Al abrirlo, avanzados muestra «1 activada». Aparecen «Multihilo (varias transacciones a la vez)», 4 por defecto, y «Intervalo entre tareas (s)», 3–4 por defecto. La ayuda indica que varios workers toman monederos al azar y ejecutan con intervalos aleatorios.

Si no necesitas varias a la vez, déjalo cerrado.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Multihilo"><figcaption><p>Multihilo activado: 4 a la vez, intervalo 3–4 s</p></figcaption></figure>

### 4. Pulsa «Iniciar» y mantén la página abierta

En el registro pulsa «Iniciar» y, para parar, «Detener». Sin token, el precio puede ser $ NaN. A la derecha, «Comisión: 0,001 SOL». Mantén la página abierta.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Registro"><figcaption><p>Pulsa «Iniciar». Comisión 0,001 SOL</p></figcaption></figure>

## Resultado y avisos

* «Bajada» y «multihilo» están en la misma página, no son herramientas aparte.
* La bajada actual no tiene «precio objetivo», ni RaydiumV2/V3 ni «tipo de pool».
* 0,001 SOL por transacción, 0,0001 con membresía; además red, prioridad, centro y slippage.
* Mantén la página abierta; al cerrarla no hay servidor operando.
* Cada operación es real; revisa cantidad, slippage y saldo antes de iniciar.

## Preguntas frecuentes

### P: ¿Qué unidad tiene el 1000 por defecto?

**R:** Es «fijo» 1000 sin sufijo SOL en la captura. Rellena la cantidad real que quieres vender; no lo tomes como valor por defecto universal. También puedes usar «todo», «aleatorio» o «porcentaje aleatorio».

### P: ¿Cuánto es el multihilo por defecto?

**R:** Al abrirlo, 4 transacciones a la vez y un intervalo de 3–4 s. Si no lo necesitas, déjalo cerrado.

### P: ¿«Vender todo» y «bajada» son lo mismo?

**R:** No. «Vender todo» es un botón de la lista que vende el token de los monederos elegidos. «Bajada» es un modo que ajusta importe e intervalo y puede usar multihilo.

### P: ¿Comisión y cierre de página?

**R:** 0,001 SOL por transacción, 0,0001 con membresía, más red, prioridad, centro y slippage. Al salir, la tarea se detiene.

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
