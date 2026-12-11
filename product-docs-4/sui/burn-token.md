---
description: "Quemar tokens en Sui: destruye la parte del monedero desde la gestión de tokens."
---

# Quemar tokens en Sui

La página de gestión de tokens de Sui de GTokenTool incluye la quema: abre «Gestionar tokens», busca o elige el token y cambia a «Quemar» para destruir la parte del monedero, sin entrar en otra página. Quemar reduce el suministro de forma permanente y todo queda en la cadena.

La comisión de plataforma es de **1 SUI por operación**, más gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Ten al menos **2 SUI** en el monedero: 1 de comisión y algo para el gas.
3. Los tokens a quemar deben estar en el monedero conectado.

## Pasos

### 1. Abre la gestión y conecta el monedero

Gestionar tokens: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Confirma que la red es «Mainnet» y pulsa «Conectar monedero»; se recomienda Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Busca o elige el token

En «Buscar token» pega la dirección y pulsa «Buscar», o pulsa el token en «Mis tokens».

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="Elegir el token"><figcaption><p>Busca el token o elígelo en «Mis tokens»</p></figcaption></figure>

### 3. Cambia a «Quemar» e indica la cantidad

Pulsa la pestaña «Quemar» e indica en «Importe» la cantidad a destruir.

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="Quemar"><figcaption><p>Gestión de tokens: zona de la pestaña correspondiente</p></figcaption></figure>

### 4. Pulsa «Quemar» y confirma

Revisa la cantidad y pulsa «Quemar»; confirma en el monedero. La página muestra una comisión de 1 SUI.

### 5. Consulta el resultado

Si sale bien, la página muestra el hash; pulsa para abrir Suiscan y ver la quema.

## Resultado y avisos

* Si la página muestra el hash y aparece en Suiscan, la quema ha ido bien.
* Quemar **reduce el suministro para siempre y no se puede deshacer**; confirma el token y la cantidad antes de firmar.
* Hay que tener el permiso del token (TreasuryCap) para quemar; solo se quema la parte que tiene el monedero.
* Comisión de **1 SUI por operación**, más gas.

## Preguntas frecuentes

### P: ¿Dónde está la quema?

**R:** Abre «Gestionar tokens», busca o elige el token y pulsa la pestaña «Quemar».

### P: ¿Se puede deshacer la quema?

**R:** No. Reduce el suministro para siempre y, al confirmarse, no se puede recuperar; revisa bien la cantidad.

### P: ¿Por qué dice que no hay permiso?

**R:** Quemar requiere el TreasuryCap (permiso de acuñación/quema); si se transfirió a otra dirección o se renunció, no se puede.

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
