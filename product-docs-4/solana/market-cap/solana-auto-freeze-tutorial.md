---
description: "Vigila las compras de un token con reglas propias y avisa por Telegram o congela automáticamente."
---

# Congelación automática en Solana

La congelación automática vigila el token de Solana que elijas y, según reglas, procesa las cuentas de tenencia que cumplan; también puede avisar primero por Telegram y que confirmes tú. Un monedero puede vigilar toda la cola de tokens, o los monederos y tokens se emparejan en orden. Mantén la página abierta tras iniciar.

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. La dirección del token a vigilar.
3. Los monederos que ejecutan la congelación, importados en «Monederos de ejecución de congelación». No envíes claves a nadie ni las expongas.
4. SOL y tokens suficientes en el monedero de seguimiento, y algo de USDC. La ayuda indica que ahora se admite añadir y seguir el pool de liquidez USDC de Raydium CLMM.
5. Si quieres avisos de Telegram, prepara el ID del grupo: [Configurar avisos de congelación automática](set-up-auto-freeze-broadcasts-tutorial.md). En esta página la notificación está desactivada por defecto.
6. La página muestra un 5 % de comisión; la red y la prioridad se cobran aparte.

## Pasos

### 1. Entra y conecta el monedero

Abre [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Pulsa **Connect** y confirma **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="Congelación automática"><figcaption><p>Entra; conecta y confirma Solana Mainnet</p></figcaption></figure>

### 2. Elige el modo de vigilancia

En «Ajustes de monitoreo» elige el modo. Por defecto «uno a muchos»: basta un monedero para vigilar todos los tokens seleccionados. «Muchos a muchos» empareja monedero y token (el 1 con el 1, etc.). Usa «uno a muchos» si todos comparten un monedero de firma; «muchos a muchos» si cada token necesita el suyo.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="Ajustes"><figcaption><p>Por defecto «uno a muchos». Congelación y enganche automáticos cerrados</p></figcaption></figure>

### 3. Activa «congelación automática» y «enganche automático» si hace falta

«Congelación automática» está cerrada por defecto; la ayuda indica que por defecto se congela de forma semiautomática con el bot de TG.

«Enganchar automáticamente al monitoreo» está cerrado; la ayuda indica que se usa con el market making automático: sincroniza los datos del token y lo pone en vigilancia sin ejecutarlo a mano; antes conviene vaciar la lista. Si no usas el market making automático, déjalo cerrado.

Congelación y avisos de Telegram son interruptores independientes: uno, otro o ambos.

### 4. Abre «ajustes avanzados» (opcional)

Marcados como opcionales y cerrados. Al abrirlos puedes configurar notificaciones, condiciones y lista blanca.

**Notificación de Telegram:** cerrada por defecto. Al activarla aparece «ID del grupo», con el marcador «Introduce el ID de tu grupo de Telegram». Cómo obtenerlo e invitar al bot: [Configurar avisos](set-up-auto-freeze-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Telegram"><figcaption><p>La notificación está cerrada; actívala y rellena el ID</p></figcaption></figure>

**Condiciones:** por defecto se dispara todo. «Filtrar por tamaño de compra» está cerrado; al abrirlo aparecen «SOL comprados ≥» y «TOKEN comprados ≥», con el marcador «déjalo vacío si no pones condición». No hay campo USDC.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="Condiciones"><figcaption><p>Al filtrar, usa SOL o TOKEN comprados</p></figcaption></figure>

**Lista blanca de congelación:** las direcciones añadidas no se congelan. Una por línea.

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="Lista blanca"><figcaption><p>Lista blanca: una dirección por línea</p></figcaption></figure>

**Selección de DEX / ruta de liquidez:** por defecto PumpFun Swap; las opciones actuales son Raydium CLMM y PumpFun Swap. La ayuda, a la vez, dice: «Ahora se admite añadir y seguir el pool de liquidez USDC de Raydium CLMM; asegúrate de que el monedero de seguimiento tiene SOL, tokens y algo de USDC», y «para añadir tokens, cierra primero el seguimiento; si falla, refresca». El desplegable incluye PumpFun Swap y la ayuda solo menciona Raydium CLMM: elige el DEX del pool real y lee la ayuda.

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="DEX"><figcaption><p>Opciones Raydium CLMM y PumpFun Swap; por defecto PumpFun Swap</p></figcaption></figure>

### 5. Añade tokens a la cola

«Cola de tokens» ofrece «Añadir token», «Eliminar seleccionados», «Ejecutar seleccionados» y «Detener seleccionados». La tabla muestra dirección, compras capturadas y estado. Vacía avisa de que no hay tokens y que se importen por lotes, una dirección por línea.

Al pulsar «Añadir token», la ventana «Añadir vigilancia de token» es igual que en seguimiento: direcciones una por línea, número sin duplicados y «Vaciar» o «Aceptar».

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Añadir tokens"><figcaption><p>Añade tokens a la cola, una dirección por línea</p></figcaption></figure>

Para añadir tokens, cierra antes el seguimiento; si falla, refresca.

### 6. Importa los monederos de congelación

En «Monederos de ejecución de congelación» pulsa «Importar monedero». También hay «Refrescar monederos», «Eliminar todos», «Transferir» y «Recolectar». La tabla muestra #, dirección, saldo SOL, moneda base y acciones. Vacío avisa; la página indica «importa según necesites; se pueden repetir».

En «uno a muchos», todos los tokens usan un monedero de firma. En «muchos a muchos», el 1 corresponde al 1 y el número de marcados no puede superar el de tokens; al quitar tokens, los monederos sobrantes se desmarcan.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="Monederos"><figcaption><p>Importa los monederos de congelación; si no hay, la lista está vacía</p></figcaption></figure>

### 7. Pulsa «Ejecutar seleccionados» y mantén la página abierta

Marca los tokens y sus monederos, revisa las reglas y pulsa «Ejecutar seleccionados». Para parar, «Detener seleccionados». Mantén la página abierta.

El registro vacío indica que tras iniciar se verán compras y resultados; «Vaciar registro» borra. Abajo se marca «Comisión: 5 %».

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="Registro"><figcaption><p>Ejecuta en la cola y mira el registro. Abajo, comisión 5 %</p></figcaption></figure>

Si activaste la notificación, el grupo recibe los avisos. La imagen solo muestra el formato.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram"><figcaption><p>Formato de aviso (no es el resultado de esta operación)</p></figcaption></figure>

## Resultado y avisos

* Mantén la página abierta o el monitoreo puede interrumpirse.
* Congelación y avisos son independientes: uno, otro o ambos.
* La página muestra 5 % de comisión; la red y la prioridad van aparte.
* «Selección de DEX» incluye PumpFun Swap y Raydium CLMM, pero la ayuda solo menciona el pool USDC de Raydium CLMM. Lee ambas y elige según tu pool, sin ignorar la preparación de fondos.
* Para añadir tokens, cierra el seguimiento; si falla, refresca.

## Preguntas frecuentes

### P: ¿Cómo se cobra?

**R:** 5 % de servicio, más red y prioridad.

### P: ¿Qué pools admite?

**R:** El desplegable es Raydium CLMM y PumpFun Swap, por defecto PumpFun Swap; la ayuda dice que se admite el pool USDC de Raydium CLMM. Lee ambas partes.

### P: ¿Cómo configuro Telegram?

**R:** Consulta [Configurar avisos de congelación automática](set-up-auto-freeze-broadcasts-tutorial.md): en «Ajustes avanzados» activa «Notificación de Telegram» y pega el ID. Con ambos interruptores independientes.

### P: ¿Diferencia entre uno a muchos y muchos a muchos?

**R:** En «uno a muchos» un monedero vigila todos los tokens; en «muchos a muchos», el 1 corresponde al 1 y el número de marcados no puede superar el de tokens.

### P: ¿Puedo marcar más monederos que tokens?

**R:** No. Los marcados siguen al número de tokens; al quitar tokens, los sobrantes se desmarcan.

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
