---
description: "Bot de capitalización de Sui: compra, vende y genera volumen con monederos en lote automáticamente."
---

# Bot de capitalización de Sui

El bot de capitalización de Sui de GTokenTool compra, vende y genera volumen automáticamente con monederos en lote a los intervalos que fijes, y admite tres modos: subir el precio, bajarlo y generar volumen. Primero importa monederos, elige la moneda base y el token objetivo, ajusta los parámetros y arranca.

La comisión de plataforma es de **0,02 SUI por transacción en cadena**, más gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Un ordenador o un móvil.
2. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. Las claves privadas de los monederos que van a operar.
4. Los tokens necesarios para las operaciones en lote.
5. SUI y la moneda del pool suficiente en los monederos; si falta, las operaciones fallan.

## Pasos

### 1. Abre el bot y conecta el monedero

Bot: [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

Confirma que la red es «Mainnet» y pulsa «Conectar monedero»; se recomienda Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Elige el par

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="Par"><figcaption><p>Par: moneda base y token objetivo</p></figcaption></figure>

**Moneda base (de valor):** pulsa la zona de la moneda base y elige SUI, USDC o USDT:

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Elegir la moneda base"><figcaption><p>Moneda base: SUI / USDC / USDT</p></figcaption></figure>

**Token objetivo:** pulsa su zona y escribe el tipo completo del token de Sui (formato `0x…::module::SYMBOL`, por ejemplo `0x0eab…369c::echo::ECHO`), busca y elige. Hay que conectar el monedero para buscar tokens en la cadena.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Elegir el token"><figcaption><p>Token objetivo: escribe el tipo completo y busca</p></figcaption></figure>

### 3. Elige el modo y ajusta los parámetros

* **Compra (subir):** el precio objetivo debe ser mayor que el actual; el importe es el SUI gastado.
* **Venta (bajar):** el precio objetivo debe ser menor que el actual; el importe es la cantidad de tokens a vender.
* **Volumen:** compras y ventas aleatorias, con probabilidad, importe y umbral mínimo configurables.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Modo venta"><figcaption><p>Parámetros del modo venta (bajar)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Modo volumen"><figcaption><p>Parámetros del modo volumen</p></figcaption></figure>

Parámetros de ejecución:

* **Intervalo:** segundos entre compras o ventas.
* **Slippage:** desviación máxima aceptada por operación; con tokens nuevos conviene subirlo.
* **DEX:** el tipo de pool correcto o la operación puede fallar.
* **GAS:** unos 0,01 SUI por defecto, 0,02 en modo rápido, o personalizado.
* **Ajustes avanzados:** multihilo (competición entre monederos, pueden fallar algunos), límite máximo de compra, rondas de volumen, etc.

### 4. Importa los monederos del bot

Pulsa la pestaña «Monederos del bot» (o «Gestionar monederos») y luego «Importar monederos»:

* Importa claves privadas existentes o genera un lote nuevo;
* Después puedes «Refrescar monederos» para actualizar saldos y «Eliminar todos» para vaciar;
* Solo los monederos marcados participan.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Monederos"><figcaption><p>Monederos del bot: importa y marca los que participan</p></figcaption></figure>

### 5. Arranca

Vuelve a la pestaña «Bot», marca los monederos y pulsa «Iniciar»; el registro se emite en tiempo real y puedes pulsar «Detener» para parar. Cada ejecución guarda un registro.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Registro"><figcaption><p>Registro: iniciar / detener, log y precio actual</p></figcaption></figure>

## Resultado y avisos

* Si el registro indica éxito y la transacción aparece en Suiscan, la operación está en la cadena.
* Slippage, precio objetivo, gas y multihilo afectan al éxito; con tokens nuevos, prueba primero con importes pequeños.
* Las claves solo se firman en el frontend y la plataforma no las guarda; cambia los monederos al terminar.
* Comisión de **0,02 SUI por operación**, más gas; manda la página.
* Cambiar de pestaña, minimizar, suspender o bloquear el equipo puede retrasar la ejecución; cerrar la página detiene las operaciones.

## Preguntas frecuentes

### P: ¿Por qué no encuentra el token objetivo?

**R:** Hay que escribir el tipo completo de Sui (`0x…::module::SYMBOL`), no solo la dirección, y conectar el monedero para buscar.

### P: ¿Por qué fallan siempre las operaciones?

**R:** Lo habitual es slippage bajo, gas insuficiente, pool/DEX equivocado o saldo insuficiente; sube slippage y gas y reintenta.

### P: ¿Son seguras las claves privadas?

**R:** Solo se firman en local y la plataforma no las sube; aun así, usa monederos pequeños dedicados y cámbialos al terminar.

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
