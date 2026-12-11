---
description: Envía los avisos de congelación automática a un grupo de Telegram.
---

# Configurar los avisos de congelación automática

La congelación automática puede enviar lo que detecta al grupo de Telegram que indiques, para que lo confirmes antes de actuar, o usarse junto con la congelación automática. Para ello hay que obtener el ID del grupo, invitar al bot de avisos y, en la página de congelación automática, activar la notificación y pegar el ID.

## Antes de empezar

1. Una cuenta de Telegram y un grupo para recibir avisos (mejor uno de pruebas).
2. El ID del grupo; se obtiene con un bot (ver abajo). En supergrupos suele empezar por `-100`.
3. La página de congelación automática abierta, lista para el «ID del grupo». Cómo se configura, en [Congelación automática en Solana](solana-auto-freeze-tutorial.md).

## Pasos

### 1. Obtén el ID del grupo

Invita a <mark style="color:purple;">@raw\_data\_bot</mark> y envía `/start`; devuelve la información del grupo con su ID. Apúntalo.

Ejemplo (números de ejemplo):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` es el que hay que rellenar; en supergrupos empieza por `-100`.

### 2. Invita al bot de avisos

En el mismo grupo invita a <mark style="color:purple;">@OfflineTxBot</mark>. Después, en la página de congelación automática, activa «Notificación de Telegram» y pega el ID.

### 3. Activa la notificación y pega el ID

Abre [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

En «Ajustes de monitoreo» abre «Ajustes avanzados» (opcional, cerrado por defecto). En esta página «Notificación de Telegram» está **desactivada** por defecto: actívala y pega el ID en «ID del grupo», con el marcador «Introduce el ID de tu grupo de Telegram».

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Activar la notificación y pegar el ID"><figcaption><p>La página tiene la notificación desactivada; actívala y rellena el ID</p></figcaption></figure>

La congelación automática y los avisos de Telegram son dos interruptores independientes: puedes solo avisar, solo congelar o ambas cosas. Deja la página abierta. La imagen es un formato antiguo, solo para ver la estructura.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Aviso de congelación en Telegram"><figcaption><p>Formato de aviso (no es el resultado de esta operación)</p></figcaption></figure>

## Resultado y avisos

* Un ID incorrecto, no invitar a <mark style="color:purple;">@OfflineTxBot</mark> o no activar «Notificación de Telegram» impide recibir mensajes.
* En esta página la notificación está desactivada por defecto (al contrario que en seguimiento de ventas): actívala antes de pegar el ID.
* Mantén la página abierta durante la congelación automática o se puede interrumpir.
* No publiques IDs personales ni de grupo en sitios públicos.

## Preguntas frecuentes

### P: ¿Por qué no llegan los avisos?

**R:** Comprueba en orden: que invitaste a <mark style="color:purple;">@OfflineTxBot</mark>; que abriste «Ajustes avanzados», activaste «Notificación de Telegram» y pusiste el ID correcto; que el monitoreo está iniciado y la página sigue abierta.

### P: ¿Se puede solo avisar sin congelar?

**R:** Sí. Son dos interruptores independientes: solo avisar, solo congelar o ambos.

### P: ¿Dónde se rellena el ID?

**R:** En la página de [Congelación automática en Solana](solana-auto-freeze-tutorial.md), en «Ajustes avanzados», con «Notificación de Telegram» e «ID del grupo».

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
