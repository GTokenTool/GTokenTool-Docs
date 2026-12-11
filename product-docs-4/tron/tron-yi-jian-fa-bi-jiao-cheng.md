---
description: "Emite un token TRC-20 estándar o con impuestos en Tron con un formulario, sin escribir código."
---

# Crear un token en Tron

La herramienta de Tron de GTokenTool sirve para emitir tokens TRC-20 estándar o con impuestos en Tron: rellena nombre, símbolo, decimales, suministro total y monedero administrador, y firma el despliegue con el monedero; no hay que escribir código.

La comisión de despliegue es fija: **500 TRX**. La energía necesaria se alquila automáticamente a precio de mercado al pulsar crear, sin staking previo: un token estándar necesita unos **720.000** de energía y uno con impuestos unos **950.000**; la página muestra el total estimado con la cotización en tiempo real.

## Videotutorial

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Antes de empezar

1. TronLink o cualquier monedero de navegador que inyecte el objeto de Tron.
2. TRX suficiente: comisión de 500 TRX + alquiler de energía + algo de ancho de banda; manda la cotización de la página.
3. Decide nombre, símbolo, decimales y suministro total; los decimales son un entero de 0 a 18, 6 por defecto.
4. Elige «Red principal». Puedes probar antes en la red de prueba, pero los tokens emitidos allí no tienen valor y las cuentas son independientes.

## Pasos

### 1. Abre la página y conecta el monedero

Abre [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken).

Confirma que la red de arriba a la derecha es «Red principal» y pulsa «Conectar monedero»; elige TronLink y autoriza. El «Plan de energía» de la parte superior muestra la energía y el ancho de banda de la dirección actual; no hace falta hacer staking: al pulsar «Empezar a crear» se alquila lo que falte a precio de mercado.

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Conectar el monedero"><figcaption><p>Confirma la red y conecta el monedero arriba a la derecha</p></figcaption></figure>

### 2. Elige el tipo de token

La página ofrece dos contratos TRC-20:

* **Token estándar**: TRC-20 normal, sin impuesto en las transferencias; unos 720.000 de energía para desplegar.
* **Token con impuestos**: cada transferencia descuenta una comisión de mercado y otra de quema, ambas fijadas al desplegar (0–100 cada una) y no modificables después; la parte de quema va a `0xdead`. Unos 950.000 de energía.

Si solo quieres un token normal, elige el estándar.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Elegir el tipo de token"><figcaption><p>Elige token estándar o con impuestos</p></figcaption></figure>

### 3. Rellena los datos del token

* **Nombre completo**: el nombre del token, por ejemplo `GToken`.
* **Símbolo**: lo que muestran el monedero y las webs de precios, por ejemplo `GT`.
* **Decimales**: entero de 0 a 18, 6 por defecto.
* **Suministro total**: se acuña entero al desplegar a la dirección administradora; el contrato no tiene método de acuñación y el total no cambia después.
* **Dirección administradora**: el monedero que tendrá los tokens, normalmente el conectado. Se registra como owner y solo conserva los permisos de transferencia (transferOwnership) y renuncia (renounceOwnership); no hay pausa, lista negra ni cambio de tasas.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Rellenar los datos del token"><figcaption><p>Rellena los datos del token</p></figcaption></figure>

### 4. Revisa las comisiones y crea

Al pie del formulario aparece el coste del despliegue:

* **Comisión de despliegue**: 500 TRX fijos, cobrados por el contrato de la plataforma.
* **Alquiler de energía**: la energía necesaria se alquila a precio de mercado; el token estándar parte de unos 63 TRX y el token con impuestos es más caro; manda la cotización de la página.
* **Ancho de banda**: reserva además algo de TRX para la quema de ancho de banda.

Confirma que el total «estimado» cabe en el saldo y pulsa «Empezar a crear»; revisa la transacción en TronLink y confirma. Cuando se confirme en la cadena, la página muestra la dirección del contrato del nuevo token y el código fuente usado en el despliegue.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Revisar las comisiones y crear"><figcaption><p>Revisa las comisiones y pulsa «Empezar a crear»</p></figcaption></figure>

### 5. Si necesitas abrirlo (opcional)

La página ofrece el código Solidity usado en el despliegue (Solidity v0.8.6, optimizador activado, 200 rondas, licencia MIT). Si lo envías a TronScan para verificar, el contrato queda marcado como abierto; consulta el tutorial «Abrir el token».

{% hint style="info" %}
El alquiler de energía varía con el mercado; antes de enviar, guíate por el total «estimado» que muestra la página.
{% endhint %}

## Resultado y avisos

* Si la página da la dirección del contrato y aparece en [TronScan](https://tronscan.org), el despliegue ha ido bien.
* El suministro total se acuña al desplegar; después no se puede ampliar.
* Las comisiones de mercado y quema se fijan al desplegar y no se pueden cambiar; la parte de quema va a `0xdead`.
* El owner solo tiene transferencia y renuncia, sin pausa, lista negra ni cambio de tasas.
* La red de prueba y la principal son cadenas independientes: un token de la red de prueba no aparece en la principal.

## Preguntas frecuentes

### P: ¿Hay que hacer staking de energía antes?

**R:** No. Al pulsar «Empezar a crear» se alquila a precio de mercado la energía que falte; basta con tener TRX para la comisión, el alquiler y el ancho de banda.

### P: ¿Cuánto TRX hace falta en total?

**R:** 500 TRX de comisión fija más el alquiler de energía y algo de ancho de banda. La página muestra el total «estimado»; no hay un mínimo fijo de TRX.

### P: ¿Se puede acuñar más después del despliegue?

**R:** No. Tanto el estándar como el token con impuestos acuñan todo el suministro en el constructor y no tienen método mint.

### P: ¿Token estándar o con impuestos?

**R:** Si no necesitas impuesto de transferencia, el estándar. Si quieres descontar comisión de mercado y quema en cada transferencia, el token con impuestos; los dos porcentajes se fijan al desplegar y no se pueden cambiar.

### P: ¿Cómo abro el contrato en TronScan?

**R:** Usa el código Solidity que ofrece la página (v0.8.6, optimizador 200 rondas, licencia MIT), envíalo a verificar en TronScan y, si pasa, el contrato aparece como abierto.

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
