---
description: "Crea un token SPL en Solana con un clic, sin código, con opción de dirección vanity."
---

# Crear un token en Solana (con dirección vanity)

La herramienta de emisión en un clic de GTokenTool convierte la creación de un token SPL en un formulario visual: nombre, símbolo, decimales, suministro y logo; al confirmar, el token se emite en Solana sin escribir código. También permite generar una dirección de contrato «vanity» y elegir al crear si se renuncian a los permisos de actualización, congelación y acuñación.

Este artículo cubre el token SPL estándar. Para un token con comisión de transferencia, consulta [Token-2022 con comisión](token-2022-creation.md).

## Videotutorial

{% embed url="https://youtu.be/lWb8YsgsTTA?si=t8B6hd5b8YZ32Qix" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. La comisión de plataforma es de 0,05 SOL. Con el alquiler de cuentas, la red y otros gastos, el monedero necesita algo más de 0,05 SOL, quizá unos 0,07 SOL o más; manda lo que muestre la página antes de enviar.
3. Un software de VPN/acelerador para tener buena conexión.
4. Logo y datos del token (nombre, símbolo, suministro, descripción, redes sociales, etc.).
5. En el móvil usa Phantom o el monedero Web3 de OKX, no TP: TP no permite subir logo.

## Pasos

### 1. Conecta Phantom

Abre la página: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Pulsa «Conectar monedero», confirma en el monedero y elige el nodo **Main** (red principal). Al conectar, arriba a la derecha aparece tu dirección. La imagen usa la red de prueba; para emitir de verdad, elige Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Conectar el monedero</p></figcaption></figure>

### 2. Elige el modo, rellena los datos y sube el logo

En «Modo de token» elige «Token estándar» y rellena:

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Rellena los datos del token</p></figcaption></figure>

**Nombre completo**: el nombre (por ejemplo GTokenTool); admite inglés, chino o mixto, máximo 32 caracteres.

**Símbolo**: el identificador corto (por ejemplo GTT); admite inglés, chino o mixto, máximo 10 caracteres.

**Decimales**: cuánto se puede dividir la unidad mínima. El máximo de SPL es 9; lo habitual es 6 (tokens de utilidad) y 9 (aplicaciones de alta precisión); 0 se usa en NFT.

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4%26quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Referencia de decimales</p></figcaption></figure>

**Suministro total**: el máximo depende de los decimales: con 9 no puede pasar de 10.000 millones, con 8 de 100.000 millones, y así sucesivamente.

**Descripción (opcional)**: una presentación del token.

**Logo**: la imagen que se muestra en monederos, máximo 2 MB.

### 3. Añade contacto (opcional)

Si quieres mostrar redes sociales, activa «`Añadir contacto`» y rellena lo que necesites; el resto puede quedar vacío.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Añadir contacto</p></figcaption></figure>

**Web**: enlace del proyecto.

**Telegram**: enlace de Telegram.

**Twitter**: enlace de Twitter (X).

**Discord**: enlace de Discord.

### 4. Opciones avanzadas (opcional)

**Contrato vanity**: si quieres personalizar la dirección del contrato, genera una dirección con la función vanity y úsala al crear.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Generar contrato vanity</p></figcaption></figure>

**Permisos**: decide si renuncias a los permisos de actualización, congelación y acuñación, y si acuñas en otra dirección.

* **Renunciar a actualización**: después no se pueden cambiar los metadatos (nombre, símbolo, logo, etc.).
* **Renunciar a congelación**: después no se pueden congelar tokens de los tenedores.
* **Renunciar a acuñación**: después no se pueden crear tokens nuevos; el suministro queda fijo. Suele dar confianza a los inversores.
* **Acuñar en una dirección**: los tokens van a la dirección indicada, no al monedero emisor.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Opciones avanzadas</p></figcaption></figure>

{% hint style="warning" %}
Renunciar a los permisos es irreversible. Si luego vas a añadir liquidez en Raydium, hay que renunciar a la congelación y a la acuñación; el permiso de actualización es opcional, pero al renunciar ya no podrás cambiar los metadatos.
{% endhint %}

### 5. Pulsa «Confirm» y crea

Revisa todo y pulsa «`Confirm`»; el monedero pide confirmar la transacción y, al pagar, la creación termina.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Confirmar en el monedero</p></figcaption></figure>

### 6. Consulta el token

Si sale bien, la página muestra una ventana con la dirección del token; cópiala y guárdala. También puedes buscarla en el explorador de Solana [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Datos del token en el explorador</p></figcaption></figure>

## Resultado y avisos

* Si la página da la dirección y el token aparece en Solscan, la creación ha terminado. Después puedes crear un pool de liquidez para que cotice.
* Es normal que el monedero muestre «token desconocido» o no muestre logo al principio; suele ser un retraso de la información, ver abajo.
* Renunciar a actualización, congelación y acuñación no se puede deshacer. Si vas a necesitar acuñar, conserva el permiso al crear.

## Preguntas frecuentes

### P: ¿Hay que abrir el contrato en Solana?

**R:** No. Los tokens de Solana son cuentas creadas por el contrato oficial ya publicado; todos los SPL usan el mismo contrato.

### P: ¿Por qué el monedero muestra un token desconocido o sin logo?

**R:** Phantom a veces tarda en actualizar el logo y el nombre; mientras tanto, busca la dirección en el explorador de Solana.

### P: ¿Cuándo hay que renunciar a los permisos?

**R:** Los tokens que van a añadir liquidez en Raydium deben renunciar a congelación y acuñación. El permiso de actualización es opcional, pero al renunciar ya no se pueden cambiar los metadatos.

### P: ¿Subir el logo cuesta algo?

**R:** No. La plataforma usa IPFS y la subida es gratuita.

### P: Ha desaparecido el logo del token.

**R:** Puede que el token no cumpla los requisitos del monedero. Para que los usuarios vean el logo, el token debe estar listado en CoinGecko o Birdeye.so. Phantom, por eficiencia, no muestra logo en todos los tokens, sobre todo en nuevos, con poco TVL o poca capitalización.

### P: ¿Qué es el símbolo del token?

**R:** El identificador corto, normalmente unas mayúsculas, como SOL o USDC; corresponde al «símbolo» del formulario.

### P: ¿Qué son los decimales y cómo se eligen?

**R:** Definen cuánto se puede dividir el token. El máximo de SPL es 9; lo habitual es 6 (utilidad) y 9 (alta precisión); 0 se usa en NFT.

### P: ¿Para qué renunciar a la actualización de metadatos?

**R:** Para que las propiedades básicas (nombre, símbolo, imagen) no se puedan cambiar; se usa para dar transparencia y mostrar que el proyecto no cambiará los datos.

### P: ¿Qué es renunciar a la congelación?

**R:** Tras renunciar, el creador no puede congelar ni descongelar los tokens de ningún tenedor; da más confianza a los usuarios.

### P: ¿Qué es renunciar a la acuñación?

**R:** Tras renunciar, no se pueden emitir más tokens; el suministro queda fijo y se evita la inflación.

### P: ¿Cómo garantizo la seguridad del token?

**R:** La herramienta sigue las prácticas estándar de Solana. La clave está en proteger tu clave privada y no compartirla con terceros no confiables.

### P: ¿Cuánto tarda crear el token?

**R:** Normalmente unos minutos. Al enviar los datos y pagar, el token está prácticamente al momento en la red de Solana.

### P: ¿Se pueden acuñar más tokens SPL?

**R:** Sí, si se conservó el permiso de acuñación al crear. Si se renunció, ya no se puede.

### P: ¿Y si no tengo suficiente gas?

**R:** La comisión es de 0,05 SOL; con el alquiler de cuentas y la red, el total puede rondar 0,13 SOL. Asegúrate de tener saldo; no es un precio fijo, manda la página antes de enviar.

### P: El token no se puede transferir.

**R:** El destinatario debe crear antes su Token Account asociada (con `spl-token create-account`).

### P: He renunciado a un permiso por error.

**R:** No se puede recuperar. Por ejemplo, si se destruye el mint authority, ya no se puede acuñar; planifícalo antes.

### P: Quiero mostrar icono y datos en CoinMarketCap y similares.

**R:** Hay que subir los metadatos del token mediante Metaplex.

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
