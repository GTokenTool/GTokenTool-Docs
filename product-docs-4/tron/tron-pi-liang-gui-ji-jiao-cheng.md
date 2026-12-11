---
description: "Reúne en una sola dirección el TRX o los tokens TRC-20 de varios monederos de Tron."
---

# Recolección en lote en Tron

La herramienta de recolección en lote de GTokenTool reúne los TRX o activos TRC-20 de varios monederos en una dirección: pegas las claves privadas de origen, fijas el destino y el importe, y la herramienta firma y envía uno a uno.

La comisión de plataforma es de **2 TRX por cada dirección recolectada**, más la energía; si el origen no tiene energía, la herramienta alquila **65.000** antes de enviar. Las claves privadas solo se usan en la memoria de esta página para firmar en local.

## Videotutorial

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Antes de empezar

1. Una dirección de destino.
2. La lista de claves privadas de origen, una por línea; usa solo monederos temporales dedicados a la recolección, no la clave de tu monedero principal.
3. Cada monedero de origen paga su propio coste de red; las direcciones sin saldo para la comisión se marcan como anómalas.
4. Si recolectas TRC-20, el contrato del token; si recolectas TRX, déjalo vacío.

## Pasos

### 1. Abre la página

Abre [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect).

La recolección no requiere conectar el monedero principal: los activos vienen de las claves que pegas y el destino se indica aparte.

### 2. Configura el destino

* **Dirección del contrato del token**: vacío para recolectar TRX; con un contrato TRC-20, ese token. Al recolectar TRC-20 no se lleva el TRX del monedero.
* **Recolectar en**: la dirección que recibe; todos los monederos de origen envían ahí.
* **Cuánto enviar por monedero**: vacío significa **todo el saldo** del activo actual; también puede ser una cantidad fija.

Al recolectar TRX, la comisión y el ancho de banda se descuentan del monedero de origen.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Configurar el destino"><figcaption><p>Indica la dirección y cuánto enviar por monedero</p></figcaption></figure>

### 3. Importa los monederos de origen

Pega las claves privadas en el cuadro, una por línea, o separadas por comas o espacios.

Las claves solo viven en la memoria de esta página para firmar en local: no se suben, no se guardan en el navegador y no se envían a ningún servidor. Usa solo monederos temporales, nunca la clave de tu monedero principal.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Importar los monederos"><figcaption><p>Una clave por línea; solo se firma en local</p></figcaption></figure>

### 4. Revisa comisiones y direcciones anómalas

* **Comisión**: 2 TRX por cada dirección recolectada; la página la suma primero.
* **Energía**: aparte. Si el origen no tiene energía, se alquilan 65.000 antes de enviar; al recolectar TRX, este coste se descuenta del origen.

Las direcciones sin saldo para la comisión se listan como anómalas y no se firman.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Revisar las comisiones"><figcaption><p>Revisa los 2 TRX por dirección y pulsa «Iniciar recolección»</p></figcaption></figure>

### 5. Inicia la recolección

Pulsa «Iniciar recolección» y confirma según lo que pida la página. Las transacciones se envían en grupos de 5 y los saldos se consultan con 4 direcciones en paralelo.

Si «Cuánto enviar por monedero» queda vacío se envía todo el saldo; con una cantidad fija, cada origen envía solo esa cantidad y el resto se queda.

{% hint style="warning" %}
Si no indicas cantidad, la herramienta se lleva todo el activo del monedero. La primera vez, prueba con un monedero pequeño y confirma que el destino y el importe son correctos antes de ampliar.
{% endhint %}

## Resultado y avisos

* Comisión: 2 TRX por dirección recolectada; la energía va aparte.
* Recolectar TRC-20 no mueve el TRX del monedero; recolectar TRX descuenta comisión y ancho de banda.
* «Cuánto enviar por monedero» vacío significa todo el saldo; con cantidad fija, el resto se queda en el origen.
* Si el origen no tiene energía se alquilan 65.000; al recolectar TRX, ese coste se descuenta del origen.
* Las claves privadas solo se usan en la memoria de la página para firmar, no se suben al servidor ni se guardan en el navegador.

## Preguntas frecuentes

### P: ¿Se suben las claves privadas?

**R:** No. Solo están en la memoria de la página; la transacción se construye y se firma en el navegador y solo se difunde la transacción firmada.

### P: ¿Por qué probar primero con una dirección pequeña?

**R:** La recolección mueve activos reales según las claves que pegas. Con una dirección pequeña confirmas que el destino y el importe son correctos antes de procesar toda la lista.

### P: ¿Para qué son los 2 TRX?

**R:** Es la comisión por recolectar una dirección. La energía de la transferencia es otro coste y, si el origen no tiene, se alquila temporalmente.

### P: ¿Se puede dejar algo de saldo?

**R:** Sí, indica una cantidad fija en «Cuánto enviar por monedero» y el resto se queda en el origen.

### P: ¿Recolectar TRC-20 se lleva también el TRX?

**R:** No. Recolectar TRC-20 solo mueve ese token; el TRX solo se toca al recolectar TRX.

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
