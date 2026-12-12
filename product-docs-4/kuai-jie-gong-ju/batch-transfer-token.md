---
description: "Envía tokens desde una dirección a muchos destinatarios. Importa un CSV y reparte la misma cantidad o cantidades distintas en una sola transacción, con hasta un 90 % menos de gas."
---

# Transferencia en lote / airdrop

La herramienta de transferencia en lote está pensada para desarrolladores y proyectos que reparten tokens con frecuencia y en grandes cantidades. Con una interfaz sencilla, puedes pasar de importar direcciones a confirmar el envío en menos de un minuto.

## Videotutorial

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Antes de empezar

* Conecta el monedero y confirma la red; deja la moneda nativa para el gas y la comisión.
* Prepara el activo: deja vacía la dirección del token para enviar la moneda nativa, o indica un contrato ERC-20 / BEP-20.
* Prepara direcciones e importes en un CSV / TXT, o pega «dirección,importe» una por línea.
* Comisión: 0,01 de la moneda nativa por cada lote de 200 direcciones; se cobra por lote.

## Pasos

### 1. Conecta el monedero

Abre [Airdrop en lote](https://gtokentool.com/sendertoken?chainId=56), conecta el monedero y confirma la red.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Conecta el monedero y confirma la red</p></figcaption></figure>

### 2. Indica el activo y la lista

Si dejas vacía la dirección del token, se envía la moneda nativa; si indicas un contrato ERC-20, se aprueba una vez por el total. Puedes subir direcciones e importes en CSV/TXT o pegarlos directamente, una línea por entrada.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Con las direcciones y los importes, a la derecha aparece el número de entradas válidas</p></figcaption></figure>

### 3. Revisa la comisión y envía

Si pasas de 200 direcciones se divide automáticamente en lotes, y la comisión se cobra por lote; revisa el importe y pulsa enviar, confirmando lote a lote en el monedero.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Revisa la comisión y envía</p></figcaption></figure>

## Resultado y avisos

* Cada lote admite hasta 200 direcciones; si hay más, se divide y se confirma una vez por lote.
* Los ERC-20 se aprueban solo en el primer lote y se reutiliza la aprobación en los siguientes; la moneda nativa no necesita aprobación.
* La comisión se cobra por lote, no por número de direcciones; el gas va aparte.
* Antes de enviar se validan direcciones e importes, y los formatos incorrectos se marcan antes de pagar.

## Preguntas frecuentes

### P: ¿Qué es una transferencia en lote?

**R:** Enviar tokens a varias direcciones a la vez, de forma eficiente y con menos gas.

### P: ¿Cómo se calcula la comisión?

**R:** 0,01 de la moneda nativa por cada 200 direcciones, más barato que transferir una a una.

### P: ¿Puedo enviar BNB?

**R:** Sí, admite tanto tokens como la moneda nativa en lote.

### P: Si falla un envío, ¿me lo devuelven?

**R:** El importe fallido se devuelve automáticamente; lo ya enviado no se revierte.

GTokenTool es una herramienta de automatización para Solana, rápida y segura, que permite lanzar airdrops y distribuciones masivas de SOL y tokens SPL a múltiples direcciones sin escribir código.

### Conecta con GTokenTool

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

