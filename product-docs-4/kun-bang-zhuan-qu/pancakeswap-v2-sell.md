---
description: "Vende desde varias direcciones a la vez un token del pool de PancakeSwap V2, con cantidad propia por dirección y en un solo paquete dentro del mismo bloque, para que una venta grande no hunda el precio."
---

# Venta en un clic en PancakeSwap V2

La **venta en un clic de GTokenTool** admite pools de liquidez de PancakeSwap V2: tras importar varios monederos, cada uno indica su cantidad, y la aprobación, la venta y la comisión se envían juntas, en lo posible en el mismo bloque.

Es la opción para tokens que ya se graduaron a PancakeSwap V2 o que cotizan desde el principio en un pool V2. Para tokens que siguen en el pool interno de FOUR.MEME, usa [Venta en un clic en FOUR](four-sell.md); para pools V3 de liquidez concentrada, [Venta en un clic en PancakeSwap V3](pancakeswap-v3-sell.md).

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de BSC ([cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. La dirección del token y la moneda con la que forma par en PancakeSwap V2 (normalmente WBNB o USDT).
4. Las claves privadas de los monederos con el token y el gas en BNB reservado en cada uno.

## Pasos

### 1. Abre la página y confirma la red

Entra en `https://www.gtokentool.com/FourSell?chainId=56` y comprueba que la red de la esquina superior derecha sea **BNB Chain**.

Esta página no requiere conectar monedero: los monederos se añaden importando claves privadas o generándolos.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Página de venta en un clic: confirma BNB Chain arriba a la derecha</p></figcaption></figure>

### 2. Introduce el token y elige SWAP(V2)

Pega el contrato del token y confirma que el nombre, el símbolo y los decimales que aparecen son correctos; luego pulsa **SWAP(V2)** en «Selección de DEX».

<figure><img src="../.gitbook/assets/kunbang-v2-sell-01.png" alt=""><figcaption><p>Elige SWAP(V2) e introduce el token y la moneda del pool</p></figcaption></figure>

### 3. Elige la moneda del pool

«Moneda del pool» es WBNB por defecto; también puedes elegir una habitual en el desplegable o pegar su contrato.

Si la moneda es incorrecta no se leerá el pool y la página mostrará «no se puede leer la cotización». Comprueba con qué moneda forma par tu token en PancakeSwap V2 (WBNB, USDT, BUSD, etc.) y cámbiala. Ver «Se encontró un pool de este token en SWAP(V2)» significa que la ruta está disponible.

### 4. Ajusta el slippage

El «Slippage» es del 10 % por defecto y aplica un descuento a la cotización de la cantidad real de cada monedero como importe mínimo. Si es demasiado bajo, fallará a menudo; si es demasiado alto, puedes aceptar un precio malo.

### 5. Importa o genera monederos

Pulsa «Generar monederos» o «Importar monederos»:

* **Generar monederos**: indica la cantidad y pulsa «Generar»; se guardan cifrados en el navegador local, así que exporta las claves privadas justo después.
* **Importar monederos**: pega cada clave privada en una línea.

Deja al menos 0,001 BNB de gas en cada monedero.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-02.png" alt=""><figcaption><p>Gestión de monederos: importa claves privadas o genera monederos nuevos</p></figcaption></figure>

### 6. Rellena la cantidad a vender fila por fila

En la columna «Cantidad a vender (símbolo)» escribe la cantidad de cada monedero:

* Si todos venden lo mismo, usa «Cantidad a vender unificada» y pulsa «Aplicar a todos»;
* Para venderlo todo, pulsa «Máx.» en esa fila;
* Hay que rellenar todas las filas; si dejas una vacía, la página te dirá cuál falta.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-03.png" alt=""><figcaption><p>Tres monederos con su cantidad y la comisión escalonada sumada</p></figcaption></figure>

### 7. Pulsa «Vender en un clic»

La página ejecuta **cotización → nonces → simulación del paquete → firma local → envío del bundle → confirmación**. Si alguna transacción falla en la simulación, se detiene antes de firmar y no gasta nada.

Si todo va bien, el «Estado» muestra **En cadena** y debajo aparecen la aprobación y la venta de cada monedero y la comisión que paga el primero; puedes abrir cada hash en el «Explorador de bloques».

<figure><img src="../.gitbook/assets/kunbang-v2-sell-04.png" alt=""><figcaption><p>Venta completada: aprobación, venta y comisión empaquetadas en cadena</p></figcaption></figure>

## Resultado y avisos

* Vender desde varias direcciones en el mismo bloque reduce el impacto de una venta grande sobre el precio; no garantiza vender en el máximo.
* Comisión: 0,008 BNB por dirección (hasta 10); a partir de 11, todas a 0,005 BNB por dirección. La paga el primer monedero; cada uno reserva además unos 0,001 BNB de gas.
* La moneda del pool debe coincidir con la del pool V2 del token, o no se leerá la cotización; V2 es un pool estándar de comisión fija.
* Si la simulación falla, no se sube nada ni se cobra comisión; corrige antes el saldo, la aprobación o la cotización.
* Las claves privadas solo se firman en local; usa monederos nuevos y cámbialos al terminar.

## Preguntas frecuentes

### P: ¿V2 o V3?

**R:** Según dónde esté la liquidez. PancakeSwap V2 es un pool estándar de comisión fija; V3 es de liquidez concentrada y se divide por niveles de comisión. Si eliges el DEX equivocado, no se lee la cotización.

### P: ¿Qué pongo como moneda del pool?

**R:** La otra moneda con la que tu token forma par en el pool V2. Lo más habitual es WBNB, pero también hay USDT, BUSD, etc.; si dudas, mira el par en la página del token en PancakeSwap.

### P: ¿Por qué hay una transacción de aprobación?

**R:** Si el monedero no había aprobado antes el token al router V2, el sistema aprueba primero y luego vende; ambas aparecen en la lista de resultados.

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
