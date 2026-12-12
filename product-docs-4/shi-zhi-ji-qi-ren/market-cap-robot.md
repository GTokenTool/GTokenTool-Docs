---
description: "Bot de capitalización: genera volumen, compra, vende y opera por bandas con tus propios monederos en lote en varias cadenas EVM."
---

# Bot de capitalización

El bot de capitalización compra y vende tu propio token con un grupo de monederos que generas o importas: el volumen y la actividad de tenencia vienen de monederos que controlas tú, no de alquiler. Las estrategias son compra, venta, volumen y compraventa por bandas (con volumen anti-sándwich), e importes, intervalos y slippage se pueden ajustar; cada transacción queda en el registro de ejecución.

## Videotutorial

{% embed url="https://youtu.be/wogKatGN3Ls" %}

El bot se ejecuta en tu propia pestaña del navegador y no sube nada al servidor; la red sigue el menú superior de la página y funciona en todas las EVM que admite el sitio principal.

## Antes de empezar

1. Un monedero de navegador: MetaMask o cualquier monedero EVM, para conectar el monedero principal de la página. Consulta [cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Monederos de ejecución: genera un grupo en «Monederos del bot» o importa claves privadas existentes. Las claves se guardan solo en el navegador local y puedes poner un método de desbloqueo; cada monedero necesita su propia recarga: importe de compra + algo de gas.
3. Comisión: la comisión por transacción cambia según la cadena (en BSC 0,0001 BNB por transacción, en Ethereum 0,00003 ETH por transacción; manda lo que muestre la página). Con la membresía de capitalización, los nodos públicos de la plataforma ya no cobran por transacción. **La membresía solo se abre en BNB Chain** y, una vez activa, sirve en las demás cadenas.
4. Token con pool creado: al indicar el contrato, el panel lista los pools disponibles (tipo, moneda de cotización y nivel de comisión).

## Pasos

### 1. Elige la red y conecta el monedero

Abre [Bot de capitalización](https://www.gtokentool.com/bot/robot?chainId=56), elige la cadena en el menú de red superior y pulsa «Conectar monedero» arriba a la derecha; elige **Injected** (extensión del navegador, por ejemplo MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

### 2. Indica el token y elige el pool

En «1 · Activo» pega el contrato del token y el panel lee los pools disponibles. El nodo por defecto es el de la plataforma (con membresía, el público no cobra); el pool se puede elegir «automático por liquidez» o «manual».

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Indica el token y elige nodo y pool</p></figcaption></figure>

### 3. Elige la estrategia y ajusta los parámetros

En «2 · Estrategia» elige compra, venta, volumen, compraventa por bandas o volumen anti-sándwich. Después ajusta el intervalo de importe por transacción, la espera entre grupos y el slippage; en «Ajustes avanzados» puedes configurar el precio objetivo y el reparto entre monederos.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Elige la estrategia y ajusta importe, intervalo y slippage</p></figcaption></figure>

### 4. Prepara los monederos y ejecuta

En «3 · Ejecución» pulsa «Gestionar monederos» para generar o importar los monederos de ejecución; haz primero la «Preparación de monederos» (gas e importe de compra en cada uno) y luego pulsa «Autorizar por adelantado».

Elige el modo «Seguro» o «Rápido» y el número de monederos por ronda. En la primera ejecución conviene usar 1 monedero por ronda y un importe pequeño; cuando el registro muestre operaciones y motivos de fallo normales, amplía.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Monederos del bot: genera o importa monederos en lote</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Elige la forma de ejecución y los monederos por ronda y empieza</p></figcaption></figure>

### 5. Consulta el registro y detén

El registro muestra cada ronda y cada transacción; puedes abrir el hash en el explorador de bloques. Cambiar de página no detiene el bot; cerrar o refrescar la página sí. Al detenerlo, reúne en la misma página el token y la moneda nativa en una sola dirección.

## Resultado y avisos

* La pérdida fija de cada ronda «compra + venta» es: impuesto de compra + impuesto de venta + comisión del pool × 2 + impacto en el precio × 2 + gas × 2. Un pool sin impuestos ronda el 0,6 %–1 %; un token con 5 %/5 % supera el 10 % en un solo viaje.
* Si operas demasiado rápido, es fácil sufrir sándwich: empieza con 1 monedero por ronda y alarga el intervalo.
* Las claves privadas están solo en el navegador local; guarda bien el archivo exportado, porque quien lo tenga puede llevarse los fondos.
* El bot vive en la pestaña: cerrar o refrescar la página detiene las tareas en curso.
* La membresía solo se abre en BNB Chain; una vez activa, el bot de las demás cadenas también puede usar nodos públicos sin pago por transacción.

## Preguntas frecuentes

### P: ¿Hace falta membresía para usarlo?

**R:** No, pero sin ella la cuota es menor y la comisión por transacción mayor; con membresía, los nodos públicos ya no cobran por transacción. Solo se abre en BNB Chain y sirve en todas las cadenas.

### P: ¿Dónde se guardan las claves privadas?

**R:** Los monederos generados se guardan en tu navegador, no se pierden al refrescar y se pueden exportar; puedes cifrarlos con un método de desbloqueo.

### P: ¿Qué cadenas admite?

**R:** Las del menú de red superior: todas las EVM del sitio principal (BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, Robinhood, etc.).

### P: ¿Por qué me hacen sándwich?

**R:** El sándwich es cuando alguien ve tu compra y coloca una operación antes y otra después para quedarse con la diferencia. Puedes elegir el volumen anti-sándwich, alargar el intervalo o reducir los monederos por ronda.

### P: ¿Cuánto cuesta generar volumen?

**R:** La pérdida fija por ronda está en «Resultado y avisos»; el objetivo del volumen es minimizar la pérdida inherente, no ganar dinero.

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

