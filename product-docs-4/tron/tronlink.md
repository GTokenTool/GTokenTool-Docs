---
description: La guía de instalación de TronLink más detallada
---

# Instalar el monedero TronLink

TronLink (conocido en chino como Baobao) es un monedero de criptomonedas basado en TRON pensado para guardar activos de forma segura. Según TronLink, utiliza medidas de seguridad avanzadas para proteger los activos frente a accesos no autorizados y procesa las transacciones de forma rápida y fiable. Admite múltiples activos: una amplia gama de activos de TRON, incluidos TRX, TRC10 y TRC20.

TronLink:

* Monedero descentralizado y autocustodiado, seguro, transparente y estable.
* Soporte completo de la red TRON y del mecanismo de staking.
* La extensión ya admite redes EVM (Ethereum, BSC y BTTC).
* Compatible con los casos de uso Web3 habituales: conecta DApps e interactúa con la cadena sin complicaciones.

## 1. Instalar la extensión de TronLink

TronLink tiene app y extensión de navegador; la app se descarga en la tienda y aquí explicamos la extensión.

Abre la web oficial de TronLink: [https://www.tronlink.org/cn/](https://www.tronlink.org/cn/) y pulsa el icono de Chrome para ir a la página de la extensión.

<figure><img src="../.gitbook/assets/en-tron2-tronlink-site.png" alt=""><figcaption><p>Pulsa el icono de Chrome</p></figcaption></figure>

También puedes entrar directamente en la Chrome Web Store:

[https://chromewebstore.google.com/detail/tronlink/ibnejdfjmmkpcnlpebklmnkoeoihofec?utm\_source=ext\_app\_menu](https://chromewebstore.google.com/detail/tronlink/ibnejdfjmmkpcnlpebklmnkoeoihofec?utm_source=ext_app_menu) y pulsar «Add To Chrome» (Añadir a Chrome).

<figure><img src="../.gitbook/assets/en-tron2-tronlink-store.png" alt=""><figcaption><p>Añadir a Chrome</p></figcaption></figure>

En el diálogo, pulsa «Añadir extensión».

<figure><img src="../.gitbook/assets/3 (9).png" alt=""><figcaption><p>Pulsa «Añadir extensión»</p></figcaption></figure>

En unos segundos la extensión queda instalada y TronLink aparece en la esquina superior derecha de Chrome.

<figure><img src="../.gitbook/assets/4 (7).png" alt="" width="414"><figcaption><p>TronLink</p></figcaption></figure>

## 2. Crear un monedero Tron

Un detalle útil: al abrir la extensión puedes cambiar el idioma, por ejemplo al chino, para manejarla con más comodidad.

<figure><img src="../.gitbook/assets/5 (7).png" alt=""><figcaption><p>Cambiar el idioma</p></figcaption></figure>

### 1. Crear el monedero

Abre la extensión y pulsa crear monedero; aparecen los términos, acepta, pon un nombre y una contraseña (ha de ser compleja, con mayúsculas, minúsculas y números) y pulsa crear para terminar.

<figure><img src="../.gitbook/assets/6 (6).png" alt=""><figcaption></figcaption></figure>

Ahora hay que hacer copia de seguridad de la frase semilla para no perder el monedero. Pulsa «Copia de seguridad», introduce la contraseña, pulsa «Empezar la copia» y avanza.

<figure><img src="../.gitbook/assets/7 (3).png" alt=""><figcaption><p>Copia de seguridad del monedero</p></figcaption></figure>

El monedero te pedirá que veas y copies la frase semilla.

<figure><img src="../.gitbook/assets/8 (2).png" alt=""><figcaption><p>Copiar la frase semilla</p></figcaption></figure>

Después hay que verificarla.

<figure><img src="../.gitbook/assets/9 (2).png" alt=""><figcaption><p>Introducirla 3 veces para verificar</p></figcaption></figure>

Con tres confirmaciones, el monedero da la copia por buena y la verificación termina.

La página principal queda así:

<figure><img src="../.gitbook/assets/10 (1).png" alt="" width="449"><figcaption><p>Interfaz del monedero Tron</p></figcaption></figure>

### 2. Importar un monedero Tron

Elige importar monedero.

<figure><img src="../.gitbook/assets/11 (38).png" alt="" width="458"><figcaption></figcaption></figure>

Acepta los términos tras bajar hasta el final, introduce la frase semilla o la clave privada y pon nombre y contraseña.

<figure><img src="../.gitbook/assets/12 (3).png" alt=""><figcaption></figcaption></figure>

Después, pulsa siguiente y marca las redes del monedero: TronLink admite TRON y también cadenas EVM como ETH o BSC, así que puedes elegir las que necesites.

<figure><img src="../.gitbook/assets/13 (1).png" alt=""><figcaption></figcaption></figure>

En el ejemplo se elige la red TRON; al terminar la importación se entra en la página principal.

<figure><img src="../.gitbook/assets/10 (1).png" alt="" width="449"><figcaption></figcaption></figure>

## 3. Preguntas relacionadas

### 1. Costes

TRON tiene su propio modelo de recursos: energía y ancho de banda, dos recursos del sistema importantes. El ancho de banda mide el tamaño en bytes de la transacción guardada en la base de datos de la cadena: cuanto mayor la transacción, más ancho de banda consume. La energía mide el cálculo que necesita la máquina virtual TVM para ejecutar una operación concreta; como las transacciones de contratos inteligentes necesitan recursos de cálculo, cada transacción con contrato tiene un coste.

### 2. Ancho de banda

Todo tipo de transacciones paga ancho de banda: viajan y se guardan como arrays de bytes, y un byte equivale a una unidad. Por eso el ancho de banda que consume una transacción es igual a su número de bytes. Cuando no hay suficiente, se quema TRX para pagarlo; ahora cada unidad cuesta 0,001 TRX.

### 3. Energía

Al ejecutar un contrato, cada instrucción consume energía, así que los contratos de distinta complejidad consumen cantidades distintas. Durante la ejecución se calcula y descuenta instrucción a instrucción. Cuando la cuenta no tiene energía suficiente, se quema TRX para pagarla; ahora cada unidad cuesta 0,00028 TRX.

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
