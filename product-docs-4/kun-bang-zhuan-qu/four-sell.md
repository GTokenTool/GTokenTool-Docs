---
description: "Vende desde varias direcciones a la vez un token del pool interno de FOUR.MEME, con cantidad propia por dirección y en un solo paquete dentro del mismo bloque, para que una venta grande no hunda el precio."
---

# Venta en un clic en FOUR

La **venta en un clic de GTokenTool** mete los tokens de varios monederos en el mismo paquete de transacciones: cada monedero indica su cantidad, y la aprobación, la venta y la comisión se envían juntas, en lo posible en el mismo bloque. Este artículo usa como ejemplo un token del pool interno de FOUR.MEME; si tu token ya se graduó a PancakeSwap, usa [Venta en un clic en PancakeSwap V2](pancakeswap-v2-sell.md) o [Venta en un clic en PancakeSwap V3](pancakeswap-v3-sell.md).

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de BSC ([cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. La dirección del token de FOUR.MEME que vas a vender, que siga cotizando en el pool interno.
4. Las claves privadas de los monederos con el token y el gas en BNB reservado en cada uno.

## Pasos

### 1. Abre la página y confirma la red

Entra en `https://www.gtokentool.com/FourSell?chainId=56` y comprueba que la red de la esquina superior derecha sea **BNB Chain**.

Esta página **no requiere conectar monedero**: los monederos se añaden importando claves privadas o generándolos, y las claves solo se usan en tu equipo.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Página de venta en un clic: confirma BNB Chain arriba a la derecha</p></figcaption></figure>

### 2. Introduce el token y elige FOUR.MEME

Pega el contrato del token en «Dirección del token». Al leerlo, debajo aparecen el **nombre, el símbolo y los decimales**, para confirmar que es el token que quieres vender.

Luego pulsa **FOUR.MEME** en «Selección de DEX». La página comprueba si el token tiene un pool interno todavía activo en FOUR.MEME; ver «Se encontró un pool de este token en FOUR.MEME» significa que la ruta está disponible.

Si aparece «Este token ya se graduó de FOUR.MEME», el pool interno está cerrado: elige **SWAP(V2)** o **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>Introduce el token, elige FOUR.MEME y confirma que el pool está disponible</p></figcaption></figure>

### 3. Ajusta el slippage

El «Slippage» es del 10 % por defecto y define lo mínimo que acepta cada monedero: el sistema aplica un descuento a la cotización y la usa como importe mínimo; por debajo no se ejecuta.

Los memecoins se mueven mucho: un slippage demasiado bajo falla a menudo, pero tampoco lo subas casi al 100 %, o puedes ejecutar a un precio pésimo.

### 4. Importa o genera monederos

Pulsa «Generar monederos» o «Importar monederos» para abrir la gestión de monederos.

* **Generar monederos**: indica la cantidad y pulsa «Generar»; los nuevos se guardan cifrados en el navegador local. Expórtalos justo después: si borras la caché, cambias de equipo o reinstalas el navegador, no se pueden recuperar.
* **Importar monederos**: una clave privada por línea en el cuadro «Importar claves privadas».

Cierra el diálogo al terminar y los monederos aparecerán en la tabla. Deja algo de BNB en cada uno para el gas, al menos 0,001 BNB.

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>Gestión de monederos: importa claves privadas o genera monederos nuevos</p></figcaption></figure>

### 5. Rellena la cantidad a vender fila por fila

En la columna «Cantidad a vender (símbolo)» indica la cantidad de cada monedero.

* Si todos venden lo mismo, escribe un valor en «Cantidad a vender unificada» y pulsa «Aplicar a todos».
* Para vaciar un monedero, pulsa «Máx.» en esa fila y se rellena con el saldo actual.
* Hay que rellenar todas las filas; si dejas una vacía, la página te dirá qué monedero falta.

El «Total a vender» de arriba suma todas las cantidades; comprueba que el total no esté mal.

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>Tres monederos con su cantidad y la comisión escalonada sumada</p></figcaption></figure>

### 6. Pulsa «Vender en un clic»

Al pulsarlo, la página ejecuta en orden:

1. **Cotización**: lee el precio actual de la cantidad de cada monedero y lo usa como importe mínimo;
2. **Nonce**: lee el siguiente nonce de cada monedero;
3. **Simulación del paquete**: simula todo; si algo falla, se detiene sin gastar;
4. **Firma local**: firma cada transacción en tu equipo;
5. **Envío del bundle / confirmación**: entrega el paquete al nodo de bundles y espera a que entre en un bloque.

Si todo va bien, el «Estado» pasa a **En cadena** y debajo aparece cada transacción del paquete (la aprobación y la venta de cada monedero, y la comisión que paga el primero); puedes abrir cada hash en el «Explorador de bloques».

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>Venta completada: aprobación, venta y comisión empaquetadas en cadena</p></figcaption></figure>

## Resultado y avisos

* Vender desde varias direcciones en el mismo bloque reduce el impacto de una venta grande sobre el precio; reduce el impacto, no garantiza vender en el máximo.
* Comisión: 0,008 BNB por dirección (hasta 10); a partir de 11, todas a 0,005 BNB por dirección. La paga el primer monedero; cada uno reserva además unos 0,001 BNB de gas.
* Si la simulación falla, no se sube nada ni se cobra comisión; corrige antes el saldo, la aprobación o la cotización según lo que indique la página.
* Los tokens del pool interno de FOUR se venden con la página de FOUR; los que ya se graduaron a PancakeSwap V2/V3, con la venta en un clic correspondiente.
* Las claves privadas solo se firman en local; usa monederos nuevos y cámbialos al terminar.

## Preguntas frecuentes

### P: ¿Hay que conectar antes el monedero?

**R:** No. La venta en un clic usa claves privadas importadas (o monederos generados en tu equipo) y no depende de la conexión con un monedero del navegador.

### P: ¿Por qué aparece una «transacción de aprobación» en la lista?

**R:** Si un monedero no había aprobado antes el token al contrato de venta, el sistema envía primero una aprobación y luego la venta. Las dos aparecen en el resultado; es el flujo normal.

### P: ¿Cómo se calcula la comisión?

**R:** Hasta 10 direcciones, 0,008 BNB por dirección; a partir de 11, todas a 0,005 BNB por dirección. La paga el primer monedero. Cada monedero reserva además unos 0,001 BNB de gas.

### P: ¿Son seguras las claves privadas?

**R:** Solo se firman en el navegador local y nunca se suben al servidor. Aun así, usa monederos nuevos y cámbialos al terminar; no operes con monederos donde guardes fondos a largo plazo.

### P: Aparece «no se puede leer la cotización». ¿Qué hago?

**R:** Confirma primero que el DEX es el correcto: los tokens de FOUR que siguen en el pool interno usan **FOUR.MEME**, y los ya graduados, **SWAP(V2)/(V3)**. Si el DEX es correcto, probablemente el pool tenga poca liquidez o el nodo no responda; inténtalo más tarde.

### P: ¿Cuántos monederos admite?

**R:** Hasta 46 monederos. Cuantos más haya, más transacciones entran en un paquete; prueba primero con un lote pequeño.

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
