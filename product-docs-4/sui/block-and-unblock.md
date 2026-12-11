---
description: "Bloquear y desbloquear en Sui: congela o descongela cuentas desde la gestión de tokens."
---

# Bloquear y desbloquear en Sui

La página de gestión de tokens de Sui de GTokenTool incluye congelar y descongelar: abre «Gestionar tokens», busca o elige el token y cambia a «Congelar cuenta / Descongelar cuenta» para añadir o quitar direcciones de la lista negra, incluido el bloqueo y desbloqueo global, sin entrar en otra página.

El token debe haber activado la lista negra al emitirse y el monedero debe tener el permiso de congelación. La comisión de plataforma es de **1 SUI por operación**, más gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Ten al menos **2 SUI**: 1 de comisión y algo para el gas.
3. El token debe tener activada la lista negra y el monedero actual el permiso de congelación.

## Pasos

### 1. Abre la gestión y conecta el monedero

Gestionar tokens: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Confirma que la red es «Mainnet» y pulsa «Conectar monedero»; se recomienda Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Busca o elige el token

En «Buscar token» pega la dirección y pulsa «Buscar», o pulsa el token en «Mis tokens».

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Elegir el token"><figcaption><p>Busca el token o elígelo en «Mis tokens»</p></figcaption></figure>

### 3. Congela (bloquea una dirección)

Pulsa «Congelar cuenta» e indica en «Dirección» la que vas a bloquear:

* **Bloquear**: añade la dirección a la lista negra.
* **Bloqueo global**: limita todas las transferencias del token; útil para frenar una emergencia.
* **Deshacer bloqueo global**: restaura las transferencias.

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Congelar"><figcaption><p>Gestión de tokens: zona de la pestaña correspondiente</p></figcaption></figure>

Revisa la dirección y pulsa el botón; confirma la transacción en el monedero (1 SUI).

### 4. Descongela (desbloquea)

Pulsa «Descongelar cuenta», indica la dirección a desbloquear, pulsa «Desbloquear» y confirma.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Descongelar"><figcaption><p>Gestión de tokens: zona de la pestaña correspondiente</p></figcaption></figure>

### 5. Consulta el resultado

Si sale bien, la página muestra el hash; pulsa para abrir Suiscan.

## Resultado y avisos

* Si sale bien, se muestra el hash y aparece en Suiscan.
* Una dirección bloqueada no puede recibir ni enviar el token; al desbloquear se normaliza.
* Solo se puede con tokens con lista negra activada y con el permiso de congelación en el monedero.
* Comisión de **1 SUI por operación** (manda la página), más gas; el bloqueo global y el normal se cobran por separado.

## Preguntas frecuentes

### P: ¿Dónde se bloquea?

**R:** Abre «Gestionar tokens», elige el token y pulsa «Congelar cuenta» o «Descongelar cuenta»; no hay página aparte.

### P: ¿Por qué dice que no se puede bloquear?

**R:** El token debe tener activada la lista negra al emitirse y el monedero debe tener el permiso de congelación; hacen falta ambos.

### P: ¿Se puede recuperar tras bloquear?

**R:** Sí. Pasa a «Descongelar cuenta», indica la dirección y envía una vez.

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
