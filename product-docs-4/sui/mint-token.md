---
description: "Acuñar tokens en Sui: añade suministro a un token ya emitido desde la gestión de tokens."
---

# Acuñar tokens en Sui

La página de gestión de tokens de Sui de GTokenTool incluye la acuñación: abre «Gestionar tokens», busca o elige el token y cambia a la pestaña «Acuñar» para añadir suministro, sin entrar en otra página. Puedes acuñar para varias direcciones a la vez, útil para repartir recompensas o añadir liquidez.

La comisión de plataforma es de **1 SUI por operación** (manda la página), más el gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Ten al menos **2 SUI** en el monedero: 1 de comisión y algo para el gas.
3. El monedero actual debe tener el permiso de acuñación del token (TreasuryCap).

## Pasos

### 1. Abre la gestión y conecta el monedero

Gestionar tokens: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Confirma que la red es «Mainnet» y pulsa «Conectar monedero»; se recomienda Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Busca o elige el token

En «Buscar token» pega la dirección y pulsa «Buscar»; también puedes pulsar el token en «Mis tokens».

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Elegir el token"><figcaption><p>Busca el token o elígelo en «Mis tokens»</p></figcaption></figure>

### 3. Cambia a «Acuñar» e indica dirección y cantidad

Con el token elegido, pulsa la pestaña «Acuñar» de arriba. En el editor rellena «dirección,cantidad» por línea o pulsa «Subir archivo»; «Añadir cantidad automáticamente» rellena todas.

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Acuñar"><figcaption><p>Gestión de tokens: zona de la pestaña correspondiente</p></figcaption></figure>

### 4. Pulsa «Acuñar» y confirma

Revisa las direcciones y cantidades (ojo a los decimales) y pulsa acuñar; confirma y paga en el monedero.

### 5. Consulta el resultado

Si sale bien, la página muestra el hash; pulsa para abrir Suiscan y ver la transacción y la acuñación.

## Resultado y avisos

* Si la página muestra el hash y aparece en Suiscan, la acuñación ha ido bien.
* Solo puede acuñar el monedero con el permiso (TreasuryCap); si se renunció o se transfirió, no se puede.
* La cantidad se interpreta con los decimales del token; revísalos para no acuñar de más o de menos.
* Manda la comisión de la página (ahora 1 SUI por operación), más el gas.

## Preguntas frecuentes

### P: ¿Dónde está la acuñación?

**R:** Abre «Gestionar tokens», busca o elige el token y pulsa la pestaña «Acuñar»; no hay página aparte.

### P: ¿Se puede acuñar para varias direcciones a la vez?

**R:** Sí. Rellena «dirección,cantidad» por línea, una dirección por línea, y firma una vez.

### P: ¿Por qué el botón de acuñar no está disponible?

**R:** Lo habitual es que no hayas elegido token, no hayas conectado el monedero o el monedero actual no tenga el permiso de acuñación.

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
