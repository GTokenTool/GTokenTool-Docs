---
description: "Venta en un clic: cómo elegir entre FOUR.MEME, PancakeSwap V2 y PancakeSwap V3, comisiones y seguridad de las claves privadas."
---

# Venta en un clic (FOUR / V2 / V3)

La venta en un clic tiene una sola entrada, con tres opciones de DEX: **pool interno de FOUR.MEME**, **SWAP(V2)** y **SWAP(V3)**. Tras importar varios monederos, cada uno indica su propia cantidad a vender y la aprobación, la venta y la comisión se envían juntas, en lo posible en el mismo bloque, para evitar que una venta grande hunda el precio.

Qué opción elegir depende de dónde esté ahora la liquidez del token. Los pasos concretos están separados por DEX en estos tres artículos:

* [Venta en un clic en FOUR](../kun-bang-zhuan-qu/four-sell.md): el token sigue en el pool interno de FOUR.MEME.
* [Venta en un clic en PancakeSwap V2](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md): el token está en un pool estándar V2.
* [Venta en un clic en PancakeSwap V3](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md): el token está en un pool V3 de liquidez concentrada y hay que elegir el nivel de comisión.

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de BSC ([cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. La dirección del token que vas a vender y el DEX donde está: FOUR, V2 o V3.
4. En V2/V3 hay que confirmar la moneda del pool; en V3, además, el nivel de comisión (0,01 % / 0,05 % / 0,25 % / 1 %).
5. Las claves privadas de los monederos con el token y unos 0,001 BNB de gas en cada uno.
6. Comisión: hasta 10 direcciones, 0,008 BNB por dirección; a partir de 11, todas a 0,005 BNB por dirección. La paga el primer monedero.

## Pasos

### 1. Confirma en qué pool está el token

* Si sigue en el pool interno de FOUR.MEME, usa la venta en un clic de FOUR.
* Si ya se graduó a PancakeSwap V2, usa SWAP(V2).
* Si está en un pool V3 de liquidez concentrada, usa SWAP(V3) y confirma el nivel de comisión.

Si eliges el DEX equivocado, no se podrá leer la cotización.

### 2. Abre la página de venta en un clic y elige el DEX

Abre [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56) y comprueba que la red de la esquina superior derecha sea **BNB Chain**. La página no requiere conectar monedero.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Página de venta en un clic: confirma BNB Chain arriba a la derecha</p></figcaption></figure>

En «Selección de DEX» pulsa la opción correspondiente: FOUR.MEME, SWAP(V2) o SWAP(V3).

### 3. Rellena el token, la moneda del pool y el slippage

* Pega la dirección del contrato y confirma el nombre, el símbolo y los decimales.
* En V2/V3 elige la moneda del pool; en V3, además, el nivel de comisión.
* Ajusta el slippage: se aplica un descuento a la cotización de la cantidad real de cada monedero y se usa como mínimo de venta. Si es demasiado bajo, fallará a menudo; si es demasiado alto, puedes aceptar un precio malo.

### 4. Importa o genera monederos

Pulsa «Generar monederos» o «Importar monederos»:

* **Generar monederos**: indica la cantidad y se crean; se guardan cifrados en el navegador local, así que exporta las claves privadas como copia de seguridad justo después.
* **Importar monederos**: pega cada clave privada en una línea.

Deja al menos 0,001 BNB de gas en cada monedero.

### 5. Rellena la cantidad a vender fila por fila

En la columna «Cantidad a vender» indica la cantidad de cada monedero:

* Si todos venden lo mismo, escribe un valor en «Cantidad a vender unificada» y pulsa «Aplicar a todos».
* Para venderlo todo, pulsa «Máx.» en esa fila.
* Hay que rellenar todas las filas; si dejas una vacía, la página te dirá qué monedero falta.

### 6. Pulsa «Vender en un clic»

La página obtiene las cotizaciones → lee los nonces → simula el paquete completo → firma en local → envía el bundle → espera la confirmación. Si alguna transacción falla en la simulación, se detiene antes de firmar y no gasta nada.

Si todo va bien, el estado muestra **En cadena** y debajo aparecen la aprobación, la venta y la comisión de cada monedero; puedes abrir cada hash en el «Explorador de bloques».

## Resultado y avisos

* Vender desde varias direcciones en el mismo bloque reduce el impacto de una venta grande sobre el precio; reduce el impacto, no garantiza vender en el máximo.
* La comisión es escalonada y la paga el primer monedero; cada monedero reserva además gas.
* Las claves privadas solo se firman en local, nunca se suben al servidor; usa monederos nuevos y cámbialos al terminar.
* Si la simulación falla, no se sube nada ni se cobra comisión; corrige antes el saldo, la aprobación o la cotización según lo que indique la página.
* Se admiten hasta 46 monederos; la página funciona en la red principal y en la de prueba, pero para operar de verdad usa la principal.

## Preguntas frecuentes

### P: ¿Cómo elijo entre FOUR, V2 y V3?

**R:** Según dónde esté la liquidez: si sigue en el pool interno de FOUR, FOUR; si se graduó a PancakeSwap V2, SWAP(V2); si está en un pool V3 de liquidez concentrada, SWAP(V3).

### P: ¿Cómo sé el nivel de comisión de V3?

**R:** Abre el pool de ese token en PancakeSwap y mira la tasa (0,01 % / 0,05 % / 0,25 % / 1 %); elige la misma en la página. Si te equivocas, normalmente verás «no se puede leer la cotización».

### P: ¿Cómo se calcula la comisión?

**R:** Hasta 10 direcciones, 0,008 BNB por dirección; a partir de 11, todas a 0,005 BNB por dirección. La paga el primer monedero; cada uno reserva además unos 0,001 BNB de gas.

### P: ¿Son seguras las claves privadas?

**R:** Solo se firman en local y nunca se suben al servidor. Usa monederos nuevos y cámbialos al terminar de vender.

### P: ¿Por qué aparece una transacción de aprobación?

**R:** Si un monedero no había aprobado antes el token al router correspondiente, el sistema aprueba primero y luego vende; la aprobación y la venta aparecen en la lista de resultados.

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
