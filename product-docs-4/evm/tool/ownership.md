---
description: "Lee owner() en la cadena, transfiere la propiedad del contrato a una dirección nueva o renuncia a ella para siempre."
---

# Propiedad: transferir / renunciar al contrato

La herramienta de propiedad lee primero `owner()` del contrato, te muestra quién es el propietario y te deja decidir a quién transferirlo o si renunciar por completo. Después de renunciar, los ajustes de tasa, acuñación y lista negra dejan de funcionar para todos, incluido tú. Las dos operaciones de escritura simulan la ejecución antes de firmar.

## Antes de empezar

1. Abre la herramienta de propiedad: [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56) y cambia la barra superior a la red del token.
2. Prepara el **monedero propietario del contrato**: tanto transferir como renunciar solo los puede iniciar el propietario actual; con otro monedero la página no permite continuar.
3. Antes de transferir, decide la dirección del nuevo propietario (un monedero que puedas gestionar a largo plazo); antes de renunciar, confirma que el monedero de marketing y los dividendos ya llegan bien.

## Pasos

### 1. Indica el token y lee el propietario actual

En la tarjeta «Contrato del token», pega la dirección del token y pulsa «Leer propietario». Debajo aparecen el nombre, el símbolo y los decimales que el propio contrato declara, para confirmar que la dirección es correcta; la línea siguiente muestra «Propietario actual: 0x…». Si el contrato no tiene `owner()`, la página avisa de que no se puede leer.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>Lee owner() y muestra los datos del token y el propietario actual</p></figcaption></figure>

Si el monedero conectado no es el propietario, debajo avisa de «El monedero 0x… no es el propietario de este contrato (0x…); cambia al monedero propietario para operar» y los dos botones siguen en gris.

### 2. Transferir la propiedad

En la tarjeta «Transferir propiedad», indica la dirección del nuevo propietario y pulsa «Transferir propiedad»; confirma en el monedero. El estado pasa de simulación a espera de firma y a confirmada. En la captura de ejemplo el monedero conectado no es el propietario, por eso el botón está en gris; con el monedero propietario se activa.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Indica el nuevo propietario y envía la transferencia</p></figcaption></figure>

### 3. Renunciar a la propiedad

La tarjeta «Renunciar a la propiedad» explica primero las consecuencias: antes de renunciar, confirma que el monedero de marketing y los dividendos están al día; las comisiones se acumulan hasta el «umbral de ajuste» para convertirse automáticamente, y con poco volumen, poca liquidez o demasiadas quemaduras puede que nunca se alcance, y tras renunciar ya no podrás bajar el umbral. Marca «Entiendo que renunciar es irreversible y no se puede recuperar» y pulsa el botón rojo «Renunciar a la propiedad» (también solo disponible con el monedero propietario).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>Marca la confirmación para poder enviar la renuncia</p></figcaption></figure>

## Resultado y avisos

* Tras transferir, el propietario es la dirección nueva; tras renunciar, el propietario es la dirección cero y «Leer propietario» muestra «(propiedad renunciada)».
* Renunciar es irreversible: sin propietario, los métodos de gestión (tasa, acuñación, límites, lista negra) dejan de funcionar para todos.
* Solo el propietario puede enviar estas dos transacciones; los demás monederos ven el aviso y los botones en gris: es una protección de la página, no un error.
* Ambas operaciones solo cuestan gas; la página no cobra comisión.
* Antes de escribir, la página simula la ejecución; si falla, no pagas gas en vano.

## Preguntas frecuentes

### P: ¿Se puede deshacer la renuncia?

**R:** No. Sin propietario, nadie puede volver a llamar a los métodos de gestión; por eso los compradores lo suelen ver como una señal de seguridad.

### P: Aparece «no es el propietario de este contrato».

**R:** El monedero conectado no es el propietario. Cambia al monedero que desplegó o recibió el contrato, vuelve a leer el propietario y opera.

### P: ¿Por qué falla la lectura del propietario?

**R:** Puede que el contrato no tenga `owner()`, o que use otro modelo de permisos (multifirma, AccessControl, administrador de proxy). Estos contratos no se pueden transferir ni renunciar con esta herramienta.

### P: ¿Primero transferir o primero renunciar?

**R:** Si todavía hay alguien que lo gestione, transfiere primero; si quieres que nadie pueda cambiar nada, renuncia. Se puede transferir y luego renunciar, pero no al revés.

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
