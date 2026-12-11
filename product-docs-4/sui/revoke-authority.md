---
description: "Renunciar a permisos en Sui: abandona la acuñación o la congelación desde la gestión de tokens."
---

# Renunciar a permisos en Sui

La página de gestión de tokens de Sui de GTokenTool incluye «Renunciar a permisos»: abre «Gestionar tokens», busca o elige el token, cambia a la pestaña, marca los permisos a abandonar y envía, sin entrar en otra página. Renunciar es irreversible; confirma el token y el tipo de permiso antes de enviar.

La operación **no cobra comisión (0 SUI)**; solo se paga el gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Ten algo de SUI para el gas.
3. El monedero actual debe tener el permiso que vas a abandonar (acuñación / congelación).

## Pasos

### 1. Abre la gestión y conecta el monedero

Gestionar tokens: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Confirma que la red es «Mainnet» y pulsa «Conectar monedero»; se recomienda Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Busca o elige el token

En «Buscar token» pega la dirección y pulsa «Buscar», o pulsa el token en «Mis tokens».

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="Elegir el token"><figcaption><p>Busca el token o elígelo en «Mis tokens»</p></figcaption></figure>

### 3. Cambia a «Renunciar a permisos» y marca

Pulsa la pestaña «Renunciar a permisos»; la página muestra la dirección del token y dos interruptores:

* **Renunciar al permiso de congelación**
* **Renunciar al permiso de acuñación**

Marca lo que necesites y pulsa «Renunciar a los permisos seleccionados». La página avisa de que «es irreversible; abandona solo los permisos que ya no necesites».

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="Renunciar"><figcaption><p>Gestión de tokens: zona de la pestaña correspondiente</p></figcaption></figure>

### 4. Confirma en el monedero

Confirma la transacción en el monedero. El coste es 0 SUI; solo gas.

## Resultado y avisos

* Renunciar es **irreversible**: sin permiso de acuñación no se puede acuñar más; sin permiso de congelación no se puede congelar ni descongelar.
* Solo puede ejecutarlo el monedero que tiene el permiso; si ya se transfirió, no se puede.
* Confirma el token y el permiso antes de enviar para no afectar a la operación futura.
* Comisión de 0 SUI; solo gas.

## Preguntas frecuentes

### P: ¿Dónde se renuncia?

**R:** Abre «Gestionar tokens», elige el token y pulsa la pestaña «Renunciar a permisos»; no hay página aparte.

### P: ¿Se puede recuperar tras renunciar?

**R:** No. El permiso en cadena no se recupera; confirma el token y el permiso antes.

### P: ¿Qué diferencia hay entre renunciar a la acuñación y a la congelación?

**R:** Sin acuñación no se pueden crear tokens nuevos; sin congelación no se pueden congelar ni descongelar direcciones. Se pueden abandonar por separado.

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
