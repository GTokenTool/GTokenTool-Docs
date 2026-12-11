---
description: "Envía NFT desde una dirección a muchos destinatarios. Importa un CSV y reparte en una sola transacción con mucho menos gas."
---

# Envío de NFT en lote

La **herramienta de envío de NFT en lote** de **GTokenTool** resuelve el engorro de transferir NFT a gran escala. Permite **importar muchas direcciones de una vez, ejecutar el lote automáticamente y seguir el estado de cada envío**, con un ahorro notable de gas y de tiempo y una entrega precisa. Está pensada para **proyectos NFT, artistas digitales y gestores de comunidad** que hacen airdrops o incentivos, y mejora la interacción y la difusión de marca.

## Antes de empezar

* Conecta el monedero y confirma la red; deja la moneda nativa para el gas.
* Prepara la dirección del contrato NFT.
* Prepara las direcciones de destino y los tokenId, una línea por entrada.
* Confirma que el monedero actual tiene esos NFT.

## Pasos

### 1. Conecta el monedero e indica el contrato NFT

Abre [Envío de NFT en lote](https://gtokentool.com/sendernft?chainId=56), conecta el monedero e indica el contrato ERC-721 que vas a enviar.

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>Indica la dirección del contrato NFT</p></figcaption></figure>

### 2. Aprueba e indica las direcciones de destino

Primero aprueba el permiso de transferencia de ese contrato NFT al contrato de la herramienta (solo una vez); después rellena «dirección de destino,TokenID» línea a línea, hasta 200 por lote.

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>Indica las direcciones de destino y los TokenID</p></figcaption></figure>

### 3. Revisa y envía

Revisa la comisión y pulsa enviar; confirma la transacción en el monedero.

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>Revisa y envía</p></figcaption></figure>

## Resultado y avisos

* El envío de NFT en lote no cobra comisión de plataforma; solo pagas gas.
* Cada tokenId solo se puede transferir una vez; el número de direcciones y de tokenId debe coincidir.
* Antes de lanzar el lote completo, prueba con una cantidad pequeña y confirma el contrato y los tokenId.

## Preguntas frecuentes

### P: ¿Cómo se calcula la comisión?

**R:** Es gratuito; solo pagas el gas.

### P: Si me equivoco, ¿puedo deshacerlo?

**R:** Las transacciones en cadena no se pueden deshacer; revisa antes de enviar.

### P: Si un envío falla, ¿vuelve el NFT?

**R:** El NFT fallido vuelve automáticamente al monedero de origen.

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
