---
description: Renuncia a los permisos de acuñación, congelación y actualización del token en Solana. No se puede deshacer.
---

# Permisos en Solana (acuñar, congelar, renunciar)

Este tutorial explica cómo renunciar desde GTokenTool a los tres permisos de un token de Solana: acuñación, congelación y actualización de metadatos. Tras renunciar, esas opciones quedan fijas y el proyecto no puede cambiarlas; es un paso habitual antes de abrir el trading o de generar confianza en la comunidad.

* **Renunciar a la acuñación**: fija el suministro total; no se pueden crear más tokens.
* **Renunciar a la congelación**: no se pueden congelar tokens de ningún tenedor.
* **Renunciar a la actualización**: fija los datos (nombre, icono, etc.); no se pueden cambiar.

{% hint style="success" %}
Los tokens emitidos y con logo subido en GTokenTool llevan estos tres permisos; los emitidos en otras plataformas pueden llevar dos o uno. Independientemente de dónde se creara, se pueden renunciar desde GTokenTool.
{% endhint %}

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Antes de empezar

1. Un monedero de Solana con el permiso correspondiente. Solo el monedero que tiene el permiso puede firmar la renuncia.
2. SOL suficiente (la página muestra 0,05 SOL de comisión).
3. La dirección del token.

## Pasos

### 1. Abre «Renunciar a permisos» y conecta el monedero

Abre [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

Conecta el monedero y elige el nodo **Main**.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-connect.png" alt=""><figcaption><p>Conectar el monedero y elegir Main</p></figcaption></figure>

### 2. Indica el token y carga

En «Dirección del token» pega la dirección y carga. La página muestra los datos (nombre, estándar, suministro) y, abajo, «Control de permisos» con las tres opciones: congelación, acuñación y actualización.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-loaded.png" alt=""><figcaption><p>Introducir el token y cargar</p></figcaption></figure>

### 3. Comprueba si tienes el permiso

Si una opción aparece con un interruptor operativo, el monedero tiene el permiso y puede renunciar.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Permiso sin renunciar</p></figcaption></figure>

Si aparece «Renunciado», el monedero no tiene ese permiso y no puede operar. Solo puedes operar con los permisos que tienes.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-revoked.png" alt=""><figcaption><p>Ya renunciado</p></figcaption></figure>

### 4. Elige y confirma

Activa el interruptor de los permisos a renunciar y pulsa el botón de confirmación (ahora «Confirmar y firmar»); confirma en el monedero y la página indicará que salió bien.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Confirmar en el monedero</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>Aviso de éxito</p></figcaption></figure>

{% hint style="warning" %}
Hay que activar al menos un permiso para que el botón de confirmar se habilite.
{% endhint %}

## Resultado y avisos

* Si la página indica éxito, vuelve a cargar el token y el permiso aparecerá como «Renunciado».
* La renuncia es permanente y no se puede deshacer; confirma que no te has equivocado.
* Renunciar no afecta al trading ni a las transferencias normales.

## Preguntas frecuentes

### P: ¿Se puede recuperar tras renunciar?

**R:** No. Una vez renunciado, es permanente.

### P: ¿Para qué renunciar?

**R:** Da transparencia al proyecto y refuerza la confianza de la comunidad.

### P: ¿Qué permisos son los más importantes?

**R:** Normalmente Mint (acuñar) y Freeze (congelar), para asegurar el suministro y las cuentas de los tenedores.

### P: ¿Afecta al trading del token?

**R:** No; el trading y las transferencias normales siguen funcionando.

## Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
