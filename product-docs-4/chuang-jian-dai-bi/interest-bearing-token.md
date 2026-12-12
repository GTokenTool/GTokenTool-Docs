---
description: "Token de interés compuesto para tenedores: el saldo crece con interés diario compuesto durante un periodo; tarifa de despliegue en BSC 0,05 BNB"
---

# Token de interés compuesto para tenedores

Durante el periodo configurado, el token de interés compuesto hace que el saldo de los tenedores crezca con interés diario compuesto: el saldo aumenta con el tiempo, deja de crecer al terminar el periodo y conserva el valor final, sin volver al principal.

## Videotutorial

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

Es ideal para proyectos con un incentivo claro de tenencia a largo plazo. Los parámetros se pueden configurar al desplegar o dejar desactivados y configurarlos después en la consola del token; una vez iniciado el interés, los parámetros quedan bloqueados.

## Preparación

1. Un monedero EVM: MetaMask o cualquier monedero de extensión compatible. Los pasos están en [Cómo instalar el monedero MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Tarifa: en BSC, **0,05 BNB**; otras redes, según la página. El gas se paga aparte.
3. Datos del token: nombre, símbolo, decimales (18 por defecto) y suministro total. No se pueden cambiar una vez on-chain.
4. Monedero de marketing: dirección que recibe el impuesto; puedes usar «Usar el monedero actual».
5. Parámetros de interés: tasa diaria, fecha de inicio y número de días; si no se activa, no genera interés tras el despliegue.

## Pasos

### 1. Elige la red y conecta el monedero

Abre [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), elige la red, pulsa «Conectar monedero» y selecciona **Injected**.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Elige la red en el menú superior</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

### 2. Elige interés para tenedores y rellena los datos básicos

En «Seleccionar tipo de token» pulsa **Interés para tenedores (compuesto)** y rellena nombre, símbolo, decimales, suministro total y dirección del monedero de marketing.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Elige interés para tenedores y rellena los datos básicos</p></figcaption></figure>

### 3. Configura el interés y las comisiones

En «Opciones de funciones» abre «Ajustes de interés compuesto»: tasa diaria, fecha de inicio y días de vigencia; al terminar, el saldo deja de crecer y mantiene el valor final.

Después configura el impuesto de compra/venta y la recompra de marketing según necesites. La lógica de transacción de los tokens con interés es más compleja y el gas es mayor que en un token estándar.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Configura los parámetros de interés y las comisiones</p></figcaption></figure>

### 4. Revisa las tarifas y despliega

Comprueba la tarifa de **0,05 BNB** y que la comisión de red se calcula aparte. Pulsa «Crear token», revisa red, tarifa y gas, confirma y espera.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Revisa la tarifa de plataforma y pulsa «Crear token»</p></figcaption></figure>

### 5. Después del despliegue

La página muestra la dirección del contrato y el acceso a «Gestión de tokens». Para operar, añade liquidez con la herramienta de creación de pools.

## Resultado y avisos

* Los parámetros se pueden cambiar antes de iniciar el interés; una vez iniciado quedan bloqueados.
* Desactivar el interés solo detiene la generación de interés; se puede reactivar después.
* Al terminar el periodo, el saldo deja de crecer y mantiene el valor final, sin volver al principal.
* Si no activas el interés al desplegar, puedes configurarlo después en la consola del token.
* Los contratos con interés usan más gas; no son ideales para operar con frecuencia en cadenas con gas caro.

## Preguntas frecuentes

### P: ¿Se puede cambiar la tasa después de iniciar el interés?

**R:** No. Se puede cambiar antes de iniciar; una vez iniciado, los parámetros quedan bloqueados.

### P: ¿Qué pasa si desactivo el interés?

**R:** Solo se detiene la generación de interés; el saldo mantiene su valor actual y se puede reactivar después.

### P: ¿Qué pasa al terminar el periodo?

**R:** El crecimiento se detiene, el saldo mantiene el valor final y no vuelve al principal.

### P: ¿Se puede operar justo después de emitirlo?

**R:** No. Antes hay que añadir liquidez con la herramienta de creación de pools.

## Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para las últimas novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación de GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriales en vídeo**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> Aviso de riesgo y exención de responsabilidad
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. El precio de los activos virtuales es muy volátil y operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**

