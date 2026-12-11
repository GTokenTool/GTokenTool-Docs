---
description: "Vende desde varias direcciones a la vez un token de un pool V3 de liquidez concentrada de PancakeSwap, con cantidad propia por dirección y en un solo paquete dentro del mismo bloque."
---

# Venta en un clic en PancakeSwap V3

La **venta en un clic de GTokenTool** admite pools V3 de liquidez concentrada de PancakeSwap: tras importar varios monederos, cada uno indica su cantidad, y la aprobación, la venta y la comisión se envían juntas, en lo posible en el mismo bloque.

La diferencia con V2 es que **un mismo par puede tener varios niveles de comisión** (0,01 %, 0,05 %, 0,25 %, 1 %); al vender hay que elegir el mismo nivel que el pool real, o no se lee la cotización. Para tokens que siguen en el pool interno de FOUR.MEME, usa [Venta en un clic en FOUR](four-sell.md); para pools estándar V2, [Venta en un clic en PancakeSwap V2](pancakeswap-v2-sell.md).

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de BSC ([cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. La dirección del token, la moneda del pool y el nivel de comisión del pool V3 donde cotiza.
4. Las claves privadas de los monederos con el token y el gas en BNB reservado en cada uno.

## Pasos

### 1. Abre la página y confirma la red

Entra en `https://www.gtokentool.com/FourSell?chainId=56` y comprueba que la red de la esquina superior derecha sea **BNB Chain**. Esta página no requiere conectar monedero.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Página de venta en un clic: confirma BNB Chain arriba a la derecha</p></figcaption></figure>

### 2. Introduce el token y elige SWAP(V3)

Pega el contrato del token y confirma el nombre, el símbolo y los decimales; luego pulsa **SWAP(V3)** en «Selección de DEX».

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>Elige SWAP(V3) y define la moneda del pool y el nivel de comisión</p></figcaption></figure>

### 3. Elige la moneda del pool

«Moneda del pool» es WBNB por defecto; también puedes elegir una habitual en el desplegable o pegar su dirección.

Debe coincidir con la del pool V3 real del token; si te equivocas, la página avisará de que no puede leer la cotización.

### 4. Elige el nivel de comisión

En «Nivel de comisión» selecciona el del pool: **0,01 % / 0,05 % / 0,25 % / 1 %**.

Un mismo par puede tener pools en varios niveles, pero la liquidez suele concentrarse en uno. Si eliges mal, no se lee la cotización; ver «Se encontró un pool de este token en SWAP(V3)» significa que la ruta está disponible.

Si dudas del nivel, mira la tasa del pool en la página del token en PancakeSwap.

### 5. Ajusta el slippage

El «Slippage» es del 10 % por defecto y aplica un descuento a la cotización de la cantidad real de cada monedero como importe mínimo. En los pools V3 el precio puede moverse más rápido; en pools poco profundos conviene ampliarlo algo, pero no lo lleves a valores extremos solo por ejecutar.

### 6. Importa o genera monederos

Pulsa «Generar monederos» o «Importar monederos»:

* **Generar monederos**: indica la cantidad y pulsa «Generar»; se guardan cifrados en tu equipo, así que exporta las claves privadas justo después;
* **Importar monederos**: una clave privada por línea.

Deja al menos 0,001 BNB de gas en cada monedero.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>Gestión de monederos: importa claves privadas o genera monederos nuevos</p></figcaption></figure>

### 7. Rellena la cantidad a vender fila por fila

En la columna «Cantidad a vender (símbolo)» escribe la cantidad de cada monedero; si todos venden lo mismo, usa «Aplicar a todos», y para vaciar uno, pulsa «Máx.» en su fila. Hay que rellenar todas.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>Tres monederos con su cantidad y la comisión escalonada sumada</p></figcaption></figure>

### 8. Pulsa «Vender en un clic»

La página ejecuta **cotización → nonces → simulación del paquete → firma local → envío del bundle → confirmación**. Si la simulación falla, se detiene antes de firmar y no gasta nada.

Si todo va bien, el «Estado» muestra **En cadena** y debajo aparecen la aprobación y la venta de cada monedero y la comisión que paga el primero.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>Venta completada: aprobación, venta y comisión empaquetadas en cadena</p></figcaption></figure>

## Resultado y avisos

* Vender desde varias direcciones en el mismo bloque reduce el impacto de una venta grande sobre el precio; no garantiza vender en el máximo.
* Comisión: 0,008 BNB por dirección (hasta 10); a partir de 11, todas a 0,005 BNB por dirección. La paga el primer monedero; cada uno reserva además unos 0,001 BNB de gas.
* En V3 hay que acertar el nivel de comisión (0,01 % / 0,05 % / 0,25 % / 1 %); si no, no se lee la cotización.
* Si la simulación falla, no se sube nada ni se cobra comisión; en pools poco profundos amplía algo el slippage, sin llevarlo al extremo.
* Las claves privadas solo se firman en local; usa monederos nuevos y cámbialos al terminar.

## Preguntas frecuentes

### P: ¿Cómo determino el nivel de comisión?

**R:** Abre la página del pool de ese token en PancakeSwap y mira su tasa (0,01 %, 0,05 %, 0,25 % o 1 %); elige la misma en la página. Si te equivocas, normalmente aparece «no se puede leer la cotización».

### P: ¿V3 o V2?

**R:** Según dónde esté la liquidez. V3 es de liquidez concentrada y se divide por niveles de comisión; V2 es un pool estándar de comisión fija. Si eliges el DEX equivocado, no se lee la cotización.

### P: ¿Por qué hay una transacción de aprobación?

**R:** Si el monedero no había aprobado antes el token al router V3, el sistema aprueba primero y luego vende; ambas aparecen en la lista de resultados.

### P: ¿Cómo se calcula la comisión?

**R:** Hasta 10 direcciones, 0,008 BNB por dirección; a partir de 11, todas a 0,005 BNB por dirección. La paga el primer monedero; cada uno reserva además unos 0,001 BNB de gas.

### P: ¿Son seguras las claves privadas?

**R:** Solo se firman en local y nunca se suben al servidor. Usa monederos nuevos y cámbialos al terminar de vender.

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
