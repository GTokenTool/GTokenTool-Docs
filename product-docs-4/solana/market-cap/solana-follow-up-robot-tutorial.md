---
description: Vigila las compras de un token y vende automáticamente según reglas predefinidas.
---

# Bot de seguimiento de ventas de Solana

El bot vigila las compras del token de Solana que elijas y vende según las reglas de venta. Un monedero puede vigilar todos los tokens seleccionados, o los monederos y tokens se pueden emparejar en orden. Mantén la página abierta tras iniciar.

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. La dirección del token a vigilar. En «Reglas de venta», la ruta de liquidez es RAYDIUM CLMM (compatible ahora) y la moneda base es USDC.
3. Los monederos que ejecutan las ventas, importados en «Monederos de ejecución». La página indica «sesión local · sin custodia de claves». No envíes claves privadas a nadie ni las expongas en chats o capturas.
4. SOL suficiente en los monederos (red y prioridad), los tokens a vender y algo de USDC.
5. Si vas a enviar los resultados a Telegram, prepara antes el ID del grupo: [Configurar avisos de seguimiento](set-up-follow-up-selling-broadcasts-tutorial.md).
6. La página muestra una comisión de venta del 5 %.

## Pasos

### 1. Entra y conecta el monedero

Abre [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Pulsa **Connect** arriba a la derecha y confirma que la red es **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Página del bot"><figcaption><p>Entra y conecta; confirma Solana Mainnet</p></figcaption></figure>

### 2. Elige el modo y añade tokens

En «Tokens vigilados» elige el modo. Por defecto está «muchos a muchos»: el monedero 1 corresponde al token 1, etc. «Uno a muchos» significa que basta un monedero para vigilar todos los tokens seleccionados.

Si no hay tokens, la lista avisa: «Aún no hay tokens. Añade una dirección para crear la primera tarea».

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="Lista vacía"><figcaption><p>Elige «uno a muchos» o «muchos a muchos» y añade tokens</p></figcaption></figure>

Pulsa «+ Añadir token» y rellena «Introduce la dirección del token, una por línea». Abajo se muestra el número de direcciones sin duplicados. Puedes «Vaciar» y volver a escribir, o «Aceptar».

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Añadir tokens"><figcaption><p>Una dirección por línea; confirma para añadir</p></figcaption></figure>

### 3. Configura las reglas de venta

La ruta de liquidez es RAYDIUM CLMM, marcada como «compatible ahora»; la moneda base es USDC.

«Filtrar por tamaño de compra» y «Liquidar y seguir» son opcionales. Al activar el filtro puedes rellenar «USDC mínimo» y «tokens mínimo»; vacío significa sin límite. Al activar «Liquidar y seguir» indicas un «umbral USDC»: al alcanzarlo se vende toda la posición una vez y se sigue con las compras posteriores. Sin filtro se vigila cada compra capturada.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Reglas de venta"><figcaption><p>Ruta RAYDIUM CLMM, moneda base USDC</p></figcaption></figure>

### 4. Notificación de Telegram (opcional)

«Notificaciones e infraestructura» es opcional; sin rellenarlo se monitorea igual. La página tiene la notificación activada por defecto. Pega el ID del grupo en «ID del grupo». Cómo obtenerlo e invitar al bot: [Configurar avisos de seguimiento](set-up-follow-up-selling-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram"><figcaption><p>Activa la notificación y pega el ID</p></figcaption></figure>

### 5. Importa los monederos de ejecución

En «Monederos de ejecución» pulsa «Importar monedero». También hay «Refrescar monederos», «Eliminar todos», «Transferir» y «Recolectar». La tabla muestra #, dirección, saldo SOL, saldo USDC y acciones. El estado vacío avisa de que aún no hay monederos. La página indica: «Importa según necesites; se pueden importar monederos repetidos».

Conviene pulsar «Refrescar monederos» antes de usar para ver los saldos actuales. No pegues claves privadas en tutoriales ni chats.

En «uno a muchos», un monedero vigila todos los tokens. En «muchos a muchos», el monedero 1 corresponde al token 1; las preguntas frecuentes piden que el número de monederos marcados coincida con el de tokens, y la ayuda indica que no puede superarlo.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="Monederos vacíos"><figcaption><p>Importa los monederos; si no hay, la lista está vacía</p></figcaption></figure>

### 6. Revisa la comprobación e inicia

En «Iniciar monitoreo» mira «Comprobación previa». Si no está listo avisa de «al menos un token», «importa monederos» y «cada compra capturada». Cuando pase, pulsa «Iniciar tokens no vigilados». Para parar, «Detener seleccionados».

Sin tokens y monederos preparados, el botón no se activa.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Comprobación e inicio"><figcaption><p>Revisa y pulsa «Iniciar tokens no vigilados»</p></figcaption></figure>

### 7. Mantén la página abierta y consulta el registro

Tras iniciar, deja la página abierta. El registro vacío indica: «Aún no hay eventos. Al iniciar, aquí aparecerán las compras capturadas, los resultados y los enlaces». «Vaciar registro» borra. Abajo se indica «comisión de venta · 5 %» y «sesión local · sin custodia».

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Registro vacío"><figcaption><p>Registro; abajo, 5 % de comisión y sesión local</p></figcaption></figure>

Si activaste los avisos de Telegram, el grupo también recibe las ventas. La imagen solo muestra el formato.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Telegram"><figcaption><p>Formato de aviso (no es el resultado de esta operación)</p></figcaption></figure>

## Resultado y avisos

* Cada venta es una transacción real en la cadena; revisa modo, reglas, umbrales y correspondencia de monederos antes de iniciar.
* Hay que mantener la página abierta o el monitoreo puede interrumpirse.
* La comisión de venta es del 5 %.
* «Uno a muchos» y «muchos a muchos» emparejan distinto; confirma el modo antes de importar o marcar monederos.

## Preguntas frecuentes

### P: ¿Cómo se cobra?

**R:** La página muestra un 5 % de servicio (comisión de venta del 5 %).

### P: ¿Qué monederos usa?

**R:** En «uno a muchos», uno vigila todos los tokens; en «muchos a muchos», el monedero 1 corresponde al token 1 y el número de marcados debe coincidir con el de tokens.

### P: ¿Vende solo?

**R:** Sí. Al cumplirse las reglas actuales vende automáticamente. Cada venta es real; revisa condiciones, umbrales y correspondencia antes de iniciar.

### P: ¿Qué pools admite?

**R:** Ahora la ruta de liquidez es RAYDIUM CLMM (compatible) y la moneda base USDC.

### P: ¿Cómo configuro los avisos de Telegram?

**R:** Consulta [Configurar avisos de seguimiento](set-up-follow-up-selling-broadcasts-tutorial.md): activa «Notificación de Telegram» y pega el ID.

### P: ¿La plataforma guarda mi clave privada?

**R:** La página indica «sesión local · sin custodia». Importa solo en la página oficial y no envíes claves a nadie.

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
