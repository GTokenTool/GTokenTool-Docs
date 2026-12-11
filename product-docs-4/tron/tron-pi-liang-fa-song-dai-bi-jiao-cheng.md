---
description: "Envía TRX o tokens TRC-20 a muchas direcciones desde un monedero, con una firma por lote."
---

# Transferencia en lote en Tron

La herramienta de envío en lote de GTokenTool envía TRX o tokens TRC-20 desde **un monedero** a varias direcciones: pega o sube direcciones e importes, revísalos y firma una vez para enviar por lotes. Sirve para airdrops, reparto de recompensas y transferencias a muchas direcciones.

La comisión de plataforma es de **30 TRX por lote**, con un máximo de **200** direcciones por lote y sin coste por dirección; la energía se paga aparte. TRX y cualquier TRC-20 usan el mismo flujo.

## Videotutorial

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Antes de empezar

1. TronLink o cualquier monedero de navegador que inyecte el objeto de Tron.
2. El TRX o token TRC-20 que vas a enviar y la lista de destinatarios: solo dos columnas, dirección e importe.
3. TRX suficiente: 30 TRX de comisión por lote más la energía; si la lista pasa de 200 direcciones se divide en varios lotes.
4. Elige «Red principal». El contrato de envío en lote solo está desplegado en la red principal y en la de prueba está desactivado.

## Pasos

### 1. Abre la página y conecta el monedero

Abre [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender).

Pulsa «Conectar monedero» arriba a la derecha, autoriza TronLink y deja la red en «Red principal».

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Conectar el monedero"><figcaption><p>Confirma la red y conecta el monedero arriba a la derecha</p></figcaption></figure>

### 2. Elige el activo del airdrop

* **Dirección del token vacía**: envía TRX nativo.
* **Contrato TRC-20**: envía ese token. La primera vez hay que aprobar el total del lote al contrato de envío; después, una sola llamada reparte tu saldo dirección a dirección, sin firmar una por una.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Elegir el activo"><figcaption><p>Vacío para TRX, contrato para TRC-20</p></figcaption></figure>

### 3. Prepara la lista de destinatarios

Dos formas:

* Pegar directamente en el cuadro, una dirección por línea.
* Subir un CSV, TXT o XLSX. La tabla solo necesita dos columnas: dirección e importe; el antiguo `.xls` no vale, guárdalo como `.xlsx` o CSV.

La página ofrece una plantilla. Antes de calcular el total, las direcciones repetidas se fusionan en un solo pago y se listan.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Preparar la lista"><figcaption><p>Pega la lista o sube CSV / TXT / XLSX</p></figcaption></figure>

### 4. Configura los importes

Con la lista lista, hay dos formas:

* **Importe único**: la misma cantidad para todas las direcciones; indica el valor y pulsa «Aplicar a todos».
* **Aleatorio por rango**: mínimo y máximo, repartidos al azar por fila, con hasta 6 decimales.

El importe debe respetar los decimales del token.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Configurar los importes"><figcaption><p>Importe único o aleatorio por rango</p></figcaption></figure>

### 5. Revisa la vista previa y las comisiones

La «Vista previa de emparejamiento» muestra cada fila con su dirección e importe; revísala línea a línea antes de enviar.

El coste tiene dos partes:

* **Comisión**: hasta 200 direcciones por lote, 30 TRX fijos.
* **Energía**: estimada por línea con un dry-run en cadena; si no hay datos, se usan 32.000 de energía como respaldo más un 10 % de margen.

Si la lista pasa de 200 direcciones se divide en lotes consecutivos y cada uno cuesta 30 TRX.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Revisar la vista previa y las comisiones"><figcaption><p>Revisa la vista previa y el coste y pulsa «Iniciar airdrop»</p></figcaption></figure>

### 6. Firma y envía

Una lista solo necesita una firma. Pulsa «Iniciar airdrop» y confirma en TronLink; abajo a la derecha aparecen el progreso y el estado, y al terminar puedes revisar el resultado línea a línea.

{% hint style="info" %}
Al enviar TRC-20 solo se aprueba al contrato de lote el total de este lote; no se toca el resto del saldo del monedero.
{% endhint %}

## Resultado y avisos

* Si la página indica éxito y puedes comprobarlo en [TronScan](https://tronscan.org) con el hash o la dirección de destino, el lote está en la cadena.
* Hasta 200 direcciones por lote; si la lista es más larga se divide y cada lote cuesta 30 TRX.
* Las direcciones repetidas se fusionan antes de calcular el total, para no pagar dos veces a la misma persona.
* El envío en lote solo funciona en la red principal; en la de prueba está desactivado.
* La energía se estima con dry-run; el consumo real lo marca la cadena.

## Preguntas frecuentes

### P: ¿Se cobra por dirección?

**R:** No. Un lote de hasta 200 direcciones cuesta 30 TRX, más la energía de ese lote; otro lote vuelve a costar 30 TRX.

### P: ¿Qué pasa con las direcciones repetidas?

**R:** Se fusionan en un solo pago antes de calcular el total y el resultado se lista en la página.

### P: ¿Cuántas direcciones caben en un envío?

**R:** 200 por lote. Si la lista es más larga se divide en lotes consecutivos, cada uno de 30 TRX.

### P: ¿Por qué no funciona en la red de prueba?

**R:** El contrato de lote solo está desplegado y configurado en la red principal; en la de prueba está desactivado.

### P: ¿Hay que entregar la clave privada a la plataforma?

**R:** No. Conectas el monedero y firma el tuyo; la plataforma no guarda claves privadas.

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
