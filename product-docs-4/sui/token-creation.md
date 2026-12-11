---
description: "Emisión de tokens en Sui con un clic: conecta el monedero, rellena los parámetros y firma."
---

# Crear un token en Sui

La herramienta de Sui de GTokenTool no requiere código: conectas el monedero, rellenas nombre y símbolo, subes el logo y con una firma el token queda en la cadena de Sui. Nombre, símbolo y decimales se escriben en los metadatos en cadena y no se pueden cambiar después; el suministro total define cuántos tokens se acuñan la primera vez.

La comisión de plataforma es de **10 SUI por operación**, más el gas de la red.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Si no tienes estos monederos, también vale el monedero Web3 de OKX.
3. Ten al menos **11 SUI**: 10 de comisión y algo más para el gas; si falta saldo, la emisión falla.
4. En el móvil se recomienda el monedero Web3 de OKX, no TP: TP no permite subir logo.

## Pasos

### 1. Abre la página de creación y conecta el monedero

Crear token: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Al entrar, confirma que la red de arriba a la derecha es **Mainnet** y pulsa «Conectar monedero»; autoriza en la extensión. Al conectar, arriba a la derecha aparece tu dirección.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero» arriba a la derecha</p></figcaption></figure>

### 2. Rellena los datos básicos

En «Datos básicos» hay cuatro campos:

* **Nombre del token:** máximo 32 caracteres, solo letras inglesas, números y puntuación inglesa.
* **Símbolo:** hasta 8 caracteres y no puede empezar por un número.
* **Decimales:** se recomiendan 9; con 9 el suministro máximo es 10.000.000.000.
* **Suministro total:** solo enteros; se acuña entero en el monedero conectado.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="Datos básicos"><figcaption><p>Datos básicos: nombre, símbolo, decimales y suministro</p></figcaption></figure>

### 3. Sube el logo y la descripción (opcional)

* **Logo (obligatorio):** admite PNG / JPG / GIF / WebP; puedes subir una imagen o pegar un enlace; se recomienda cuadrada (1000×1000).
* **Descripción (opcional):** una presentación del proyecto, máximo 320 caracteres; se escribe en los metadatos junto con el logo.

### 4. Elige las opciones de función

Las «Opciones de función» cambian las capacidades del contrato y no se pueden añadir después de emitir; elige según lo que necesites:

* **Activar lista negra:** tras emitir, puedes añadir direcciones a la lista negra en «Gestión de tokens → Bloquear».
* **Sufijo personalizado:** el sufijo forma parte del nombre del módulo en el contrato; solo letras minúsculas.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="Opciones"><figcaption><p>Opciones: lista negra y sufijo personalizado</p></figcaption></figure>

### 5. Confirma la emisión y firma

Revisa «Comisión de despliegue: **10 SUI**» (el gas va aparte) y pulsa «Emitir»; confirma y paga en el monedero:

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="Botón y comisión"><figcaption><p>Emisión: comisión de despliegue de 10 SUI</p></figcaption></figure>

Si sale bien, puedes ver la transacción y el token en el [explorador de Sui](https://suiscan.xyz/):

<figure><img src="../.gitbook/assets/en-sui4-suiscan-coin-page.png" alt=""><figcaption><p>Página del token en Suiscan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-suiscan-token-info.png" alt="" width="497"><figcaption><p>Datos del token en Suiscan</p></figcaption></figure>

## Resultado y avisos

* Si la página muestra el hash y la transacción aparece en Suiscan, la emisión ha ido bien.
* Comisión de **10 SUI por operación** más gas; si falta saldo, falla directamente.
* Nombre, símbolo, decimales y opciones se escriben en el contrato y **no se pueden cambiar ni añadir después**; revísalos antes de enviar.
* El suministro inicial se acuña entero en el monedero conectado; después puedes acuñar más o cambiar metadatos en «Gestión de tokens».
* La primera vez conviene probar con parámetros pequeños y emitir de verdad cuando todo esté claro.

## Preguntas frecuentes

### P: ¿Se puede cambiar nombre, símbolo o suministro tras emitir?

**R:** Nombre, símbolo y decimales no se pueden cambiar; el suministro inicial lo fija la emisión. Después se puede acuñar más en «Gestión de tokens → Acuñar», pero hay que tener el permiso de acuñación.

### P: ¿Por qué es obligatorio subir el logo?

**R:** El logo se escribe en los metadatos en cadena; el monedero y el explorador lo leen para mostrar el icono. Si queda vacío, la emisión falla.

### P: ¿Para qué sirven la lista negra y el sufijo personalizado?

**R:** La lista negra da al token capacidad de bloqueo, que se usa en «Gestión de tokens → Bloquear»; el sufijo se escribe en el nombre del módulo para reconocerlo en el explorador. Ninguno se puede añadir después.

### P: ¿Cuánto cuesta crear el token?

**R:** Ahora **10 SUI por operación**, más el gas; manda la «Comisión de despliegue» que muestre la página.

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
