---
description: Envía los resultados del bot de seguimiento de ventas a un grupo de Telegram.
---

# Configurar los avisos de seguimiento de ventas

El bot de seguimiento de ventas puede enviar las compras capturadas y los resultados de venta al grupo de Telegram que indiques. Para usarlo, primero obtén el ID del grupo, invita al bot de avisos y vuelve a la página de seguimiento para pegar el ID.

## Antes de empezar

1. Una cuenta de Telegram y un grupo para recibir los avisos (mejor uno de pruebas).
2. El ID del grupo; se obtiene con un bot (ver abajo). En supergrupos suele empezar por `-100`.
3. La página del bot de seguimiento abierta, lista para rellenar «ID del grupo». Cómo se configura, en [Bot de seguimiento de ventas de Solana](solana-follow-up-robot-tutorial.md).

## Pasos

### 1. Obtén el ID del grupo

Invita en el grupo a <mark style="color:purple;">@raw\_data\_bot</mark> y envía `/start`. Devuelve la información del grupo, incluido el ID. Apúntalo para la página.

Ejemplo (los números son de ejemplo; usa el tuyo):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` es el ID que hay que rellenar. En supergrupos suele empezar por `-100`.

### 2. Invita al bot de avisos

En el mismo grupo invita a <mark style="color:purple;">@hdjfnmdbot</mark>. Después, en la página de seguimiento hay que activar las notificaciones y rellenar el ID para que funcione.

### 3. Rellena el ID en la página

Abre [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Debajo de «Reglas de venta» está «Notificaciones e infraestructura». Es opcional: si no lo rellenas, el seguimiento funciona igual. La página de seguimiento tiene «Notificación de Telegram» activada por defecto. Pega el ID en «ID del grupo», cuyo marcador es «Introduce el ID de tu grupo de Telegram».

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Notificación de Telegram e ID del grupo"><figcaption><p>Pega el ID del grupo en «ID del grupo»</p></figcaption></figure>

Después, inicia el seguimiento y deja la página abierta. Si está bien configurado, el grupo recibirá mensajes de venta. La imagen es un formato antiguo, solo para ver la estructura.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Mensaje de venta en Telegram"><figcaption><p>Formato de aviso (no es el resultado de esta operación)</p></figcaption></figure>

## Resultado y avisos

* Un ID incorrecto, no invitar a <mark style="color:purple;">@hdjfnmdbot</mark> o no activar «Notificación de Telegram» impide recibir mensajes.
* «Notificaciones e infraestructura» es opcional: sin ID también se monitorea, solo que no se envía a Telegram.
* Mantén la página abierta durante el seguimiento o se puede interrumpir el monitoreo y los avisos.
* No publiques IDs personales ni de grupo en sitios públicos.

## Preguntas frecuentes

### P: ¿Por qué no llegan los avisos?

**R:** Comprueba en orden: que invitaste a <mark style="color:purple;">@hdjfnmdbot</mark>; que la página tiene activada «Notificación de Telegram» con el ID correcto; que el seguimiento está iniciado y la página sigue abierta.

### P: ¿Se puede hacer seguimiento sin ID?

**R:** Sí. La página indica que es opcional y que sin rellenarlo se monitorea igual; el ID solo afecta al envío a Telegram.

### P: ¿Dónde se rellena el ID?

**R:** En la página de [Bot de seguimiento de ventas de Solana](solana-follow-up-robot-tutorial.md), en «Notificaciones e infraestructura», con «Notificación de Telegram» e «ID del grupo».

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
