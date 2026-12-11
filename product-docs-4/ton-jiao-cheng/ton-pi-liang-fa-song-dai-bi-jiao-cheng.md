---
description: Pasos completos para enviar tokens en lote en TON
---

# Envío de tokens en lote en TON

La herramienta de envío en lote permite mandar TON nativo o Jetton a muchas direcciones de una vez. Indica el token, pega o sube la lista de destinatarios, revisa la vista previa y firma cada lote en el monedero. Cada lote admite hasta 100 direcciones; la comisión de plataforma es de 0,02 TON por dirección y el gas se paga aparte.

## Videotutorial

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Antes de empezar

1. Monedero Tonkeeper ([tutorial de Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Para enviar TON, ten el importe y el gas; para Jetton, reserva gas según indique la página: lo que sobre se devuelve automáticamente.
3. Lista de destinatarios con dos columnas, dirección e importe; admite pegar, CSV, TXT y XLSX, y hay «Descargar plantilla».
4. Hasta 100 direcciones por lote; comisión de 0,02 TON por dirección.
5. Por defecto, red principal; para la red de prueba añade `?testnet` a la URL.

## Pasos

### 1. Conecta el monedero

Abre [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), pulsa «Conectar monedero» arriba a la derecha, elige Tonkeeper y confirma.

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>Pulsa «Conectar monedero» arriba a la derecha</p></figcaption></figure>

### 2. Elige qué enviar

* **TON nativo**: deja vacía la dirección del token.
* **Otro token (Jetton)**: indica el contrato principal; la página lee nombre, símbolo y decimales.

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>Con la dirección vacía se envía TON nativo</p></figcaption></figure>

### 3. Rellena las direcciones de destino

Tres formas:

* **Pegar**: una dirección por línea, o separadas por comas o espacios.
* **Subir lista**: CSV / TXT / XLSX con dos columnas «dirección, importe»; puedes «Descargar plantilla».
* **Pegar direcciones y completar importes**: si hay muchas, pega solo direcciones y usa «Importe único» a la derecha.

Máximo 100 direcciones por lote; si hay más, se divide solo.

### 4. Rellena los importes

Direcciones e importes se corresponden línea a línea y deben tener el mismo número:

* **Importe único**: el mismo valor para todo el lote; indica y pulsa «Aplicar a todos».
* **Aleatorio por rango**: mínimo y máximo, y se genera un importe al azar por dirección.

Arriba de cada columna aparece el número de entradas válidas; las direcciones mal formadas o las líneas sin importe se marcan en rojo; corrígelas antes de continuar.

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>Direcciones e importes línea a línea; abajo, la vista previa del emparejamiento</p></figcaption></figure>

### 5. Revisa la vista previa y envía

La «Vista previa de emparejamiento» lista dirección, importe y estado. Antes de firmar revisa:

* Que el número de direcciones válidas y el total sean correctos;
* Que la comisión cuadre con las direcciones (0,02 TON por dirección).

Pulsa «Enviar» y confirma lote a lote en el monedero:

* TON: una confirmación por lote.
* Jetton: dos confirmaciones por lote, primero autorizar el contrato de lote para ese lote y luego repartir.

El contrato de lote reserva gas y devuelve lo que sobre.

### 6. Comisiones

* **Comisión de plataforma:** 0,02 TON por dirección.
* **Gas:** manda la confirmación del monedero.
* **Ejemplo:** 100 direcciones = 2 TON de comisión (sin gas), en un solo lote.

## Resultado y avisos

* Tras confirmar cada lote, la página muestra el resultado por lote; puedes comprobarlo en el explorador de TON con el hash o la dirección.
* Si hay más de 100 direcciones se divide automáticamente y se confirma una vez por lote; con Jetton hay dos confirmaciones por lote.
* La comisión se calcula por direcciones reales, 0,02 TON cada una; el gas reservado por el contrato se devuelve si sobra.
* Direcciones e importes deben corresponderse línea a línea; las líneas mal formadas se marcan en rojo y no hay que saltárselas.

## Preguntas frecuentes

### P: ¿Es igual enviar TON que Jetton?

**R:** La lista y la vista previa son iguales, pero con Jetton hay que autorizar primero el contrato de lote para ese lote y luego repartir, así que hay dos confirmaciones por lote; TON se envía directamente con una.

### P: ¿Qué pasa si la lista pasa de 100 direcciones?

**R:** La herramienta la divide en lotes de 100 y pide firma lote a lote. La comisión se calcula por direcciones reales, 0,02 TON cada una.

### P: ¿Por qué el monedero muestra más que la comisión?

**R:** La confirmación incluye el gas y el saldo reservado que necesita el contrato de lote. La comisión de plataforma es solo una parte; el gas no usado suele devolverse.

### P: ¿Por qué hay que confirmar dos veces al enviar Jetton?

**R:** La primera autoriza al contrato de lote para ese lote de tokens; la segunda reparte los tokens según la lista. Hacen falta las dos.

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
