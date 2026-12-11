---
description: "Sube el logo a Four.meme u otro alojamiento público, obtén el enlace static y pégalo en la zona Four de GTokenTool."
---

# Subir el logo a FOURMEME

La zona Four de GTokenTool no almacena imágenes. Primero hay que subir el logo a Four.meme (u otro alojamiento de imágenes público) y obtener un enlace del tipo `https://static.four.meme/...`; luego se pega ese enlace en el campo «URL del logo» de la zona Four.

## Antes de empezar

1. Una imagen de logo: JPG / PNG / GIF / SVG, preferiblemente de menos de 1 MB.
2. Un navegador que pueda abrir la página de creación de Four.meme.
3. Un monedero de BSC ([cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
4. La zona Four de GTokenTool: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Pasos

### 1. Sube la imagen a Four.meme y copia el enlace static

Abre la página de creación de Four.meme y sube el logo. Luego pulsa F12 para abrir las herramientas de desarrollo del navegador, ve a la pestaña Network y filtra por `static.four.meme`; copia la dirección de la imagen que devuelve la subida.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Tras subir la imagen en Four.meme, busca el enlace static.four.meme en el panel Network</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>Copia el enlace de la imagen</p></figcaption></figure>

Four.meme puede cambiar de diseño; basta con obtener un enlace de imagen que se abra directamente en una ventana de incógnito.

### 2. Pega el enlace en la zona Four y sigue con la creación

Abre la [zona Four](https://www.gtokentool.com/bundle) y, en «Datos del token → URL del logo», pega el enlace en el cuadro «Pegar enlace de imagen».

Cuando la vista previa de la izquierda se vea bien, rellena el nombre, el símbolo y la descripción, y completa la creación siguiendo [Crear un token en FOUR y comprar en bundle](four-create-and-buy.md).

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>Pega el enlace static.four.meme en el campo URL del logo de la zona Four</p></figcaption></figure>

## Resultado y avisos

* La imagen se aloja en Four.meme o en el alojamiento que elijas, no en GTokenTool; GTokenTool solo lleva el enlace a los parámetros de creación.
* El enlace debe ser una dirección `https://` de acceso público; no valen `blob:`, rutas locales ni enlaces que pidan iniciar sesión.
* Los enlaces de `static.four.meme` son los más fiables; si usas otro alojamiento, comprueba antes que se abra en una ventana de incógnito.
* Se recomienda que la imagen no pase de 1 MB; admite JPG / PNG / GIF / SVG.
* Revisa la vista previa antes de enviar; cambiar el logo después de crear puede estar limitado por las reglas de Four.meme.

## Preguntas frecuentes

### P: ¿Dónde subo el logo?

**R:** En la página de creación de Four.meme, siguiendo el paso 1 para obtener el enlace `static.four.meme`. También puedes subirlo a otro alojamiento público y usar un enlace que se abra directamente.

### P: ¿Qué formato debe tener el enlace?

**R:** Se recomienda `https://static.four.meme/...`; otros enlaces `https://` de imagen también sirven, pero deben ser públicos.

### P: He pegado el enlace y la vista previa no aparece.

**R:** Comprueba que el enlace se abra en una ventana de incógnito y que no sea `blob:` ni una ruta local; si no se abre, vuelve a subir la imagen y copia el enlace nuevo.

### P: ¿Qué tamaño de imagen es adecuado?

**R:** Mejor no pasar de 1 MB; las imágenes cuadradas se ven mejor. Admite JPG / PNG / GIF / SVG.

### P: ¿Puedo cambiar el logo después de crear?

**R:** Depende de las reglas de Four.meme y de si el contrato permite actualizar los metadatos. Revisa la vista previa antes de enviar para no tener que cambiarlo después.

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
