---
description: Instala MetaMask desde la web oficial, crea o importa un monedero, guarda la frase semilla y añade la red BNB Chain.
---

# Cómo instalar el monedero MetaMask

MetaMask es un monedero de extensión de navegador compatible con Chrome, Edge, Brave y Firefox, y también tiene app móvil. La clave privada y la frase semilla se guardan solo en tu dispositivo; GTokenTool no las guarda ni puede guardarlas por ti.

Este artículo explica la instalación desde cero en un navegador de escritorio y cómo añadir la red **BNB Chain**. Al final se incluyen las notas para la app móvil.

## Tutorial en vídeo

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## Preparación

1. Un ordenador con Chrome, Edge, Brave o Firefox.
2. Unos 10 minutos y un lugar **offline** para anotar la frase semilla (papel y bolígrafo sirven).
3. Algo de BNB para el gas de futuras operaciones on-chain (instalar el monedero no cuesta nada).

{% hint style="warning" %}
Instala solo desde la web oficial `metamask.io` o desde la tienda oficial de tu navegador. Las búsquedas pueden mezclar extensiones falsas con el mismo nombre; antes de instalar, comprueba que el editor es **metamask.io**.
{% endhint %}

## Pasos

### 1. Instala la extensión del navegador

Abre la [página de descarga de MetaMask](https://metamask.io/download/) y elige tu navegador; también puedes buscar **MetaMask** directamente en Chrome Web Store.

Comprueba el icono del zorro y el editor `metamask.io`, pulsa «Add to Chrome» → «Añadir extensión». Cuando termine, fija el icono en la barra del navegador para abrirlo más fácilmente.

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Busca MetaMask en Chrome Web Store y comprueba que el editor es metamask.io</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>Pulsa «Add to Chrome» para instalar la extensión</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>Pulsa «Añadir extensión» en la ventana del navegador</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>Cuando termine, fija el icono de MetaMask en la barra de herramientas</p></figcaption></figure>

### 2. Crea un monedero nuevo o importa uno existente

Al abrir MetaMask por primera vez, elige:

* **Crear un monedero nuevo**: genera un monedero completamente nuevo, ideal para el primer uso.
* **Importar monedero**: elige esta opción si ya tienes frase semilla o clave privada; introduce las 12 palabras para recuperar el monedero anterior.

Al crear un monedero nuevo hay que definir una **contraseña de acceso**. Esa contraseña solo sirve para desbloquear MetaMask en este equipo; no es la frase semilla ni una contraseña on-chain. Si la olvidas, puedes volver a importar el monedero con la frase semilla.

### 3. Guarda la frase semilla

Después de crear el monedero, MetaMask muestra 12 palabras en inglés: es la **frase semilla (Secret Recovery Phrase)**. Es la única credencial del monedero:

* Anótalas en orden en papel y guárdalas donde solo tú puedas acceder;
* No hagas capturas, no las guardes en la nube y no las envíes por aplicaciones de mensajería;
* Cualquiera que tenga esas 12 palabras puede transferir todos los activos del monedero;
* Pulsa las palabras en orden para confirmar y entra en la página principal.

{% hint style="danger" %}
Si pierdes la frase semilla, el monedero y sus activos no se pueden recuperar; si se filtra, es como entregar el monedero a otra persona. El soporte de GTokenTool nunca te pedirá la frase semilla ni la clave privada.
{% endhint %}

### 4. Añade la red BNB Chain

MetaMask muestra Ethereum por defecto. Pulsa el selector de red en la parte superior del monedero y busca **Binance Smart Chain / BNB Chain** en la lista:

* Si aparece «Añadir», púlsalo y luego «Aprobar» en la ventana del monedero;
* Si ya está activa, selecciónala.

Cuando esté añadida, cambia a BNB Chain: la dirección no cambia y el saldo pasa a mostrarse en BNB.

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>Pulsa el selector de red en la parte superior del monedero</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>Busca Binance Smart Chain en la lista y pulsa «Añadir»</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>Revisa los datos de la red en la ventana del monedero y pulsa «Aprobar»</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Cambia a Binance Smart Chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>Tras el cambio, la dirección no varía y el saldo se muestra en BNB</p></figcaption></figure>

{% hint style="info" %}
Si BNB Chain no aparece en la lista de redes, pulsa «Añadir red personalizada» y rellena:

* Nombre de la red: BNB Chain
* URL del RPC: `https://bsc-dataseed.binance.org/`
* ID de cadena: `56`
* Símbolo de moneda: `BNB`
* Explorador de bloques: `https://bscscan.com`

Guarda y cambia a esa red.
{% endhint %}

### 5. App móvil (opcional)

En el móvil, busca **MetaMask** en App Store o Google Play y comprueba el editor; también puedes escanear el código QR de la página oficial de descarga.

El móvil y el ordenador pueden usar el mismo monedero: en el móvil elige «Importar monedero», introduce las mismas 12 palabras y verás la misma dirección y los mismos activos. No importes la frase semilla en el móvil de otra persona ni en dispositivos que no controles.

## Resultado y avisos

* El icono del zorro aparece en la barra del navegador, la red es **BNB Chain** y la dirección empieza por `0x`.
* Al retirar BNB de un exchange a esta dirección, selecciona la red **BNB Chain (BEP-20)**; si eliges otra red, los activos podrían no llegar.
* Guarda la frase semilla solo offline; si sospechas que se ha filtrado, crea un monedero nuevo y transfiere los activos de inmediato.
* Instalar el monedero es gratis; solo las operaciones on-chain necesitan BNB como gas.

## Preguntas frecuentes

### P: No encuentro el icono del zorro después de instalar.

**R:** Pulsa el icono de extensiones en la esquina superior derecha, busca MetaMask y pulsa el botón de fijar. También puedes abrir `chrome://extensions` para comprobar que la extensión está activa.

### P: He olvidado la contraseña de acceso.

**R:** La contraseña solo desbloquea el monedero en este equipo. En la pantalla de acceso de MetaMask elige «¿Has olvidado la contraseña?», vuelve a importar el monedero con la frase semilla y define una nueva.

### P: ¿Se puede recuperar la frase semilla si la pierdo?

**R:** No. La frase semilla es la única credencial del monedero; ni MetaMask ni GTokenTool pueden recuperarla. Guárdala offline al crear el monedero.

### P: ¿Por qué el monedero muestra 0 BNB?

**R:** Un monedero nuevo no tiene saldo. El saldo aparece cuando envías BNB desde un exchange u otro monedero; al enviar, elige la red BNB Chain.

### P: ¿Es obligatorio añadir BNB Chain?

**R:** Sí, si vas a usar las herramientas de BSC de GTokenTool. Las versiones nuevas de MetaMask pueden incluir BNB Chain en la lista; solo tienes que seleccionarla o pulsar «Añadir».

### P: ¿El monedero del ordenador y el del móvil son el mismo?

**R:** Si importas la misma frase semilla, son el mismo monedero y la misma dirección; si no la importas, son dos monederos independientes.

## Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para las últimas novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación de GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriales en vídeo**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> Aviso de riesgo y exención de responsabilidad
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. El precio de los activos virtuales es muy volátil y operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**
