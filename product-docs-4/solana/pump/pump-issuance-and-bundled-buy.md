---
description: "Crea un token en Pump.fun y mete la primera compra del monedero creador y las compras de los importados en el mismo Jito Bundle."
---

# Crear un token en PUMP y comprar en bundle

Al abrir «Apertura y compra en Pump» puedes rellenar los datos y subir el logo y, en el mismo Jito Bundle que crea el token de pump.fun, hacer la primera compra del monedero creador y (opcional) las compras de varios monederos importados. El paquete es atómico: todo sale o todo falla. Sin conectar, el botón inferior es **Connect**; al conectar aparecen «Crear ahora» y los niveles de propina.

## Videotutorial

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)). Confirma **Solana Mainnet** arriba.
2. SOL suficiente en el monedero creador para: primera compra («cantidad a comprar»), comisión de plataforma, propina de Jito (se ajusta al conectar), red y el opcional «generar contrato antes» (0,08 SOL).
3. Nombre, símbolo, descripción y logo (se recomienda 256×256; png / jpg / jpeg / gif).
4. Si activas «importar monederos para comprar primero», prepara esos monederos y sus importes; no pegues claves en chats ni documentos.
5. **Comisiones (manda la página actual)**: la zona de emisión indica **0,02 SOL por dirección**, pagadas por el monedero creador. La guía de la misma página añade VIP 0,001; con «apertura y migración con compra», 0,1 SOL fijo. La guía dice Pump hasta 16 direcciones importadas y LetsBonk 12, mientras el formulario dice «máximo 12 direcciones»; si no coinciden, manda lo que veas al operar.

## Pasos

### 1. Abre la página

Abre [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

El título es «Apertura y compra en Pump». Pulsa **Connect** arriba a la derecha y confirma **Solana Mainnet**. El selector de idioma muestra «chino».

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Página sin conectar"><figcaption><p>Sin conectar se ven datos, icono, opciones, parámetros de otros monederos, contrato y zona de emisión; el botón es Connect</p></figcaption></figure>

### 2. Rellena los datos y elige la moneda de recaudación

En «Datos del token»:

* **Nombre completo**
* **Símbolo**
* **Cantidad a comprar (SOL)**: la primera compra del monedero creador en la operación de apertura. La página indica que en pump todos los tokens entran en liquidez y puedes comprar primero una parte; asegúrate de tener saldo.
* **Descripción**
* **Moneda de recaudación**: SOL o USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Datos"><figcaption><p>Nombre, símbolo, cantidad y moneda SOL o USDC</p></figcaption></figure>

### 3. Sube el logo

Arrastra o pulsa para subir el logo en «Icono del token». Se recomienda 256×256; admite png, jpg, jpeg y gif. Si no sube, cambia de red.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Logo"><figcaption><p>Arrastra o pulsa; se recomienda 256×256</p></figcaption></figure>

### 4. Activa las opciones si hace falta

En «Opciones» (todas cerradas por defecto):

* **Añadir contacto (opcional)**
* **Modo caos**
* **Recompensas para tenedores**
* **Apertura y migración con compra**

La primera vez conviene dejar las tres últimas cerradas y entender comisiones y requisitos. Al abrir «Añadir contacto» puedes rellenar web, Telegram, Twitter, etc.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="Opciones"><figcaption><p>Opciones: contacto, caos, recompensas y migración con compra</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="Contacto"><figcaption><p>Al abrir contacto puedes rellenar web, Telegram y Twitter (opcional)</p></figcaption></figure>

### 5. (Opcional) Importa monederos para comprar primero

En «Parámetros de compra de otros monederos» activa «Importar monederos para comprar primero» y añade monederos con sus importes. La comisión la paga el monedero creador.

{% hint style="warning" %}
La clave privada solo se usa para firmar en el navegador. No la envíes a nadie ni la expongas en capturas o chats. En cada monedero importado, no uses todo el saldo: reserva la red.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="Importar"><figcaption><p>Zona cerrada; ábrela si lo necesitas y sigue la página</p></figcaption></figure>

### 6. Revisa comisiones y el contrato, y crea

En «Contrato del token» puedes elegir «Generar contrato antes (0,08 SOL)». La zona de emisión indica: máximo 12 direcciones, todas las comisiones las paga el monedero creador, 0,02 SOL por dirección.

Sin conectar, el botón es **Connect**. Al conectar, elige el nivel de propina según «Cómo hacerlo» (ejemplos: 0,0001 / 0,0003 / 0,0008 o personalizado), revisa todo y pulsa «Crear ahora»; confirma en el monedero. La ventana de resultado muestra el contrato.

La guía y el formulario pueden no coincidir en el máximo de direcciones; manda el texto de la página antes de enviar.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="Comisiones"><figcaption><p>Zona de emisión y guía de compra en bundle de la misma página</p></figcaption></figure>

## Resultado y avisos

* Creación y compras se envían como un Jito Bundle: todo o nada. Según la guía, si no entra en la cadena no se cobran creación, compras, comisión ni propina.
* Guarda el contrato del resultado; puedes comprobarlo en Solscan o Pump.fun.
* Los metadatos fijos o renunciados son difíciles de cambiar después; revísalos antes.
* «Modo caos», «Recompensas para tenedores» y «Apertura y migración con compra» cambian comisiones y requisitos; lee la página antes de activarlos.

## Preguntas frecuentes

### P: ¿Los otros monederos compran a la vez?

**R:** Sí. Creación, primera compra, comisión y propina van en el mismo bundle; las compras de los importados van justo después. La página indica que el bundle se envía a varios motores de Jito.

### P: ¿Cuántas direcciones caben en una apertura?

**R:** El formulario dice «máximo 12 direcciones». La guía dice Pump hasta 16 importadas y LetsBonk 12. Manda la página al operar y no superes el límite que veas.

### P: ¿Cómo y quién paga la comisión?

**R:** La zona indica 0,02 SOL por dirección, pagadas por el monedero creador. La FAQ añade VIP 0,001; con «apertura y migración con compra», 0,1 SOL fijo; generar el contrato antes cuesta 0,08 SOL.

### P: ¿Qué es la «cantidad a comprar»?

**R:** La primera compra del monedero creador. Su saldo debe cubrir la compra, la comisión, la propina de Jito y la red.

### P: ¿Se cobra si falla el paquete?

**R:** Según la guía, el bundle es atómico: si no entra en la cadena, no se cobran creación, compras, comisión ni propina.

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
