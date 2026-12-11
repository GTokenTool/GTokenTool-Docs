---
description: "Despliega un contrato de venta de NFT con acuñación de pago y hasta 8 niveles de recompensas por invitación; define precio, moneda y límites."
---

# Venta de NFT

La venta de NFT despliega en la cadena un contrato con acuñación de pago: los usuarios acuñan al precio y con la moneda que fijes, y los referidores reciben recompensas por nivel. El precio, la moneda de pago, la cantidad máxima y el límite por dirección se fijan al crear y se pueden ajustar después en la consola.

Si solo quieres una colección NFT que se pueda seguir acuñando, sin precio ni recompensas, usa [Crear un NFT](nft-minting.md).

## Antes de empezar

1. Un monedero EVM ([cómo instalar MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) con moneda nativa para la comisión de despliegue y el gas.
2. El nombre, el símbolo y la descripción de la venta.
3. Una imagen del NFT; se puede subir o indicar un enlace `ipfs://` / `https://`.
4. Decide el precio de acuñación, la moneda de pago, la cantidad máxima y el límite por dirección.
5. Si activas recompensas por invitación, planifica los porcentajes de hasta 8 niveles.

## Pasos

### 1. Conecta el monedero y elige la red

Abre [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56) y conecta el monedero. La página comprueba si la red actual tiene desplegada la factory de ventas de NFT.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>Rellena los parámetros de la venta de NFT</p></figcaption></figure>

### 2. Rellena los datos básicos

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Indica nombre de la venta, contrato NFT y moneda de pago</p></figcaption></figure>

* **Nombre de la venta**: por ejemplo `G Token Pass`.
* **Símbolo de la venta**: por ejemplo `GTP`.
* **Descripción de la venta**: se muestra en la página de acuñación.

### 3. Añade los materiales de presentación

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Sube la portada y los materiales de presentación</p></figcaption></figure>

* **Imagen del NFT**: la que se muestra en la página de acuñación; se puede subir o pegar un enlace.
* **Enlace del grupo**: el enlace de Telegram, por ejemplo `https://t.me/gtoken`, que verán los participantes.

### 4. Configura las reglas de venta

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Define precio, límites y fechas</p></figcaption></figure>

* **Precio de acuñación**: cuánto paga el usuario por cada NFT.
* **Moneda de pago**: una de las habituales de la cadena o una dirección ERC-20 manual.
* **Cantidad máxima**: cuántos NFT se venden como máximo en esta ronda.
* **Dirección de cobro**: lo que pagan los usuarios entra en tiempo real aquí; por defecto el monedero actual.
* **Límite por dirección**: cuántos puede acuñar cada dirección; vacío significa sin límite.

### 5. Configura las recompensas por invitación (opcional)

Hasta 8 niveles; cada uno paga al referidor de ese nivel un porcentaje del importe de acuñación. Pulsa «Añadir nivel» para agregar y `✕` a la derecha para eliminar.

### 6. Revisa las comisiones y crea

Al pie aparecen:

* **Comisión de despliegue**: en la moneda de la cadena actual; manda lo que muestre la página.
* **Comisión de plataforma**: un 2 % sobre las ventas de NFT.

Revisa todo y pulsa «Crear venta de NFT»; paga la comisión y el gas en el monedero. Si todo va bien, la página muestra la dirección del contrato de venta.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Revisa las comisiones y crea la venta</p></figcaption></figure>

## Resultado y avisos

* En [Mis ventas de NFT](https://www.gtokentool.com/nft/sales?chainId=56) ves todos los contratos de venta que has creado; pulsa «Consola» para gestionarlos.
* En la consola puedes cambiar el precio de acuñación, las recompensas por invitación y los límites, y seguir acuñando.
* Comparte el enlace de la venta y los usuarios podrán acuñar según las reglas que hayas fijado.

## Preguntas frecuentes

### P: ¿Qué diferencia hay entre la venta de NFT y crear un NFT?

**R:** Crear un NFT solo despliega una colección; la venta de NFT despliega un contrato con precio, moneda de pago, límite de compra y recompensas por invitación, pensado para la venta pública.

### P: ¿Se puede cobrar con mi propio token?

**R:** Sí. La moneda de pago admite las habituales de la cadena y también cualquier dirección ERC-20.

### P: ¿Cuántos niveles de recompensas hay como máximo?

**R:** Hasta 8 niveles; cada uno paga al referidor de ese nivel un porcentaje del importe de acuñación.

### P: ¿Se pueden cambiar el precio y los límites después?

**R:** Sí. El precio de acuñación, las recompensas por invitación y los límites se pueden ajustar en la consola.

### P: ¿Cómo se cobra la comisión de plataforma?

**R:** Un 2 % sobre las ventas de NFT, que se liquida cuando el usuario paga la acuñación; el despliegue cobra aparte una comisión de despliegue.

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
