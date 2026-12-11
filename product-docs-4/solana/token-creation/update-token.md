---
description: "Con el permiso de actualización, cambia nombre, símbolo, logo, descripción y redes del token."
---

# Cambiar los datos del token en Solana

Este tutorial explica cómo cambiar los datos en cadena (metadatos) de un token ya emitido: nombre, símbolo, logo, descripción, web y redes sociales. Se usa para renovar la marca, cambiar el logo o corregir datos mal escritos al crear.

Solo se puede si se conservó el permiso de actualización (Update Authority) y el monedero conectado lo tiene. Si se renunció, los datos ya no se pueden cambiar.

## Videotutorial

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Antes de empezar

1. Un monedero de Solana con el permiso de actualización del token.
2. SOL suficiente para la comisión: actualizar los datos cuesta 0,05 SOL.
3. La dirección del token y los nuevos datos.

## Pasos

### 1. Abre la página y conecta el monedero

Abre [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

Conecta el monedero y elige el nodo **Main**.

<figure><img src="../../.gitbook/assets/en-soltokb-update-connect.png" alt=""><figcaption><p>Conectar el monedero y elegir Main</p></figcaption></figure>

### 2. Indica el token y confirma el permiso

Escribe la dirección; la página carga y muestra los datos actuales.

<figure><img src="../../.gitbook/assets/en-soltokb-update-loaded.png" alt=""><figcaption><p>Introducir el token y cargar los datos</p></figcaption></figure>

Si el monedero no tiene el permiso de actualización, la página muestra que no se puede modificar: cambia a un monedero con el permiso; si se renunció, los datos ya no se pueden cambiar.

<figure><img src="../../.gitbook/assets/en-soltokb-update-noperm.png" alt=""><figcaption><p>Sin permiso</p></figcaption></figure>

### 3. Rellena los nuevos datos

Con el permiso confirmado, rellena lo que quieras cambiar:

**Nombre**: máximo 32 caracteres.

**Símbolo**: máximo 10 caracteres.

**Logo**: máximo 2 MB.

Opcionales:

**Descripción**, **Web**, **Telegram**, **Twitter (X)** y **Discord**.

### 4. Pulsa «Confirmar» y envía

Revisa y pulsa «Aceptar»; cuando el monedero pida confirmar, pulsa «`Confirm`».

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Confirmar en el monedero</p></figcaption></figure>

{% hint style="warning" %}
Normalmente, si se cobra la comisión, los datos se han cambiado. Si el monedero cobra pero la página dice que falló, no pulses otra vez: busca el contrato en el explorador de Solana y comprueba si ya cambió.
{% endhint %}

### 5. Comprueba el resultado

Mira el token en el monedero o búscalo en [Solscan](https://solscan.io/).

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>Comparación de los datos en cadena</p></figcaption></figure>

## Resultado y avisos

* Si el explorador muestra los datos nuevos, ha ido bien. La cadena se actualiza al momento; el monedero tarda en volver a leer los datos.
* Mientras no se renuncie al permiso, se puede cambiar sin límite teórico; aun así, por la estabilidad del proyecto conviene ser prudente.

## Preguntas frecuentes

### P: ¿Qué datos se pueden actualizar?

**R:** Nombre, símbolo, logo, descripción y enlaces.

### P: ¿Cuánto cuesta actualizar?

**R:** 0,05 SOL.

### P: ¿Se aplica al momento?

**R:** Sí; la cadena se actualiza al instante y el monedero cambia cuando vuelve a leer los datos.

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
