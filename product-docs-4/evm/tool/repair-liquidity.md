---
description: Indica la reserva total objetivo y el contrato solo cubre la diferencia para devolver el pool V2 a ese nivel.
---

# Reparar liquidez: llevar un pool V2 a la reserva objetivo

En la reparación de liquidez no se indica «cuánto añadir», sino «cuánto debe tener el pool al final». El contrato lee las reservas en cadena, cubre solo la diferencia «objetivo − actual» y acuña los LP sobrantes al monedero actual; si el objetivo es menor que la reserva actual, revierte.

## Antes de empezar

1. Abre la herramienta de reparación: [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56) y cambia la barra superior a la red del pool.
2. Prepara la dirección del token y confirma la factory del pool y la moneda del otro lado: en «Factory V2» puedes elegir PancakeSwap V2 / FistSwap, y en «Moneda», BNB (nativa), USDT, USD1, BUSD, U, DOGE o FIST.
3. Ten en el monedero los **tokens de ambos lados** (la parte de la diferencia) y gas; el lado nativo se paga con `msg.value` y el lado del token se aprueba automáticamente antes de la transacción por el importe de la diferencia.

## Pasos

### 1. Elige factory y moneda, e indica el token y la reserva objetivo

Elige primero «Factory V2» y «Moneda (el otro lado del pool)»; después, en «Dirección del token (ERC-20)», indica el otro token del pool. Al rellenarlo aparecen el nombre, el símbolo y los decimales, así que una dirección equivocada se ve al momento.

Los dos campos «Reserva objetivo» son el **total final** del pool, no lo que se añade ahora; el «Actual …» de debajo es la reserva existente en cadena. Al terminar, pulsa «Leer pool y calcular diferencia»: hay que pulsarlo otra vez para que el «Detalle del cálculo» se actualice con el nuevo objetivo.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Elige factory y moneda e indica la reserva total objetivo</p></figcaption></figure>

### 2. Revisa el detalle del cálculo

«Detalle del cálculo» fija la diferencia: dirección del par, reserva actual, reserva objetivo, cuánto hay que añadir, LP estimados y precio (no cambia si la proporción objetivo coincide con la actual). La diferencia sale de `calculateTokenAmount` en cadena y la página también la calcula en local para comparar; si no coinciden, avisa de que lo compruebes y no continúes.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Reserva actual, objetivo y cantidad a añadir</p></figcaption></figure>

### 3. Ejecuta la reparación

La tarjeta «Ejecutar» lista primero los saldos de ambos lados y marca en rojo la línea con saldo insuficiente. Pulsa «Ejecutar reparación de liquidez» y se ejecuta por pasos: primero aprueba el token al contrato de reparación; si el otro lado también es un token, el segundo paso aprueba la moneda; por último envía la transacción de reparación. El lado nativo se paga con `msg.value` y no necesita aprobación.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>El saldo insuficiente se marca en rojo para no fallar al pulsar</p></figcaption></figure>

## Resultado y avisos

* Si sale bien, la página muestra «Reparación completada» y el hash, y vuelve a leer el pool; el nuevo «Actual» debe coincidir con el objetivo.
* «LP estimados» es una estimación; la cantidad real depende de las comisiones y se confirma con el recibo y el saldo de LP.
* El objetivo debe ser mayor que la reserva actual o el contrato revierte; si solo quieres revisar el pool, puedes leer sin indicar objetivo y no se calcula diferencia.
* Las dos proporciones deben rellenarse al mismo precio; una proporción torcida equivale a mover el precio tú mismo.
* En cadenas sin contrato de reparación, la página avisa de que «la cadena actual no tiene contrato de reparación de liquidez»; cambia a una cadena compatible.

## Preguntas frecuentes

### P: ¿La reserva objetivo es lo que hay que añadir?

**R:** No. Es el total que tendrá el pool tras la reparación; la página calcula sola la diferencia «objetivo − actual».

### P: ¿La reparación cambia el precio del pool?

**R:** Se añade en la misma proporción por ambos lados y el precio apenas cambia; si la proporción objetivo no coincide con el mercado, equivale a mover el precio a propósito.

### P: ¿Hay que retirar la liquidez y volver a añadirla?

**R:** No. El contrato solo cubre la diferencia y acuña los LP correspondientes directamente, evitando retirar y reconstruir.

### P: ¿Por qué el botón está en gris?

**R:** Si no se ha leído el pool, no se ha calculado la diferencia o el objetivo es menor que la reserva actual, el botón no se activa. Corrige el objetivo y pulsa otra vez «Leer pool y calcular diferencia».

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
