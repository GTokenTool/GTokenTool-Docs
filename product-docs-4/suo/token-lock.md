---
description: Bloquea tokens ERC-20 hasta una fecha concreta y recupéralos al vencer; admite ampliar el plazo y añadir cantidad.
---

# Crear un bloqueo de tokens

El bloqueo de tokens mete una cantidad de tokens en un contrato de lock: nadie puede retirarlos antes de la fecha de desbloqueo. Se usa en asignaciones del equipo, tesorerías de la comunidad, cupos de inversores y cualquier compromiso que deba ser público.

El bloqueo queda registrado en la cadena y la comunidad puede comprobarlo en el explorador de bloques. Al vencer, ve a [Mis bloqueos](https://www.gtokentool.com/lockrecords?chainId=56) y desbloquea para recuperar los tokens.

## Antes de empezar

1. Un monedero EVM ([cómo instalar MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con la moneda nativa para pagar el gas.
2. Los tokens ERC-20 que vas a bloquear y saldo suficiente.
3. Una fecha de desbloqueo futura.

{% hint style="warning" %}
Si el token tiene impuesto de transferencia, dividendos (incluidos los de LP) o un límite de tenencia por dirección, añade antes la dirección del contrato de lock de esta red a la lista blanca o a la lista de exclusión. De lo contrario, la transferencia de bloqueo puede llevar impuesto, los dividendos pueden fallar o el bloqueo puede fallar por superar el límite de tenencia.
{% endhint %}

La página muestra la dirección del contrato de lock de la red actual; cambia según la red.

## Pasos

### 1. Conecta el monedero y elige la red

Abre [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56), conecta el monedero y elige la red.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>Rellena los parámetros del bloqueo de tokens</p></figcaption></figure>

### 2. Rellena los datos del bloqueo

* **Dirección del token**: el contrato ERC-20 que vas a bloquear. Al introducirlo se leen el nombre, el símbolo, los decimales y el saldo del monedero.
* **Cantidad bloqueada**: cuántos tokens bloqueas; no puede superar el saldo del monedero. «Máx.» rellena todo el saldo.
* **Fecha de desbloqueo**: debe ser futura; solo se puede desbloquear al llegar.
* **Nombre del bloqueo**: se escribe en el contrato; puedes dejarlo vacío. Por ejemplo, «Vesting del equipo», hasta 200 caracteres.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Rellena token, cantidad, fecha de desbloqueo y nombre</p></figcaption></figure>

### 3. Envía

La primera vez hay que aprobar el token al contrato de lock; si la aprobación ya cubre la cantidad, se omite y se bloquea directamente.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>Pulsa «Confirmar bloqueo» y completa la aprobación y el bloqueo en el monedero</p></figcaption></figure>

Pulsa «Confirmar bloqueo» y completa en el monedero la aprobación y la transacción de bloqueo. Si todo va bien, verás el bloqueo en [Mis bloqueos](https://www.gtokentool.com/lockrecords?chainId=56).

## Resultado y avisos

* En [Mis bloqueos](https://www.gtokentool.com/lockrecords?chainId=56) puedes ver la cantidad bloqueada, la desbloqueable, la ya desbloqueada y la fecha de desbloqueo.
* Al vencer, pulsa «Desbloquear» para recuperar los tokens.
* Antes del vencimiento todavía puedes:
  * «Ampliar el plazo»: llevar la fecha de desbloqueo a una posterior;
  * «Añadir cantidad»: bloquear más tokens. El contrato solo permite aumentar, no reducir.

El detalle completo está en [Mis bloqueos: desbloquear, ampliar y añadir](lock-records.md).

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Tras crear el bloqueo, aparece en «Mis bloqueos»</p></figcaption></figure>

## Preguntas frecuentes

### P: ¿Se puede desbloquear antes de tiempo?

**R:** No. La fecha está escrita en el contrato de lock y nadie puede retirar antes de que llegue; precisamente por eso el bloqueo da confianza a la comunidad.

### P: ¿Se puede cambiar el plazo?

**R:** Se puede ampliar, nunca adelantar. En «Mis bloqueos», pulsa «Ampliar el plazo» y elige una fecha posterior.

### P: ¿Puedo bloquear en varias veces?

**R:** Sí. Cada bloqueo genera un registro independiente; también puedes pulsar «Añadir cantidad» en un registro existente.

### P: ¿Los datos del bloqueo son públicos?

**R:** Sí. La dirección del contrato, la fecha y la cantidad están en la cadena, y la comunidad puede comprobarlos en el explorador de bloques.

### P: ¿Por qué me pide añadir a la lista blanca si el token tiene impuesto o dividendos?

**R:** Porque el contrato de lock recibe tokens como una dirección normal. Si el token cobra impuesto, reparte dividendos o limita la tenencia por dirección, el bloqueo puede llevar impuesto, repartir mal o fallar. Añade el contrato de lock a la lista blanca o de exclusión antes de bloquear.

### P: He olvidado la fecha de desbloqueo.

**R:** Conecta el monedero con el que bloqueaste y abre [Mis bloqueos](https://www.gtokentool.com/lockrecords?chainId=56); cada registro muestra la fecha y el estado actual.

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
