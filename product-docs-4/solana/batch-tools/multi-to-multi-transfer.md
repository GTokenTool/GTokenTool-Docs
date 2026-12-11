---
description: "Transferencia de muchos a muchos en Solana: varios monederos emisores emparejados por filas con varios destinos."
---

# Transferencia de muchos a muchos en Solana

La transferencia de muchos a muchos de GTokenTool sirve para **varios monederos emisores → varios destinos**: la fila N de claves corresponde a la fila N de direcciones. Cada pareja la firma su monedero emisor y paga sus costes; sirve para mover fondos entre muchas cuentas. Se puede combinar con la [transferencia en lote](transfer-token.md) (uno a muchos) y luego con la [recolección en lote](batch-collection.md).

La comisión es de **0,001 SOL por pareja**, pagada por el **monedero emisor de esa pareja** (más la red).

## Videotutorial

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) para conectar la página, si hace falta.
2. Las **claves privadas de los emisores** y los **destinos** correspondientes (el orden de filas debe cuadrar: fila N de clave → fila N de destino).
3. En cada emisor, SOL para **0,001** de comisión, la red y el activo a enviar.
4. Elige **Mainnet (Main)**. La captura puede mostrar «Connect» sin conexión; elige la principal.
5. Las claves solo se firman en el frontend y no se suben; aun así, usa monederos pequeños dedicados y confirma la URL oficial.

## Pasos

La página va en tres pasos: **preparar → confirmar → enviar**. El paso 1 tiene captura nueva; los pasos 2 y 3 se describen según el texto actual; manda el formulario en línea.

### 1. Abre la página y completa «Preparar»

Abre [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

Elige **Solana Mainnet** arriba a la derecha. En «Preparar»:

* **Dirección del token**: el Mint a enviar; **vacío = SOL**.
* **Direcciones emisoras (claves privadas)**: una por línea; puedes subir un archivo o vaciar y reescribir.
* **Direcciones de destino**: una por línea, emparejadas por fila con las claves.

Comprueba que el número de filas coincide y pulsa «Siguiente». El pie indica unos **0,001 SOL** por pareja.

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Paso 1"><figcaption><p>Muchos a muchos · paso 1: preparar</p></figcaption></figure>

### 2. «Confirmar»: cantidad e intervalo

En «Confirmar» la página resume el token, el número de parejas y el coste estimado. Configura:

**Cantidad (elige una):**

* **Importe fijo**: la misma a cada pareja.
* **Todo el saldo**: el disponible de ese token (o SOL).
* **Conservar una cantidad fija**: deja lo indicado y envía el resto.
* **Rango aleatorio**: entre mínimo y máximo.
* **Importe personalizado**: uno por pareja.

**Intervalo (opcional):**

* **Sin intervalo**: envío lo más concurrente posible.
* **Fijo / aleatorio**: envío **secuencial** para reducir picos.

Refresca los saldos, comprueba que cada emisor tiene suficiente y pasa al envío.

{% hint style="warning" %}
Las transferencias en cadena son irreversibles. Un destino equivocado pierde los fondos; revisa fila a fila.
{% endhint %}

### 3. «Enviar» y ver el resultado

En «Enviar» se ejecutan las transacciones. Cuantas más parejas, más tarda; no refresques durante la ejecución. Al terminar puedes ver el estado y el hash de cada una y comprobarlo en [Solscan](https://solscan.io).

{% hint style="info" %}
Las claves solo se usan en local para firmar; la plataforma no las recoge ni las sube. El equipo oficial nunca te pedirá una clave privada. Usa monederos pequeños y cuida el entorno al copiarlas.
{% endhint %}

## Resultado y avisos

* Estado correcto y hash visible en el explorador: la pareja está en la cadena.
* **0,001 SOL por pareja**, pagada por el emisor correspondiente; si a un emisor le falta SOL, su pareja puede fallar.
* Sin intervalo es concurrente; con intervalo, secuencial. Manda el texto del formulario.

## Preguntas frecuentes

### P: ¿Cómo se emparejan claves y destinos?

**R:** Por filas: la clave N envía al destino N. Ambos lados deben tener el mismo número de filas.

### P: ¿Cada pareja puede tener una cantidad distinta?

**R:** Sí. Usa «importe personalizado» o «rango aleatorio».

### P: ¿Son seguras las claves?

**R:** Solo se firman en el frontend y no se guardan en el servidor. Usa monederos pequeños dedicados y confirma que estás en el sitio oficial.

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
