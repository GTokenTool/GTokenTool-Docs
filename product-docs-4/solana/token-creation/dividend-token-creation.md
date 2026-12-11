---
description: "Crea un token con dividendos en Solana: cobra comisión por transferencia y repártela entre los tenedores."
hidden: true
---

# Crear un token con dividendos en Solana

El token con dividendos se basa en Token-2022: al crear se fija una tasa de comisión por transferencia y, en cada transferencia, el sistema reparte la comisión entre los tenedores en proporción, de modo que «operar genera dividendos». Todo se hace con un formulario, sin escribir contratos.

Si solo quieres cobrar la comisión y retirarla tú, consulta [Token-2022 con comisión](token-2022-creation.md).

## Videotutorial

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de Solana, como Phantom ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. La comisión de plataforma es de 0,05 SOL; con el resto de gastos, el monedero necesita algo más; manda la página antes de enviar.
4. Un software de VPN/acelerador para que la conexión a Main sea estable.

## Pasos

### 1. Conecta Phantom

Abre la página: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Pulsa «Conectar monedero», confirma y elige el nodo **Main**. La imagen usa la red de prueba; para crear de verdad, elige Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-20-20.png" alt=""><figcaption><p>Conectar el monedero y elegir la red</p></figcaption></figure>

### 2. Elige el modo y rellena datos y comisiones

En «Modo de token» elige «Dividendos» y rellena los datos:

{% hint style="warning" %}
Al elegir «Dividendos» la página avisa de que el token solo funciona en el DEX Raydium V3 y no es compatible con otras DApps; úsalo con cuidado.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-13-14.png" alt=""><figcaption><p>Datos básicos del token</p></figcaption></figure>

**Nombre**: máximo 32 caracteres.

**Símbolo**: máximo 10 caracteres.

**Decimales**: 9 por defecto; definen el límite del suministro.

**Suministro total**: con 9 decimales no puede pasar de 10.000 millones, con 8 de 100.000 millones, etc.

**Descripción (opcional)**.

**Logo**: máximo 2 MB.

Después rellena las comisiones:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-18-30.png" alt=""><figcaption><p>Tasa de transferencia</p></figcaption></figure>

**Tasa de transferencia**: porcentaje por operación o transferencia.

**Comisión máxima**: tope por operación.

**Monedero de permisos**: controla todos los permisos; por defecto el monedero conectado.

### 3. Añade contacto (opcional)

Activa «`Añadir contacto`» y rellena lo necesario.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-23-45.png" alt=""><figcaption><p>Añadir contacto</p></figcaption></figure>

**Web**, **Telegram**, **Twitter (X)** y **Discord**.

### 4. Opciones avanzadas (opcional)

{% hint style="warning" %}
Si no entiendes estas funciones, deja los valores por defecto.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-19-34.png" alt=""><figcaption><p>Opciones avanzadas</p></figcaption></figure>

**Delegación de permisos**: otra dirección podrá quemar o transferir cualquier cantidad.

**Tipo de interés % (0,00 - 100)**: interés tipo bono; requiere configurar antes la tasa.

**No transferible (soulbound)**: desactivado por defecto; si se activa, no se puede transferir.

### 5. Contrato vanity y permisos (opcional)

**Contrato vanity**: genera una dirección personalizada para el token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-24-43.png" alt=""><figcaption><p>Generar contrato vanity</p></figcaption></figure>

**Permisos**: decide si renuncias a actualización, congelación y acuñación (mismas consecuencias que en el token estándar).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_10-49-34.png" alt=""><figcaption><p>Permisos</p></figcaption></figure>

### 6. Pulsa «Confirm» y crea

Revisa y pulsa «`Confirm`»; confirma y paga en el monedero.

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>Confirmar en el monedero</p></figcaption></figure>

### 7. Consulta el token

Si sale bien, aparece primero la ventana del «monedero de retirada» y luego la dirección del token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>Clave privada del monedero de retirada</p></figcaption></figure>

{% hint style="danger" %}
La ventana del «monedero de retirada» muestra su clave privada y solo aparece una vez. Cópiala y guárdala bien, no la envíes a nadie, y luego pulsa «Aceptar».
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>Dirección del contrato</p></figcaption></figure>

Después entra en «`Gestionar tokens`», busca el token en la lista de dividendos o por la dirección en el buscador.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>Lista de tokens</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>Resultado de la búsqueda</p></figcaption></figure>

También puedes buscarlo en [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>Datos en el explorador</p></figcaption></figure>

## Resultado y avisos

* Si el aviso muestra la dirección y el token aparece en «Gestionar tokens» o en Solscan, la creación ha terminado.
* La clave privada del monedero de retirada solo aparece una vez; guárdala antes de cerrar.
* El token con dividendos solo funciona en Raydium V3, no en otras DApps.
* Renunciar a los permisos no se puede deshacer; piénsalo antes.
* Si tienes dudas, entra en el Telegram oficial: [https://t.me/gtokentool](https://t.me/gtokentool)

## Preguntas frecuentes

### P: ¿Hay que abrir el contrato en Solana?

**R:** No. Los tokens son cuentas creadas por el contrato oficial; todos los SPL usan el mismo.

### P: ¿Por qué el monedero muestra un token desconocido o sin logo?

**R:** Phantom tarda a veces; busca la dirección en el explorador.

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
