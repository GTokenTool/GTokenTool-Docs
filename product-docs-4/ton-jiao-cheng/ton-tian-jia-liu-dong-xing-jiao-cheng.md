---
description: Añade liquidez a un pool de STON.fi ya existente; el otro lado se ajusta a la proporción del pool.
---

# Añadir liquidez en TON

La herramienta de añadir liquidez sirve para aportar a un pool de STON.fi **que ya existe**: eliges el par, indicas la cantidad de un lado y la página ajusta el otro según la proporción actual del pool; al confirmar recibes LP. Sirve para aumentar la posición después de crear el pool.

La comisión de plataforma es de **2 TON por operación de monedero**, más gas; admite conectar el monedero o importar clave privada/frase semilla para firmar en local.

## Antes de empezar

1. Monedero Tonkeeper ([tutorial de Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)) o la clave privada/frase semilla que vayas a importar.
2. El pool objetivo ya existe y conoces el par que vas a aportar (por ejemplo TON / USD₮).
3. TON y el Jetton correspondiente en el monedero, preparados en la proporción del pool.
4. Comisión de 2 TON por operación de monedero, más gas.

## Pasos

### 1. Abre la página

Abre [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add).

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="Añadir liquidez"><figcaption><p>Página de añadir liquidez</p></figcaption></figure>

### 2. Elige el par

En «Elegir par» confirma el token base y el de cotización y selecciona el pool de STON.fi correspondiente.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="Elegir par"><figcaption><p>Recuadro: confirma el par TON / USD₮ u otro</p></figcaption></figure>

### 3. Configura las cantidades

En «Cantidad a aportar» rellena uno de los lados:

* **Cálculo automático**: rellena uno y el otro se ajusta a la proporción actual del pool;
* **Manual**: rellena los dos; si la proporción se aleja mucho del pool, la página avisa.

Tras aportar recibes LP tokens según tu participación.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="Cantidades"><figcaption><p>Recuadro: indica la cantidad en TON o en USD₮</p></figcaption></figure>

### 4. Revisa la vista previa

La «Vista previa» de la derecha muestra las cantidades aportadas, los LP estimados, la participación tras aportar, el slippage, la comisión y el gas.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="Vista previa"><figcaption><p>Cantidades, LP estimados, slippage y comisión</p></figcaption></figure>

### 5. Añade liquidez

Pulsa «Añadir liquidez» y confirma en el monedero. Cuando se confirme, los LP entran en tu monedero y las reservas del pool aumentan en ambos lados.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="Botón de añadir"><figcaption><p>Recuadro: conecta y pulsa «Añadir liquidez»</p></figcaption></figure>

## Resultado y avisos

* Si tras confirmar el monedero la página muestra éxito y los LP, la aportación ha terminado; puedes comprobarlo en STON.fi o en el explorador de TON.
* Los dos activos se ajustan a la proporción actual del pool; si solo rellenas un lado, el otro se calcula.
* Comisión de 2 TON por operación más gas; manda la página y la confirmación del monedero.
* El valor de los LP cambia con la proporción del pool e incluye pérdida impermanente; las comisiones se reflejan en el valor del LP.

## Preguntas frecuentes

### P: ¿Los dos lados deben valer lo mismo?

**R:** La página ajusta el otro lado a la proporción actual del pool para que valgan aproximadamente lo mismo; si rellenas manualmente una proporción muy distinta, avisa.

### P: ¿Cuánto cuesta añadir liquidez?

**R:** 2 TON de comisión por operación de monedero, más gas; manda la confirmación.

### P: ¿Cómo se retira después?

**R:** Usa [Retirar liquidez en TON](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng), elige la posición de LP y el porcentaje para recuperar ambos activos.

### P: ¿De dónde vienen los ingresos?

**R:** De las comisiones de trading del pool, que se reflejan en el valor del LP; la página no muestra ingresos diarios por separado.

### P: ¿Se puede añadir desde varios monederos?

**R:** Sí. La página admite operar con monedero o con clave privada; con varios monederos, cada uno firma y se cobra su comisión.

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
