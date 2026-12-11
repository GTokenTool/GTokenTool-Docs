---
description: "Con el permiso de congelación, congela o descongela cuentas de un token o varias a la vez."
---

# Congelar cuentas en Solana

La herramienta de congelación permite al proyecto que tiene el permiso de congelación (Freeze Authority) bloquear las cuentas de token de un usuario concreto. Una cuenta congelada no puede recibir ni enviar el token; es el equivalente en cadena a una «lista negra». Después se puede descongelar en cualquier momento. Admite tokens SPL y Token-2022.

Usos habituales: congelar activos robados tras un hackeo para que no se muevan, o limitar acciones de usuarios maliciosos y bots. Admite una dirección o filtrar cuentas de tenedores y hacerlo en lote.

## Antes de empezar

1. Haber conservado el permiso de congelación y que el monedero conectado sea la dirección del permiso. Si se renunció, no se puede usar.
2. La dirección objetivo (a congelar o descongelar): puede ser la cartera tenedora o la cuenta de token.
3. SOL suficiente para la comisión y el gas. El «Resumen» de la derecha muestra el coste (en la captura, 0,05 SOL por una congelación y 0,0001 SOL por dirección en lote; manda la página).

## Pasos

### 1. Abre «Congelar cuentas» y conecta el monedero

Abre [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

Conecta el monedero y elige el nodo **Main**.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Conectar el monedero y elegir la red</p></figcaption></figure>

### 2. Elige el modo: una cuenta o lote

Arriba hay dos modos: «Congelar / descongelar» para una sola dirección y «Congelar / descongelar en lote» para filtrar tenedores y procesar varios (paso 4).

En el modo individual, pulsa «Congelar / descongelar»; sirve para una cartera o una cuenta de token. La cuenta congelada no puede recibir ni enviar el token.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Congelación individual</p></figcaption></figure>

### 3. Indica la dirección y ejecuta «Congelar» o «Descongelar»

Primero indica el token en «Dirección del token». Al cargar, el «Resumen» de la derecha muestra la dirección del permiso de congelación y si el monedero actual lo tiene (solo se puede continuar si dice «el monedero actual tiene permiso»).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Introducir el token</p></figcaption></figure>

Después, en «Dirección de la operación»:

1. **Tipo de dirección**: «cartera tenedora» o «cuenta de token».
2. **Dirección**: la que vas a operar.
3. **Acción**: «Congelar» o «Descongelar».

Al terminar, el resumen muestra el símbolo, la tenencia y el estado de congelación. Revísalo y pulsa el botón de la derecha; confirma en el monedero.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Tipo, dirección y acción</p></figcaption></figure>

### 4. Congelación en lote

Si hay que procesar varias direcciones, pulsa «Congelar / descongelar en lote»: primero filtra los tenedores y luego congela o descongela los seleccionados.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Congelación en lote</p></figcaption></figure>

**① Indica el token**: igual que en el modo individual.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Introducir el token</p></figcaption></figure>

**② Elige tipo y acción**: «cartera tenedora» o «cuenta de token»; «Congelar» o «Descongelar».

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Tipo de dirección y acción</p></figcaption></figure>

**③ Filtros (opcional)**: «valor de la posición» (≥ cuántos SOL) y «saldo del token» (≥ cuánto). El valor se convierte con el precio actual; si rellenas ambos, se mantienen las direcciones que cumplan cualquiera.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Valor y saldo, opcionales</p></figcaption></figure>

**④ Lista blanca (opcional)**: una dirección por línea; no se congelan.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>Lista blanca (exclusiones)</p></figcaption></figure>

**⑤ Genera la lista**: pulsa «Consultar carteras tenedoras»; las direcciones que cumplan entran en la «lista negra» con su número. Revisa la lista una a una, envía el lote y confirma en el monedero.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>Consultar tenedores y generar la lista</p></figcaption></figure>

## Resultado y avisos

* Al terminar, puedes volver a introducir la dirección en el modo individual y mirar el «estado de congelación».
* Congelar solo afecta a la cuenta congelada, no a la circulación general del token.
* Antes de un lote, revisa la lista negra y la blanca para no congelar usuarios normales por error; una congelación errónea se corrige con «Descongelar».

## Preguntas frecuentes

### P: ¿Qué es congelar (lista negra)?

**R:** Es limitar temporalmente las entradas y salidas de un token en una cuenta. Mientras está congelada no puede recibir, enviar ni operar hasta descongelarla.

### P: ¿Quién puede congelar?

**R:** Solo el monedero que tiene el permiso Freeze del token.

### P: ¿Una cuenta congelada puede recibir el token?

**R:** No. No puede recibir ni enviar el token.

### P: ¿Cómo se descongela?

**R:** El monedero con permiso Freeze puede hacerlo desde esta página: elige «Descongelar» como acción.

### P: ¿Afecta a la circulación normal?

**R:** Solo a la cuenta congelada, no al resto del token.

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
