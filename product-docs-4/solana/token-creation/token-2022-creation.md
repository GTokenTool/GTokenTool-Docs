---
description: "Crea un Token-2022 con comisión de transferencia sin código; define tasa, tope y monedero de retirada."
---

# Token-2022 con comisión en Solana

Token-2022 es la nueva generación de estándar de tokens de Solana. A diferencia de un SPL normal, permite fijar una «comisión de transferencia» a nivel de contrato: cada transferencia descuenta automáticamente una parte según la tasa que fijes, y luego el monedero de retirada la extrae para dividendos, recompras o marketing. GTokenTool convierte esta configuración en un formulario, sin código.

Si solo necesitas un token normal sin comisión, consulta [Crear un token en Solana](token-creation.md); para retirar las comisiones, [Retirar tasas de un Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).

## Videotutorial

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. La comisión de plataforma es de 0,05 SOL. Con el alquiler de cuentas y la red, el monedero necesita algo más, quizá unos 0,07 SOL; manda la página antes de enviar.
4. Un software de VPN/acelerador para tener buena conexión.

## Pasos

### 1. Conecta Phantom

Abre la página: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Pulsa «Conectar monedero», confirma y elige el nodo **Main**. La imagen usa la red de prueba; para crear de verdad, elige Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-picker.png" alt=""><figcaption><p>Elegir el monedero y conectar a Main</p></figcaption></figure>

### 2. Elige el modo y rellena datos y comisiones

En «Modo de token» elige «Token con comisión» y rellena los datos:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-details.png" alt=""><figcaption><p>Rellena los datos del token</p></figcaption></figure>

**Nombre**: el del token (por ejemplo GTOKENTOOL); máximo 32 caracteres.

**Símbolo**: el identificador (por ejemplo GTOKEN); máximo 10 caracteres.

**Decimales**: por defecto 9; definen el límite del suministro total.

**Suministro total**: con 9 decimales no puede pasar de 10.000 millones, con 8 de 100.000 millones, y así sucesivamente.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Referencia de parámetros</p></figcaption></figure>

**Descripción (opcional)**.

**Logo**: máximo 2 MB.

Después rellena las comisiones:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-rate.png" alt=""><figcaption><p>Tasa de transferencia</p></figcaption></figure>

**Tasa de transferencia**: porcentaje de comisión por operación o transferencia.

**Comisión máxima**: tope por transferencia u operación; si se deja vacío, el suministro.

**Dirección de propiedad**: controla todos los permisos; por defecto el monedero conectado.

**Monedero de retirada**: puede extraer las comisiones generadas; por defecto el monedero conectado.

### 3. Añade contacto (opcional)

Si quieres mostrar redes, activa «`Añadir contacto`» y rellena lo necesario.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Añadir contacto</p></figcaption></figure>

**Web**, **Telegram**, **Twitter (X)** y **Discord**.

### 4. Opciones avanzadas (opcional)

{% hint style="warning" %}
Si no entiendes estas funciones, no las rellenes ni las cambies; deja los valores por defecto.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltokb-fee-advanced.png" alt=""><figcaption><p>Opciones avanzadas</p></figcaption></figure>

**Delegación de permisos**: delega los permisos a otra dirección, que podrá quemar o transferir cualquier cantidad de tokens.

**Tipo de interés % (0,00 - 100)**: fija un interés al token, imitando bonos u otros activos del mundo real; quien lo tenga gana intereses durante la tenencia. Hay que configurar antes la tasa de transferencia.

**No transferible (token soulbound)**: desactivado por defecto. Si se activa, el token no se puede transferir a otras direcciones; se usa en logros y similares.

### 5. Contrato vanity y permisos (opcional)

**Contrato vanity**: genera una dirección personalizada y úsala al crear.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Generar contrato vanity</p></figcaption></figure>

**Permisos**: decide si renuncias a:

* **Actualización**: no se podrán cambiar los metadatos (nombre, símbolo, logo, etc.).
* **Congelación**: no se podrán congelar tokens de los tenedores.
* **Acuñación**: no se podrán crear más tokens; el suministro queda fijo y suele dar confianza.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Permisos</p></figcaption></figure>

### 6. Pulsa «Confirmar» y crea

Revisa todo y pulsa «`Confirmar`»; confirma en el monedero y paga.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Confirmar en el monedero</p></figcaption></figure>

### 7. Consulta el token

Si sale bien, la página muestra la dirección del token y el hash; cópialos.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Dirección y hash</p></figcaption></figure>

También puedes buscarla en [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Datos en el explorador</p></figcaption></figure>

## Resultado y avisos

* Si la página da la dirección y el token aparece en Solscan, la creación ha terminado.
* Las comisiones generadas no llegan solas: las extrae el monedero de retirada; consulta [Retirar tasas de un Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).
* Renunciar a actualización, congelación y acuñación no se puede deshacer; piénsalo antes.
* Si tienes dudas, entra en el Telegram oficial: [https://t.me/gtokentool](https://t.me/gtokentool)

## Preguntas frecuentes

### P: ¿Hay que abrir el contrato en Solana?

**R:** No. Los tokens son cuentas creadas por el contrato oficial ya publicado; todos los SPL usan el mismo.

### P: ¿Por qué el monedero muestra un token desconocido o sin logo?

**R:** Phantom tarda a veces en actualizar; busca la dirección en el explorador de Solana.

### P: ¿Subir el logo cuesta algo?

**R:** No. Se usa IPFS y es gratis.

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
