---
description: "Transferencia en lote en Sui: un monedero reparte SUI o tokens a muchas direcciones."
---

# Transferencia en lote en Sui

La herramienta de distribución de GTokenTool incluye cuatro modos: **uno a muchos, muchos a uno, muchos a muchos y con intermediarios**. Este tutorial explica el más usado, «uno a muchos»: enviar SUI o tokens desde un monedero a muchas direcciones. Admite pegar direcciones o subir una lista Excel / CSV / TXT, con importe único o aleatorio por rango.

La comisión de plataforma es de **2 SUI por operación** (manda la página), más gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. SUI suficiente: además de lo que envías, la comisión y el gas.
3. La lista de direcciones de destino (una por línea, con o sin importe).

## Pasos

### 1. Abre la página de transferencia en lote

Transferencia en lote: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

Confirma que la red es «Mainnet» y pulsa «Conectar monedero». A la derecha, «Este módulo» permite cambiar entre los cuatro modos; ahora estás en «uno a muchos».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Elige el token a enviar

En «Destino del airdrop» pulsa el token y elige SUI o el token concreto; a la derecha se muestran tipo, decimales y saldo.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Elegir el token"><figcaption><p>Destino del airdrop: elige el token y mira el saldo</p></figcaption></figure>

### 3. Rellena las direcciones de destino

En «Dirección de destino» escribe dirección e importe por línea (`dirección,importe`), o también:

* **Subir archivo**: importa Excel / CSV / TXT (tabla con columnas de dirección e importe);
* **Pegar**: una por línea, o separadas por comas o espacios;
* Si solo pones direcciones, usa «Importe único» a la derecha para completar de una vez.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Direcciones"><figcaption><p>Destinos: sube un archivo o escribe dirección e importe</p></figcaption></figure>

### 4. Configura los importes

En «Importe» elige «Importe único» o «Aleatorio por rango», indica el valor y pulsa «Aplicar a los N»:

* **Importe único**: la misma cantidad para todas las direcciones;
* **Aleatorio por rango**: genera un importe al azar entre mínimo y máximo para cada una.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Importes"><figcaption><p>Importe único o aleatorio, aplicado a todas</p></figcaption></figure>

### 5. Envía y confirma en el monedero

Revisa direcciones e importes (el número debe corresponder línea a línea con las direcciones de la izquierda) y pulsa enviar; confirma en el monedero.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Comisiones y envío"><figcaption><p>Comisiones: revisa el total y la comisión y envía</p></figcaption></figure>

## Resultado y avisos

* Si la página muestra éxito y la transacción aparece en Suiscan, el lote se ha enviado.
* Comisión de **2 SUI por operación** (manda la página), más gas.
* Direcciones e importes deben corresponder línea a línea; si no coinciden, la validación falla.
* Admite Excel / CSV / TXT o pegar; revisa las direcciones antes de enviar.
* Con muchas direcciones se procesa por lotes y hay que confirmar lote a lote.

## Preguntas frecuentes

### P: ¿Se puede enviar un importe distinto a cada dirección?

**R:** Sí. Rellena «dirección,importe» línea a línea o usa «Aleatorio por rango».

### P: ¿Qué formatos de lista admite?

**R:** Pegar, Excel, CSV y TXT; la tabla debe tener columnas de dirección e importe y la página ofrece plantilla.

### P: ¿Dónde están los otros tres modos?

**R:** En «Este módulo» a la derecha puedes cambiar a «muchos a uno, muchos a muchos y con intermediarios».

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
