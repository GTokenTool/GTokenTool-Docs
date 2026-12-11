---
description: Pasos completos para crear un token en Ton con un clic
---

# Crear un token en Ton con un clic

La **herramienta de emisión en un clic de Ton** está pensada para proyectos y desarrolladores: permite crear un token personalizado en TON en muy poco tiempo. Con **cero código, confirmación rápida en la cadena y seguridad**, admite parámetros personalizados y despliega el contrato con un clic.

En el sitio TON de GTokenTool rellenas nombre, símbolo, decimales, suministro inicial, descripción y logo, conectas el monedero y firmas la transacción de despliegue; el Jetton se emite en TON sin escribir código.

## Videotutorial

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Antes de empezar

1. Monedero Tonkeeper ([tutorial de Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. La comisión de plataforma es de **5 TON**; el gas de la cadena se paga aparte y manda lo que muestre la confirmación del monedero. Ten 5 TON para la comisión y algo más para el gas.
3. Logo del token: imagen de menos de 1 MB, preferiblemente PNG de 256×256 con fondo transparente; también vale un enlace de imagen.
4. Datos del token: nombre completo, símbolo, decimales (9 por defecto), suministro inicial y descripción (opcional).
5. Por defecto se usa la red principal de TON; para la red de prueba añade `?testnet` al final de la URL.

## Pasos

### 1. Conecta el monedero

Abre la página de emisión [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create) y pulsa «Conectar monedero» arriba a la derecha.

En la ventana elige **Wallets** y luego **Tonkeeper**; confirma la conexión en el monedero.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Pulsa «Conectar monedero» arriba a la derecha</p></figcaption></figure>

### 2. Rellena los datos del token

**Logo:** pulsa «Subir imagen» para elegir una imagen local (máximo 1 MB) o pega directamente un enlace en el campo. Se recomienda PNG de 256×256 con fondo transparente.

**Nombre completo:** el nombre del token, por ejemplo `GToken Tutorial`, puede llevar espacios, normalmente 1–3 palabras.

**Símbolo:** lo que muestra el saldo en el monedero, por ejemplo `GTD`, normalmente 3–5 letras mayúsculas.

**Decimales:** cifras decimales, 9 por defecto, el valor habitual de TON.

**Cantidad creada:** el suministro inicial que se acuña y se envía al monedero creador al desplegar; admite decimales.

**Descripción:** opcional, una frase sobre el proyecto.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Rellena los datos del token</p></figcaption></figure>

### 3. Revisa las comisiones y despliega

El «Desglose de comisiones» del pie muestra la comisión de plataforma de **5 TON** y el gas de la cadena, que manda según la confirmación del monedero.

Revisa todo y pulsa «Desplegar»; confirma en Tonkeeper y paga. (El título de la ventana puede mostrar «Keeper»: es el mismo monedero; si aún no has conectado, el botón dice «Conectar monedero» y solo cambia a «Desplegar» al conectar.)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>Confirma la transacción en el monedero</p></figcaption></figure>

### 4. Después del despliegue

Si sale bien, la página salta al detalle del token, donde puedes ver el contrato, los tenedores y los datos.

* Para acuñar, cambiar nombre/símbolo/descripción o renunciar a los permisos de administrador, usa «Gestionar token».
* Los tokens nuevos no aparecen solos en la lista de activos de Tonkeeper; actívalos en «Ajustes de tokens» del monedero.

## Resultado y avisos

* Si la página salta al detalle y el contrato aparece en el explorador de TON, el despliegue ha terminado.
* Comisión de plataforma de 5 TON más el gas de la cadena; el importe final manda según la confirmación del monedero.
* El monedero creador es administrador: puede cambiar nombre, símbolo, descripción y logo, y acuñar; cuando ya no quieras cambiar nada, puede renunciar a los permisos (comisión de 2 TON más gas, irreversible).

## Preguntas frecuentes

### P: ¿Qué significa el error 503?

**R:** La conexión de red es inestable; refresca la página y reintenta.

### P: ¿Por qué no veo el token en Tonkeeper?

**R:** Confirma la dirección del monedero (las direcciones TON tienen varias versiones; usa la que emitiste) y mira si el token está activado para mostrarse en «Ajustes de tokens».

### P: ¿Cuánto TON hay que tener?

**R:** 5 TON de comisión de plataforma, más el gas de la cadena. Ten 5 TON para la comisión y algo más para el gas.

### P: ¿Hay límite de caracteres para el nombre y el símbolo?

**R:** Lo que indique la página: el nombre suele ser 1–3 palabras y el símbolo 3–5 letras mayúsculas.

### P: ¿Se pueden cambiar los datos después del despliegue?

**R:** Sí. El monedero creador es administrador y puede cambiar nombre, símbolo, descripción y logo en «Gestionar token», y acuñar; cuando ya no quieras cambiar nada, puede renunciar (2 TON más gas, irreversible).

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
