---
description: "Copy trading: vigila todos los pools V2/V3 de un token y replica sus compras y ventas según lista blanca, rango de importe, proporción y dirección."
---

# Copy trading

El copy trading no sigue la cuenta de un KOL, sino **todos los pools V2/V3 de un token** en los distintos exchanges (PancakeSwap, Uniswap y sus despliegues en cada cadena). Cuando en un pool aparece una operación que cumple las reglas, aquí se replica en proporción; también se puede hacer al revés: si compran, vendes; si venden, compras.

Las claves: la lista blanca decide «a quién seguir», el rango de importe decide «qué operaciones seguir», la proporción decide «cuánto seguir» y la dirección decide «seguir la compra o la venta». Cuando una operación cumple las reglas se envía al momento, sin segunda confirmación, así que los valores por defecto son conservadores: valida con importes pequeños y luego amplía.

Los monederos de ejecución son los mismos que importaste en el [bot de capitalización](market-cap-robot.md) y no se mantienen aparte; el copy trading es una página independiente y cambiar a otras páginas del sitio no lo detiene.

## Antes de empezar

1. Un monedero de navegador con la red cambiada a una de las cadenas admitidas: BNB Chain, red de prueba de BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood y Arc; en las demás aparece «el copy trading no está disponible en esta cadena». Consulta [cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Monederos de ejecución: genera o importa en el panel de monederos del [bot de capitalización](market-cap-robot.md) o en «Gestionar monederos» de esta página. Cada monedero necesita tres cosas: el importe de esta operación, el 5 % de comisión y al menos 0,001 de moneda nativa para gas.
3. Token con pool: el token tiene pool en un exchange V2 o V3 como PancakeSwap o Uniswap. Al indicar el contrato, la página busca el pool; no hay que encontrarlo a mano.
4. Comisión: **5 %** del importe ejecutado, en la moneda de cotización (BNB en pools nativos, USDT si el pool es de USDT); en las compras se descuenta del monedero y en las ventas de lo obtenido. No hay tarifa fija por cadena y no hace falta membresía.

## Pasos

### 1. Abre la página y conecta el monedero

Abre [Copy trading](https://www.gtokentool.com/bot/follow?chainId=56), confirma en el menú superior que estás en BNB Chain y pulsa «Conectar monedero» arriba a la derecha; elige **Injected** (extensión del navegador, por ejemplo MetaMask). Tras conectar se ven los monederos de ejecución y se pueden enviar transacciones.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

### 2. Elige DEX, token y nivel de comisión

En «Ajustes de copy trading» elige primero el DEX (en BNB Chain: PancakeSwap V2/V3 y Uniswap V2/V3) y pega el contrato del token a seguir. Al terminar, el panel busca el pool y la barra de resumen muestra el par, el precio de referencia y los pools monitorizados.

Si eliges un DEX V3, también hay que elegir el nivel de comisión: PancakeSwap V3 tiene 0,01 % / 0,05 % / 0,25 % / 1 % y Uniswap V3 tiene 0,01 % / 0,05 % / 0,3 % / 1 %; los niveles sin pool en ese DEX aparecen en gris. Cada nivel tiene un precio distinto y tú decides cuál seguir. Si dejas vacía la «Moneda de cotización (pool)», se usa el pool nativo (BNB); también puedes elegir USDT u otra.

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>Elige DEX y token; el panel encuentra el par y los pools monitorizados</p></figcaption></figure>

### 3. Configura lista blanca, rango de importe y dirección

La **lista blanca** va una dirección por línea y decide de qué direcciones se siguen las operaciones; si la dejas vacía no se limita a nadie, pero se tienen en cuenta todas las operaciones del pool (la página avisa en rojo). Las **direcciones excluidas** son las que no se siguen; los monederos de ejecución se añaden automáticamente para no operar contra ti mismo.

El **rango de importe a vigilar** se indica en la moneda de cotización (BNB en pools nativos); si la operación de origen queda por debajo del mínimo o por encima del máximo, no se sigue; el máximo vacío significa sin límite. La **proporción** es el porcentaje de la cantidad de origen, de 1 a 500: al seguir compras se calcula sobre el BNB gastado por la operación de origen (si compra 1 BNB al 100 %, se compra 1 BNB; al 10 %, 0,1 BNB); al seguir ventas, sobre los tokens vendidos. La **protección de slippage** calcula el mínimo recibido y es del 10 % por defecto.

Por último marca la dirección: las compras se pueden «seguir comprando» o «vender al revés», y las ventas «seguir vendiendo» o «comprar al revés»; se puede activar solo uno de los dos interruptores. Ten en cuenta el aviso de debajo: al cumplirse las reglas se envía directamente, sin segunda confirmación, y cada operación cuesta un 5 % del importe ejecutado.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Lista blanca, rango de importe, proporción, slippage y dirección</p></figcaption></figure>

### 4. Prepara los monederos de ejecución

Despliega la tarjeta «Monederos de ejecución»: es el mismo grupo que usa el bot de capitalización, con columnas de dirección / saldo nativo / saldo del token / orden de copy. El copy trading los usa por turnos; cada uno debe cubrir «este importe + 5 % de comisión» y dejar algo de moneda nativa para gas.

Si faltan monederos o quieres cambiar de grupo, pulsa «Gestionar monederos» a la derecha para abrir «Monederos del bot» e importar o generar; no se puede cambiar el grupo con el copy trading en marcha: hay que detenerlo primero.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>Monederos de ejecución: dirección, saldos y orden de copy</p></figcaption></figure>

### 5. Inicia el copy trading

Pulsa «Iniciar copy trading» para empezar a vigilar. Durante la ejecución aparece arriba una barra roja «Copy trading en marcha» con cuatro contadores: escaneadas / coincidentes / ejecutadas / omitidas; los ajustes quedan bloqueados y para cambiarlos hay que pulsar «Detener copy trading». Cambiar a otras páginas del sitio no lo detiene; cerrar o refrescar la página o cambiar de cadena sí.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>Pulsa «Iniciar copy trading» para vigilar las operaciones del pool</p></figcaption></figure>

## Resultado y avisos

Al iniciar, el registro escribe línea a línea: el par y el número de pools vigilados, los ajustes vigentes y cada operación copiada u omitida con su motivo.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Registro: pools vigilados, ajustes vigentes y operaciones filtradas</p></figcaption></figure>

* El hash marcado «Origen» es la transacción ajena que dispara el copy; el marcado «Transacción» es la tuya; ambos se pueden abrir en el explorador de bloques.
* Las omisiones son de dos tipos: los filtros (no estar en la lista blanca, coincidir con una dirección excluida, no tener activada la dirección) se agrupan en «filtradas en el último minuto» con el número; los importes fuera de rango, saldo insuficiente o gas reservado insuficiente se escriben al momento. «Ocultar omitidas» esconde esas líneas.
* El 5 % es solo un coste: hay que sumar la comisión del pool (V2 alrededor del 0,25 %–0,3 %, V3 según el nivel), el slippage y el gas. El copy trading traslada operaciones ajenas según reglas, no garantiza que la compra copiada gane dinero.
* Con la lista blanca vacía, cualquier compra del pool dentro del rango dispara el copy; mejor empezar con una o dos direcciones y una proporción del 10 % aproximadamente, validar una operación pequeña y luego ampliar.
* El copy inverso también pone dinero real: vender cuando otros compran es hacer corto contra una subida; valida primero con importes pequeños.
* Cambiar de cadena en la barra superior detiene el copy de inmediato (vigilaba pools de la cadena anterior); si cambias de token o de nivel de comisión, vuelve a confirmar los «pools monitorizados» del resumen.
* Las claves de los monederos de ejecución solo se firman en el navegador local; el copy trading no guarda ni sube claves; el grupo es el mismo que el del bot de capitalización.

## Preguntas frecuentes

### P: ¿El copy trading usa claves privadas?

**R:** Los monederos de ejecución se generan o se importan en el panel del bot de capitalización y la firma se hace en el navegador local; el copy trading no guarda ni sube claves.

### P: ¿Qué cadenas admite?

**R:** BNB Chain, red de prueba de BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood y Arc. En las demás avisa de que «el copy trading no está disponible en esta cadena: no hay exchanges V2/V3 configurados para copiar».

### P: ¿Se puede dejar vacía la lista blanca?

**R:** Sí, pero equivale a seguir todo el pool: cualquier compra dentro del rango la dispara. Si quieres seguir solo a determinadas personas, ponlas una por línea.

### P: ¿Por qué no se copiaron algunas operaciones?

**R:** El rango, la lista blanca, las exclusiones y la dirección filtran una parte; además, aunque cumpla las reglas, puede omitirse por saldo insuficiente, gas reservado insuficiente o retraso del nodo. El registro indica el motivo; los de tipo «no seguir» se agrupan en el contador.

### P: ¿Cómo se calcula la comisión?

**R:** 5 % del importe ejecutado en la moneda de cotización. Por ejemplo, un pool nativo con proporción del 100 % que copia una compra de 1 BNB gasta 1 BNB más 0,05 BNB de comisión (gas aparte); en las ventas se descuenta el 5 % de lo obtenido.

### P: ¿Qué relación tiene con el bot de capitalización?

**R:** Comparten los monederos de ejecución y la lista de nodos, pero el copy trading es una página independiente (/bot/follow) que vigila operaciones reales del pool, no genera volumen por intervalos; al cambiar de cadena se detiene.

### P: ¿Qué es el copy inverso?

**R:** Invertir la dirección: si el origen compra, tú vendes; si vende, tú compras. Sirve para cubrirse o buscar rebotes, pero también es una orden real y también puede perder; valida con importes pequeños.

## Conecta con GTokenTool

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para ver las novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación en GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/GTokenTool/GTokenTool-Docs/)
* **Videotutoriales**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de riesgo y exención de responsabilidad**
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo, sin previo aviso.
>
> La información anterior es solo orientativa; GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. Los activos virtuales son muy volátiles e invertir o operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**
