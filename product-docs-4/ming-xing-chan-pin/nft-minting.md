---
description: "Despliega una colección NFT ERC-721: nombre, símbolo, descripción, cantidad y portada; después se puede seguir acuñando."
---

# Crear un NFT

Crear un NFT es desplegar una colección ERC-721 en la cadena. Después de crearla se puede seguir acuñando a cualquier dirección, y el nombre, el símbolo, la descripción y la portada se pueden cambiar luego en la consola.

Esta página solo crea la colección, sin venta de pago ni recompensas por invitación. Para una acuñación de pago, consulta [Venta de NFT](nft-sale.md).

## Antes de empezar

1. Un monedero EVM ([cómo instalar MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) con moneda nativa para la comisión de despliegue y el gas.
2. El nombre, el símbolo y la descripción del NFT.
3. Una imagen de portada; se puede subir o indicar un enlace `ipfs://` o `https://`.
4. El límite de emisión; la página admite hasta 7.000.

## Pasos

### 1. Conecta el monedero y elige la red

Abre [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56) y conecta el monedero. La red actual debe tener desplegada la factory de colecciones NFT; la página avisa si no es compatible.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>Rellena los datos de la colección NFT</p></figcaption></figure>

### 2. Rellena los datos de la colección

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Indica nombre, símbolo, cantidad, propietario y portada</p></figcaption></figure>

* **Nombre del NFT**: el nombre de la colección, por ejemplo `G Token Pass`.
* **Símbolo del NFT**: el símbolo, por ejemplo `GTP`.
* **Descripción del NFT**: se escribe en el contrato; puede quedar vacía.
* **Cantidad de NFT**: emisión máxima de la colección, no más de 7.000.
* **Dirección del propietario**: por defecto el monedero actual; también se puede cambiar.
* **URL del logo**: sube la portada o pega un enlace de imagen.

La página calcula de antemano la dirección del contrato tras el despliegue; revísala antes de crear.

### 3. Crea

Revisa la comisión de despliegue y pulsa «Crear NFT»; paga la comisión y el gas en el monedero. Si todo va bien, la página muestra la dirección del contrato NFT.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Revisa la comisión y pulsa «Crear NFT»</p></figcaption></figure>

## Resultado y avisos

* En [Mis NFT](https://www.gtokentool.com/nft/mine?chainId=56) ves todas las colecciones que has creado; pulsa «Consola» para gestionarlas.
* En la consola puedes cambiar el nombre y la portada, y seguir acuñando a cualquier dirección.
* Si quieres precio, límite de compra y recompensas por invitación, despliega por separado un contrato de venta con [Venta de NFT](nft-sale.md).

## Preguntas frecuentes

### P: ¿Qué diferencia hay entre crear un NFT y la venta de NFT?

**R:** Crear un NFT solo despliega una colección, que luego se acuña según necesidad; la venta de NFT despliega un contrato con precio, moneda de pago, límite de compra y recompensas por invitación, pensado para la venta pública.

### P: ¿Cuántos NFT puede tener una colección?

**R:** La página limita a 7.000.

### P: ¿Qué formatos de imagen admite?

**R:** Los habituales JPG, PNG, GIF, SVG, etc.; también puedes indicar un enlace `ipfs://` o `https://`.

### P: ¿Se pueden cambiar el nombre y la portada después?

**R:** Sí. Después de crear la colección, el nombre, el símbolo, la descripción y la portada se pueden cambiar en la consola.

### P: ¿En qué cadena están los NFT creados?

**R:** En la red que tengas seleccionada. Al cambiar de red, se crea un contrato en otra cadena.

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
