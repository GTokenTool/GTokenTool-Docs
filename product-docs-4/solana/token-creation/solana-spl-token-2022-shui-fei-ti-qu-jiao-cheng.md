---
description: "Con el monedero de permiso de retirada, extrae las tasas retenidas en cada cuenta de un Token-2022."
---

# Retirar tasas de un Token-2022 en Solana

En un Token-2022 con extensión de tasa de transferencia, la comisión de cada transferencia no llega directamente: queda retenida en cada cuenta de tenedor. La herramienta de retirada escanea esos saldos retenidos y los extrae a una cuenta de token a nombre del monedero con permiso de retirada.

Solo sirve para Token-2022 con extensión de tasa. Los SPL estándar, los tokens antiguos y los Token-2022 sin extensión de comisión avisan al cargar que no son compatibles: no retienen comisiones y no hay nada que extraer. Para crear un token con comisión, consulta [Token-2022 con comisión](token-2022-creation.md).

## Antes de empezar

Confirma dos cosas:

* **El monedero conectado debe ser el permiso de retirada actual** (withdraw withheld authority). Si se renunció o nunca se configuró, las tasas retenidas no se pueden liberar y quedan en las cuentas; además, la configuración de la tasa solo la puede cambiar el monedero con permiso.
* **El monedero debe tener al menos 0,052 SOL.** La herramienta paga primero la red y la prioridad para empezar a escanear; la comisión de 0,05 SOL se cobra en la última transacción de retirada.

## Pasos

### 1. Elige el token

Abre «Retirar tasas», elige el Token-2022 de la lista del monedero o pega la dirección. La página lee el mint en la cadena y comprueba si tiene configuración de tasa de transferencia.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Introducir el Token-2022</p></figcaption></figure>

### 2. Conecta el monedero con permiso de retirada

Conecta el monedero que tiene el permiso. La dirección de permiso que muestra la página debe coincidir con la del monedero.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>La dirección de permiso coincide con el monedero</p></figcaption></figure>

### 3. Escanea y extrae

Pulsa escanear y confirma la retirada. La herramienta escanea los saldos retenidos de todas las cuentas del token (incluidas tesorerías de pools y cuentas de programas), mete en la transacción solo las cuentas con retención > 0 y muestra cuántas ha encontrado.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Escanear y extraer</p></figcaption></figure>

* Cada transacción incluye como máximo 30 cuentas; todas comparten un blockhash, se firman una vez y se envían y confirman una a una.
* Las tasas retenidas entran en tu cuenta de token asociada de ese token. Si no existe, se crea en la primera transacción con un alquiler de unos 0,00204 SOL, que se recupera al cerrar la cuenta.
* Al final, la página da el enlace de la última transacción.

## Cómo interpretar el resultado

* Extraer no acuña tokens ni cambia el total: la tasa ya se descontó al pagador en cada transferencia; extraer solo mueve el saldo retenido a tu cuenta.
* La cantidad real puede diferir de «importe × tasa»: la tasa depende de la tasa en puntos básicos y del tope por operación, y el saldo retenido acumula varias transferencias, posiblemente antes y después de un cambio de tasa.
* Si aparece «no hay tasas que extraer», normalmente es que aún no ha habido transferencias desde que se activó la tasa o que ya se extrajeron. Las transferencias a pools o cuentas de programas también tributan y cuentan.
* No se pueden enviar las tasas a otro monedero: la transacción la firma el monedero con permiso y solo va a su propia cuenta de token. Para enviarlas a otra dirección, hay que transferirle antes el permiso de retirada.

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
