---
description: "El modo «volumen anti-sándwich» de la página de capitalización, con token como comisión y préstamo flash."
---

# Volumen anti-sándwich

«Anti-sándwich» es un modo de la página de «capitalización», no una URL aparte. Elegir el par, importar monederos, ajustar el intervalo y ver el registro es igual que en [Bot de capitalización](jup-volume-bot.md). Este artículo solo añade los campos propios del modo.

Puedes entrar por Jup [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) o por [Raydium](raydium-volume-bot.md) y elegir «anti-sándwich» en «Modo».

## Vídeo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Elige antes token, moneda base y DEX, e importa monederos según [Bot de capitalización](jup-volume-bot.md).
3. Los monederos importados necesitan SOL para comisión, red y prioridad; al comprar, la moneda base.
4. Misma comisión: 0,001 SOL por transacción, 0,0001 con membresía; además red, prioridad, centro y slippage.
5. Mantén la página abierta.

## Pasos

### 1. Entra y prepara el par, el DEX y los monederos

Abre [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) (DEX por defecto PumpFun AMM) o la [entrada de Raydium](raydium-volume-bot.md). Pulsa **Connect** y confirma **Solana Mainnet**. Las capturas están vacías.

Elige el token y la moneda base, el DEX y pulsa «Importar monedero». Las capturas y el detalle están en el tutorial principal.

### 2. Elige «anti-sándwich» y revisa los campos

En «Modo» pulsa «anti-sándwich». El importe es como en «subida»: 0,01 SOL «fijo» por defecto, o «todo», «aleatorio» y «porcentaje aleatorio». Intervalo 0–1 s, slippage 10 %, GAS «por defecto» 500.000.

La página sugiere bajar el GAS en anti-sándwich; si ya te han hecho sándwich, súbelo a 2–3 millones. Ajusta según la situación, no uses solo los valores por defecto.

Ajustes avanzados cerrados: multihilo, varios tokens, token como comisión, préstamo flash y rondas. «Token como comisión» y «préstamo flash» son las opciones extra frente a «subida». La ayuda dice: «Las funciones opcionales están aquí, cerradas por defecto; si no las necesitas, no las toques».

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Anti-sándwich"><figcaption><p>Elige anti-sándwich; en avanzados aparecen token como comisión y préstamo flash</p></figcaption></figure>

### 3. Pulsa «Iniciar» y mantén la página abierta

En el registro pulsa «Iniciar» y, para parar, «Detener». Sin token, el precio puede ser $ NaN. A la derecha, «Comisión: 0,001 SOL». Mantén la página abierta.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Registro"><figcaption><p>Pulsa «Iniciar». Comisión 0,001 SOL</p></figcaption></figure>

## Resultado y avisos

* «Anti-sándwich» es un modo de la misma página, no una herramienta ni URL aparte.
* No pongas un slippage alto ni compres rápido. Aunque uses token como comisión o préstamo flash, el riesgo depende del slippage y del importe.
* 0,001 SOL por transacción, 0,0001 con membresía; además red, prioridad, centro y slippage.
* Mantén la página abierta; cada operación es real.
* La página actual no menciona Token2022, Ultra, GMGN, RPC ni slippage inteligente.

## Preguntas frecuentes

### P: ¿En qué se diferencia de «volumen»?

**R:** «Volumen» usa probabilidades y rangos de importe y porcentaje con umbral mínimo. «Anti-sándwich» usa importes como «subida» y añade token como comisión y préstamo flash. Ambos están en la misma página.

### P: ¿Hace falta entrar por Jup?

**R:** No. La entrada de Raydium también permite elegir anti-sándwich. Aunque la ayuda diga que solo aparece en el agregador, hoy se ve en ambas.

### P: ¿Comisión y cierre de página?

**R:** 0,001 SOL por transacción, 0,0001 con membresía, más red, prioridad, centro y slippage. Al salir, la tarea se detiene y no hay servidor operando.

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
