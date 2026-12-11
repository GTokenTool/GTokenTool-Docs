---
description: Bloquea los LP tokens de un pool de DEX, publica el compromiso de liquidez y recupéralos al vencer.
---

# Bloquear liquidez (LP Lock)

Bloquear liquidez significa bloquear los LP tokens del DEX (los recibos de liquidez). Con los LP tokens bloqueados, nadie puede retirar el pool antes del desbloqueo, y el proyecto puede demostrar públicamente a la comunidad su compromiso con la liquidez.

Lo que se bloquea son los LP tokens, no los dos activos del pool; durante el bloqueo los usuarios pueden seguir comprando y vendiendo con normalidad, solo que la liquidez no se puede retirar.

## Antes de empezar

1. Un monedero EVM ([cómo instalar MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con la moneda nativa para pagar el gas.
2. Un pool de liquidez ya creado y sus LP tokens.
3. Una fecha de desbloqueo futura.

{% hint style="warning" %}
Si el token tiene impuesto de transferencia, dividendos (incluidos los de LP) o un límite de tenencia por dirección, añade antes la dirección del contrato de lock de esta red a la lista blanca o a la lista de exclusión. De lo contrario, la transferencia de bloqueo puede llevar impuesto, los dividendos pueden fallar o el bloqueo puede fallar por superar el límite de tenencia.
{% endhint %}

## Pasos

### 1. Conecta el monedero y elige la red

Abre [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56), conecta el monedero y elige la red.

Si vienes desde la entrada de liquidez de la consola del token, la página rellena el LP token del pool actual y puedes saltar al paso 3.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>Elige el par y resuelve la dirección del LP token</p></figcaption></figure>

### 2. Resuelve la dirección del LP token

* **Router del DEX**: el DEX con el que creaste la liquidez, por ejemplo PancakeSwap V2.
* **Direcciones del par**: los dos tokens del par. Puedes elegir una moneda habitual del pool o pegar cualquier token.
* Pulsa «Resolver dirección LP» y la página deduce la dirección del LP token desde la factory del DEX elegido y muestra el nombre y los decimales.

También puedes pasar a modo manual y pegar directamente el contrato del LP token.

### 3. Rellena los parámetros del bloqueo

* **Cantidad bloqueada (LP tokens)**: no puede superar el saldo del monedero.
* **Fecha de desbloqueo**: debe ser futura.
* **Nombre del bloqueo**: se escribe en el contrato; puedes dejarlo vacío. Por ejemplo, «Liquidez bloqueada 2 años».

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>Elige el par, resuelve el LP y rellena los parámetros del bloqueo</p></figcaption></figure>

### 4. Envía

La primera vez hay que aprobar los LP tokens al contrato de lock; si la aprobación ya es suficiente, se omite.

Pulsa «Confirmar bloqueo de liquidez» y completa la aprobación y el bloqueo en el monedero. Si todo va bien, verás este bloqueo de LP en [Mis bloqueos](https://www.gtokentool.com/lockrecords?chainId=56).

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Revisa y pulsa «Enviar» para aprobar y bloquear en el monedero</p></figcaption></figure>

## Resultado y avisos

* En [Mis bloqueos](https://www.gtokentool.com/lockrecords?chainId=56) aparecen juntos los bloqueos de tokens y de LP, con la cantidad bloqueada, la desbloqueada, la fecha y el estado.
* Al vencer, pulsa «Desbloquear» para recuperar los LP tokens.
* Antes del vencimiento puedes «Ampliar el plazo» o «Añadir cantidad»; el contrato no permite reducir.
* El bloqueo no afecta al trading: los usuarios pueden seguir comprando y vendiendo; solo la liquidez bloqueada no se puede retirar hasta el desbloqueo.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Tras crear el bloqueo, aparece en «Mis bloqueos»</p></figcaption></figure>

## Preguntas frecuentes

### P: ¿Se bloquean tokens o BNB?

**R:** Se bloquean los LP tokens. Los LP tokens representan tu parte del pool; bloquearlos equivale a bloquear la liquidez correspondiente.

### P: ¿Bloquear la liquidez afecta a los usuarios?

**R:** No. Los usuarios pueden seguir comprando y vendiendo; solo el proyecto no puede retirar la parte bloqueada antes del desbloqueo.

### P: ¿Se puede desbloquear antes?

**R:** No. La fecha está escrita en el contrato y no se puede retirar antes.

### P: ¿Se puede cambiar el plazo?

**R:** Se puede ampliar, nunca adelantar. En «Mis bloqueos», pulsa «Ampliar el plazo».

### P: No se resuelve la dirección del LP.

**R:** Comprueba que el DEX es el correcto, que las dos direcciones de token son válidas y que ese par tiene liquidez creada en ese DEX. Si aun así falla, pasa a modo manual y pega el contrato del LP token.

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
