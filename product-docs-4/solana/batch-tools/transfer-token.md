---
description: "Transferencia en lote en Solana: envía SOL o tokens SPL a varias direcciones con una firma por lote."
---

# Transferencia en lote en Solana

La herramienta de GTokenTool envía SOL o tokens SPL desde **un monedero** a varias direcciones: indicas el token, pegas o subes direcciones y cantidades, y firmas por lotes. Sirve para airdrops, reparto de recompensas y distribución a muchas direcciones.

La comisión es de **0,004 SOL por operación**. En SOL caben hasta **19** direcciones por operación; en tokens SPL, hasta **8**; con más direcciones se divide en varias transacciones y hay que firmar varias veces.

## Videotutorial

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. El SOL o token SPL a enviar y la lista de destinos.
3. SOL suficiente: comisión, red y, si el destino es nuevo, unos **0,001 SOL** de alquiler al enviar SOL.
4. Elige **Mainnet (Main)**. La captura puede mostrar «Connect» sin conexión real; al operar, conecta y elige la principal.

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

Elige **Solana Mainnet** arriba a la derecha y pulsa «Connect». Al conectar, la zona de confirmación muestra el saldo.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Formulario"><figcaption><p>Formulario: activo, direcciones y confirmación</p></figcaption></figure>

### 2. Elige el activo

En «Activo a transferir» indica el Mint; **vacío = SOL**. Con el Mint, se ve el saldo. Admite tokens SPL Token-2022 con comisión.

La página avisa de que una dirección nueva necesita unos **0,001 SOL** de alquiler y de que, al enviar SOL a una nueva, conviene mandar más de **0,002 SOL** para que pueda operar después.

### 3. Indica direcciones y cantidades

En «Direcciones de destino», una por línea:

```
dirección,cantidad
```

También puedes poner solo direcciones y pulsar «Rellenar cantidad automáticamente». Admite:

* **Subir archivo**: direcciones o «dirección,cantidad».
* **Vaciar**: limpia el editor.
* **+ Dirección aleatoria**: genera ejemplos (cámbialos por reales).

El sistema elimina duplicados y muestra el número. A la derecha, «Confirmar» resume total, saldo y número de direcciones.

### 4. Rellenar cantidad (opcional)

Pulsa «Rellenar cantidad automáticamente» y elige:

* **Importe único**: la misma cantidad para todas.
* **Aleatorio por rango**: al azar entre mínimo y máximo.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Importe único"><figcaption><p>Rellenar: importe único</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Aleatorio"><figcaption><p>Rellenar: aleatorio por rango</p></figcaption></figure>

### 5. Revisa y envía

Revisa el resumen y pulsa el botón de envío junto a «Connect» (conectado: enviar). El monedero pide confirmar; firma por lotes.

* SOL: hasta 19 direcciones por operación.
* SPL: hasta 8.

Si se supera el límite, hay que firmar varias veces. Al terminar, la página muestra el resultado.

{% hint style="info" %}
Las claves y la firma se gestionan en el frontend; la plataforma no guarda claves. Si te preocupa, usa un monedero nuevo con poco saldo.
{% endhint %}

## Resultado y avisos

* Si la página indica éxito y puedes comprobarlo en [Solscan](https://solscan.io) con el hash o la dirección, el lote está en la cadena.
* Comisiones y límites según el pie (0,004 SOL por operación; SOL 19, SPL 8).
* Una dirección nueva que recibe SOL ocupa alquiler; un importe muy pequeño puede dejarla sin poder operar.

## Preguntas frecuentes

### P: ¿Cada dirección puede recibir una cantidad distinta?

**R:** Sí. Rellena `dirección,cantidad` o usa «aleatorio por rango».

### P: ¿Cómo se importan las direcciones?

**R:** Pegando o con «Subir archivo»; admite solo direcciones o «dirección,cantidad».

### P: Si direcciones y saldo están bien, ¿por qué falla?

**R:** Suele ser el nodo o la red. Cambia de nodo, refresca y reintenta; confirma que hay SOL para comisión y red.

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
