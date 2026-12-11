---
description: "Bloquear liquidez en Sui: envía los LP tokens a la dirección de quema para bloquearla para siempre."
---

# Bloquear liquidez en Sui

La forma de bloquear liquidez es enviar los LP tokens del pool a una dirección de quema, para que nadie pueda recuperarlos después; así se demuestra a la comunidad que la liquidez no se va a retirar. Este tutorial usa el envío directo desde el monedero; antes de operar, confirma la red y el saldo para el gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Sui Wallet instalado y con copia de seguridad: [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Los LP tokens a bloquear en el monedero (los que recibiste al añadir liquidez).
3. SUI suficiente para el gas.
4. La dirección de quema: `0x0000000000000000000000000000000000000000000000000000000000000000`

## Pasos

### 1. Abre el monedero y elige enviar

Abre el monedero, pulsa `send` y busca los LP tokens que recibiste al añadir liquidez.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Elige el LP a enviar

Selecciona el LP a bloquear y pulsa `Next Step`.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Escribe la dirección de quema

Pon la dirección de quema (ver preparación) como destino y pulsa `Next Step`.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Elige la cantidad y confirma

Indica la cantidad a enviar (la proporción de liquidez a bloquear), pulsa `confirm` y confirma en el monedero.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Atención: esta operación no se puede deshacer.** Los LP enviados a la dirección de quema no se pueden recuperar nunca.
{% endhint %}

## Resultado y avisos

* Al confirmar, los LP entran en la dirección de quema y la liquidez queda bloqueada para siempre.
* El bloqueo es **irreversible**; confirma bien el token y la cantidad antes de firmar.
* La dirección de quema es la de todo ceros y ninguna clave privada la controla; compruébala.
* El bloqueo solo afecta a la propiedad de los LP, no a la operativa de trading del pool.

## Preguntas frecuentes

### P: ¿Se puede desbloquear después?

**R:** No. La dirección de quema no tiene clave privada; una vez enviados, no se recuperan.

### P: ¿Cómo se controla la proporción bloqueada?

**R:** Por la cantidad enviada: enviar todos los LP equivale a bloquear el 100 %; enviar una parte bloquea esa proporción.

### P: ¿Se puede seguir operando en el pool?

**R:** Sí. El bloqueo solo impide canjear los LP; no afecta a los swaps normales del pool.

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
