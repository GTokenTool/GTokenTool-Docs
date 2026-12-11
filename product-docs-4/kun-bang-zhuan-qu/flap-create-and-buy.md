---
description: "Crea un token en Flap y compra con varios monederos en el mismo bloque: solo pool interno o creación con salida directa al pool externo, token estándar o con impuestos, y direcciones vanity."
---

# Crear un token en Flap y comprar en bundle

La **zona Flap (mariposa) de GTokenTool** agrupa «crear un token en Flap» y «comprar desde varios monederos en el pool interno» en un solo paquete, de forma que la creación y las compras caigan, en lo posible, en el mismo bloque. La página ofrece dos modos de lanzamiento:

* **Solo bundle del pool interno**: la creación y las compras internas se completan en el mismo bloque y no se pasa al pool externo;
* **Crear y salir directo al pool externo**: tras llenar el pool interno, se sigue comprando en PancakeSwap (mínimo 3 monederos).

En todo el proceso **no hace falta conectar un monedero del navegador**: el pago y la creación los hacen los monederos que importas o generas en la página, y las claves privadas solo se firman en local.

## Videotutorial

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de BSC ([cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Varias direcciones **nuevas**: la primera crea y paga; con solo pool interno, al menos 1; para salir al pool externo, al menos 3 (1 crea, 1 compra en el interno, 1 compra en el externo).
4. BNB suficiente en el primer monedero: comisión + coste de creación + gas; los demás reservan unos 0,001 BNB de gas cada uno.
5. El importe de compra de cada monedero.

{% hint style="info" %}
Los nombres, direcciones y saldos de las capturas son solo de ejemplo; al operar, usa tus propios tokens y monederos.
{% endhint %}

## Pasos

### 1. Abre la zona Flap y elige el modo de lanzamiento

Entra en `https://www.gtokentool.com/flap` y comprueba que la red de la esquina superior derecha sea **BNB Chain**.

En «Modo de lanzamiento» elige:

* **Solo bundle del pool interno**: solo creación + compras internas, sin pasar al pool externo;
* **Crear y salir directo al pool externo**: tras llenar el pool interno, se sigue comprando en PancakeSwap; requiere al menos 3 monederos (1 crea, 1 compra interna, 1 compra externa).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Zona Flap: confirma la red y elige el modo de lanzamiento</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Modos: solo pool interno o creación con salida al pool externo</p></figcaption></figure>

### 2. Prepara los monederos

En «Monederos en lote» pulsa «Generar monederos» o «Importar monederos»:

* **Generar monederos**: indica la cantidad y pulsa «Generar»; se guardan cifrados en el navegador local, así que exporta las claves privadas justo después.
* **Importar monederos**: pega cada clave privada en una línea.

El primero crea el token y paga todas las comisiones; reserva unos 0,001 BNB de gas en cada monedero. Cuando esté listo, pulsa «Siguiente».

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Preparar monederos: genera o importa; el primero crea y paga</p></figcaption></figure>

### 3. Rellena los datos del token

En «Datos del token» rellena:

* **Logo / URL del medio**: sube una imagen o pega un enlace; admite JPG / PNG / GIF / SVG, preferiblemente de menos de 1 MB.
* **Nombre / símbolo / descripción del token**.
* **Moneda del pool**: BNB (nativa) por defecto; también puedes elegir una de las habituales o de acciones listadas, o pegar el contrato de un token.
* **Web / X / Telegram**: opcional.

Cuando esté completo, «Siguiente» se activa; si falta la imagen o el nombre, el asistente lo indica arriba.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Datos del token: logo, nombre, símbolo, descripción, moneda del pool y redes</p></figcaption></figure>

### 4. Configura los impuestos (opcional)

Si no quieres impuesto de transacción, puedes saltarte este paso. Para un token con impuestos, marca «Activar impuestos» y rellena:

* **Tasa de compra / tasa de venta**: del 1 % al 10 %;
* **Periodo de protección anti «minar, retirar, vender»**: de 0 a 365 días; 0 significa desactivado;
* **Distribución del impuesto**: parte al monedero, quema, dividendos y liquidez; **la suma debe ser exactamente el 100 %**;
* **Monedero receptor**: obligatorio si la parte del monedero no es 0;
* **Participación mínima para dividendos**: 10.000 tokens por defecto;
* **Moneda de los dividendos**: la de recaudación, el propio token u otra personalizada.

La página muestra en tiempo real «total actual: x %»; solo puedes continuar si suma 100 %.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>Las cuatro partidas del impuesto deben sumar el 100 %</p></figcaption></figure>

### 5. Activa el vault (opcional)

Si necesitas configurar los impuestos según las reglas de un vault, marca «Activar vault» en «Mostrar más ajustes». El vault exige tener los impuestos activados y usar BNB como moneda del pool.

Orden: elige la fábrica de vaults (o pega la dirección) → pulsa «Leer parámetros del vault» → rellena los campos que pida → continúa. Si no lo necesitas, déjalo sin marcar.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>El vault (Vault) es opcional; requiere impuestos activos y BNB como moneda del pool</p></figcaption></figure>

### 6. Configura las compras

En «Configurar compras» la página divide los monederos en dos grupos, interno y externo (con «solo bundle del pool interno» solo hay interno):

* Cada monedero que participe debe tener un **importe de compra mayor que 0**;
* Si todos compran lo mismo, usa «Importe de compra unificado» + «Aplicar a todos»;
* Para comprar con todo el saldo, pulsa «Todo al máximo según saldo»;
* Los tokens estándar tienen un **límite de posición por monedero (unos 2 % del total)**; si quieres llenar el pool interno de una vez, la página indica cuántos monederos faltan y puede generarlos;
* Los tokens con impuestos no tienen ese límite: la última compra llena el pool interno.

El primer monedero crea y paga todas las comisiones, y también puede comprar; los demás se reparten entre compras internas y externas.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Configurar compras: importe por fila y resumen de comisiones</p></figcaption></figure>

### 7. Revisa y crea

En «Revisar y crear», pulsa primero **Revisar configuración**:

* La revisión genera las direcciones vanity de esta creación (sufijo 7777 para tokens con impuestos y 8888 para estándar, minadas automáticamente por la herramienta);
* Simula cada transacción del paquete: **si pasa, no envía nada ni cobra**;
* Solo cuando la revisión pasa se activa «Confirmar creación».

Al pulsar **Confirmar creación**, la página firma en local y envía en un bundle la comisión de la plataforma, la creación del token y las compras de cada monedero. Si todo va bien, muestra «x transacciones enviadas» y la dirección del contrato del token.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Revisar y crear: primero revisa la configuración y luego confirma</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Revisión superada: no se envió nada ni se cobró</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Creación completada: se muestran la dirección del token y los pasos realizados</p></figcaption></figure>

## Resultado y avisos

* «Solo bundle del pool interno» hace solo creación + compras internas; «Crear y salir directo al pool externo» sigue comprando en PancakeSwap y requiere al menos 3 monederos.
* Los tokens estándar limitan a unos 2 % del total por monedero; para llenar el pool interno hacen falta varios monederos. Los tokens con impuestos no tienen ese límite.
* Los sufijos vanity los genera la herramienta: 7777 con impuestos y 8888 estándar; la revisión solo calcula y simula, no envía ni cobra.
* Comisión: hasta 10 direcciones, 0,03 BNB por dirección; a partir de 11, 0,005 BNB por dirección. La paga el primer monedero; el gas y los importes de compra van aparte.
* Las claves privadas solo se firman en local; usa monederos nuevos y cámbialos al terminar.

## Preguntas frecuentes

### P: ¿Qué modo de lanzamiento elijo?

**R:** Si solo quieres crear y comprar en el pool interno, «Solo bundle del pool interno»; si quieres que, al llenarse el pool interno, el token tenga de inmediato una primera compra en el pool externo de PancakeSwap, elige «Crear y salir directo al pool externo» y prepara al menos 3 monederos.

### P: ¿Por qué el token estándar avisa de que «faltan monederos»?

**R:** Cada monedero puede tener como máximo un 2 % del total. Para llenar el pool interno de una vez hacen falta suficientes monederos; la página indica cuántos faltan y puede generarlos. Los tokens con impuestos no tienen ese límite.

### P: ¿Cuánto cuesta esta función?

**R:** Es escalonada: hasta 10 direcciones, **0,03 BNB por dirección**; a partir de 11, todas a **0,005 BNB por dirección**. La paga el primer monedero. El coste de creación, los importes de compra y el gas de cada monedero van aparte.

### P: ¿«Revisar configuración» gasta dinero?

**R:** No. Solo calcula las direcciones vanity y simula el paquete, sin enviar transacciones ni cobrar; el envío real ocurre al pulsar «Confirmar creación» después de que la revisión pase.

### P: ¿Qué es una dirección vanity?

**R:** Flap exige que la dirección del token creado tenga un sufijo fijo: 7777 para tokens con impuestos y 8888 para estándar. La herramienta mina el salt automáticamente durante «Revisar configuración»; no tienes que hacer nada.

### P: ¿Es obligatorio activar el vault?

**R:** No. Es una función avanzada que configura los impuestos según las reglas de un vault y exige tener impuestos activos y BNB como moneda del pool; para un lanzamiento normal, déjalo sin marcar.

### P: ¿Son seguras las claves privadas?

**R:** Solo se firman en el navegador local y nunca se suben al servidor. Usa monederos nuevos y cámbialos al terminar.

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
