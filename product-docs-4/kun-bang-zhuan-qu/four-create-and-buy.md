---
description: "Crea un token en Four.meme y compra en el acto con varios monederos en el mismo bloque. Admite logo personalizado, impuestos configurables e importes de compra por monedero."
---

# Crear un token en FOUR y comprar en bundle

La **zona Four de GTokenTool** agrupa «crear un token de Four.meme» y «la primera compra desde varios monederos» en un solo paquete de transacciones: la creación y las compras de cada monedero caen, en lo posible, en el mismo bloque, lo que reduce la ventana en la que un bot puede arrebatarte la primera compra.

En todo el proceso **no hace falta conectar un monedero del navegador**: el pago y la creación los hacen los monederos que importas o generas en la página, y las claves privadas solo se firman en local.

## Videotutorial

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de BSC ([cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Varias direcciones **nuevas**: al menos 1 (la que crea y paga); si quieres que más monederos compren, prepara varias.
4. BNB suficiente en el primer monedero: comisión + coste de creación + gas; los demás reservan unos 0,001 BNB de gas cada uno.
5. El importe de compra de cada monedero (BNB o la moneda del pool elegida).

{% hint style="info" %}
Los nombres, direcciones y saldos de las capturas son solo de ejemplo; al operar, usa tus propios tokens y monederos.
{% endhint %}

## Pasos

### 1. Abre la zona Four y confirma la red

Entra en `https://www.gtokentool.com/bundle` y comprueba que la red de la esquina superior derecha sea **BNB Chain**.

La zona Four solo está disponible en la red principal de BNB Chain; si aparece el aviso «solo BNB Chain», cambia de red.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>Zona Four: crea un token de Four.meme y compra con varios monederos en el mismo bloque</p></figcaption></figure>

### 2. Rellena los datos del token y sube el logo

En «Datos del token» rellena:

* **URL del logo**: pega el enlace de imagen `static.four.meme` que obtienes al subirla en Four.meme; consulta [Subir el logo a FOURMEME](fourmeme-upload-logo.md). Admite JPG / PNG / GIF / SVG y se recomienda no pasar de 1 MB.
* **Nombre del token**: por ejemplo `Token demo de la zona Four`.
* **Símbolo del token**: por ejemplo `FOURDEMO`.
* **Descripción**: una frase sobre el proyecto.
* **Web / X / Telegram**: opcional; si los rellenas, se incluyen en los parámetros de creación.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Rellena los datos, sube el logo y añade las redes sociales si quieres</p></figcaption></figure>

### 3. Elige la moneda del pool

«Moneda del pool» es **BNB** por defecto: compras directamente con BNB. También puedes elegir USDT, USD1, BUSD, U, DOGE o FIST en el desplegable, o pegar el contrato de un token.

A la derecha verás el importe total de recaudación, el importe del primer tramo y la escalera de precios de ese pool; los parámetros cambian según el pool y mandan los que muestre la página.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Elige la moneda del pool; a la derecha aparecen la recaudación y la escalera de precios</p></figcaption></figure>

### 4. Configura los impuestos (opcional)

Sin impuestos, el token es estándar y las compras y ventas no pagan tasa. Si quieres un token con impuestos, marca «Activar impuestos» y rellena:

* **Tasa de compra / tasa de venta**: del 1 % al 10 %.
* **Destino del impuesto**: monedero (marketing/donaciones), quema, dividendos y retorno a liquidez; **la suma debe ser exactamente el 100 %**.
* **Dirección que recibe la parte del monedero**: obligatoria si esa parte no es 0.
* **Participación mínima para dividendos**: solo quien supere esta cantidad cobra dividendos; mínimo 10.000 tokens.

La página muestra en tiempo real «total actual: x %»; solo puedes enviar si suma 100 %.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>Con impuestos activados, las cuatro partidas deben sumar el 100 %</p></figcaption></figure>

### 5. Importa o genera monederos

En «Monederos en lote» pulsa «Generar monederos» o «Importar monederos»:

* **Generar monederos**: indica la cantidad y pulsa «Generar»; se guardan cifrados en el navegador local, así que exporta las claves privadas justo después.
* **Importar monederos**: pega cada clave privada en una línea.

Ten en cuenta:

* Usa direcciones **nuevas** para todos los monederos;
* El primer monedero crea el token y paga todas las comisiones: debe tener saldo suficiente;
* Reserva unos 0,001 BNB de gas de compra en cada monedero;
* Las claves privadas solo se firman en local, no se suben ni se guardan; cámbialos al terminar.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Gestión de monederos: importa claves privadas o genera monederos nuevos</p></figcaption></figure>

### 6. Define el importe de compra de cada monedero

Rellena fila por fila la columna «Importe de compra (BNB)». Si todos compran lo mismo, usa «Importe de compra unificado» + «Aplicar a todos»; para comprar con todo el saldo, pulsa «Máx.» en esa fila.

La página suma el «Total de compras» y las comisiones. Con 3 monederos, se enviarán **5 transacciones**: creación + comisión + 3 compras.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>Genera 3 monederos y rellena el importe de compra de cada fila</p></figcaption></figure>

### 7. Pulsa «Crear y comprar primero»

Revisa la comisión y el total de compras, y pulsa «Crear y comprar primero». La página ejecuta en orden:

1. Firma el inicio de sesión en la API de Four;
2. Sube el logo (si elegiste una imagen local);
3. Prepara los parámetros de creación;
4. Calcula la dirección del token que se va a crear;
5. Simula todo el paquete: si algo falla, se detiene sin gastar;
6. Firma en local y envía las transacciones.

Si todo va bien, debajo verás la **dirección del contrato** del token creado; puedes copiarla o pulsar «Ir al bot de capitalización» para seguir operando con esa dirección.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Revisa la comisión y el total de compras y pulsa crear</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Creación completada: se muestran la dirección del token y los pasos realizados</p></figcaption></figure>

## Resultado y avisos

* La creación, la comisión y las compras de cada monedero se empaquetan, en lo posible, en el mismo bloque; suele confirmarse en 1–2 minutos, pero no garantiza comprar al precio más bajo.
* Comisión escalonada: hasta 10 direcciones, 0,03 BNB por dirección; a partir de 11, 0,005 BNB por dirección. La paga el primer monedero; el coste de creación, los importes de compra y el gas de cada monedero van aparte.
* Si alguna transacción del paquete falla en la simulación, se detiene sin gastar; guarda la dirección del token que muestra la página al terminar.
* En los tokens con impuestos, las cuatro partidas deben sumar el 100 %; después de crear es difícil cambiarlo, así que revísalo antes de enviar.
* Las claves privadas solo se firman en local; usa monederos nuevos y cámbialos al terminar.

## Preguntas frecuentes

### P: ¿Cuánto cuesta esta función?

**R:** Es escalonada: hasta 10 direcciones, **0,03 BNB por dirección**; a partir de 11, todas a **0,005 BNB por dirección**. La paga el primer monedero. El coste de creación, los importes de compra y el gas de cada monedero van aparte.

### P: ¿Cuántos BNB necesito?

**R:** El primer monedero debe cubrir «todas las comisiones + coste de creación + su importe de compra + gas»; los demás preparan «importe de compra + unos 0,001 BNB de gas». Puedes comprobar el «Total de comisiones» y el «Total de compras» que muestra la página.

### P: ¿Por qué aparece «simulación fallida»?

**R:** Lo habitual es que a algún monedero le falte BNB, que no haya saldo de la moneda del pool o que la distribución de impuestos no sume 100 %. La página indica qué transacción falló; corrígela y reintenta; la simulación no gasta dinero.

### P: ¿Dónde veo el token después de crearlo?

**R:** La página muestra la dirección del contrato; puedes abrirla en Four.meme o en el explorador de bloques. Cuando la curva de Four.meme llega al 100 %, el token migra a PancakeSwap según las reglas oficiales de Four.meme.

### P: ¿Token estándar o con impuestos?

**R:** Si no necesitas impuesto de transacción, deja «Activar impuestos» sin marcar; actívalo si quieres marketing, dividendos, quema o retorno a liquidez. Las cuatro partidas del impuesto deben sumar 100 %.

### P: ¿Son seguras las claves privadas?

**R:** Solo se firman en el navegador local y nunca se suben al servidor. Usa monederos nuevos y cámbialos al terminar; no operes con monederos donde guardes fondos a largo plazo.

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
