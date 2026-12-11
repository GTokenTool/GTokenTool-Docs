---
description: Añadir liquidez a un par de tokens en Uniswap V2
---

# Añadir liquidez en Uniswap

Uniswap es el exchange descentralizado más usado en Ethereum. Este artículo sigue el flujo estándar de Uniswap V2 para formar un par entre tu token y ETH (u otro token) y añadir liquidez.

## Antes de empezar

1. Un monedero EVM (por ejemplo MetaMask) con los dos activos que vas a aportar.
2. Suficiente ETH en el monedero para pagar el gas.
3. La dirección del contrato del token, para no elegir una moneda falsa con el mismo nombre.
4. La página de liquidez de Uniswap V2.

## Pasos

### 1. Abre la página de creación de liquidez de Uniswap y conecta el monedero

[Abre la página de añadir liquidez de Uniswap](https://app.uniswap.org/positions/create/v2)

Al abrirla, pulsa «Conectar monedero» en la esquina superior derecha.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Abrir Uniswap</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Conectar el monedero</p></figcaption></figure>

### 2. Elige V2

V2 es la versión anterior de Uniswap, con una interfaz y un manejo sencillos; es la opción recomendada para añadir liquidez por primera vez.

### 3. Introduce el par

Elige o pega los contratos de los dos tokens para formar el par al que vas a aportar liquidez.

### 4. Indica las cantidades

Escribe las cantidades de los dos tokens según lo que pida la página; el sistema calcula cuánto hace falta del otro lado según la proporción actual del pool.

### 5. Revisa y crea

Pulsa «Revisar», comprueba que todo esté bien y pulsa «Crear»; por último, confirma la transacción en el monedero.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>Introducir las cantidades</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Confirmar en el monedero</p></figcaption></figure>

## Resultado y avisos

* Al añadir liquidez recibes LP Tokens y ganas una parte de las comisiones del par en proporción a tu aportación.
* La primera vez que añades liquidez de un token normalmente hay que aprobarlo (Approve) antes de confirmar la operación.
* Al retirar recuperas los dos tokens según la proporción del momento, que puede diferir de la de entrada: es la pérdida impermanente.
* Cada paso cuesta gas; revisa en el monedero el importe y la dirección del contrato antes de enviar.

## Preguntas frecuentes

### P: ¿Qué cambia en mis activos al añadir liquidez?

**R:** Recibes LP Tokens y ganas en proporción las comisiones del par (normalmente el 0,3 %). Los ingresos se acumulan en el pool y se retiran junto con la liquidez.

### P: ¿Por qué el botón de añadir liquidez está en gris?

**R:** Puede deberse a que:

* No has conectado el monedero (por ejemplo MetaMask).
* No tienes saldo suficiente del token.
* No has aprobado el token al contrato.
* La cantidad introducida es 0 o no es válida.

### P: ¿Por qué al retirar recibo menos tokens que al entrar?

**R:** Por la pérdida impermanente o por la variación de precios. Si uno de los tokens sube mucho, al retirar recibes más del que bajó y menos del que subió.

### P: ¿Puedo salir cuando quiera después de añadir liquidez?

**R:** Sí, pagando gas. Al salir recuperas los dos tokens según la proporción del momento (puede incluir las comisiones acumuladas).

### P: ¿Por qué un token del par aparece como «-»?

**R:** Puede ser un token nuevo o con poca liquidez. Procede con cuidado: este tipo de pools puede tener un riesgo muy alto.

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
