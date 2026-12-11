---
description: "Genera en local direcciones vanity de Solana con prefijo o sufijo, sin comisión."
---

# Generar monederos vanity de Solana

La herramienta de **direcciones vanity** de GTokenTool genera en local direcciones de Solana con un prefijo y/o sufijo concretos mediante colisiones. Puedes elegir si distingue mayúsculas y el número de hilos; sirve para direcciones de cobro de marca o muy reconocibles.

La comisión es **ninguna**. El alfabeto es Base58 (58 caracteres) y **no** incluye `0`, `O`, `I` ni `l`.

## Videotutorial

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Antes de empezar

1. Un ordenador (mejor con navegador de escritorio; más hilos, más CPU).
2. Opcional: un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) para importar después la clave.
3. La herramienta **no requiere conectar monedero**; elige **Solana Mainnet**.
4. Prefijo/sufijo cortos; cada carácter extra multiplica el tiempo.

## Pasos

### 1. Abre la página

Abre [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

Confirma el idioma y **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Vanity"><figcaption><p>Generación de direcciones vanity (Base58, 58 caracteres)</p></figcaption></figure>

### 2. Rellena prefijo, sufijo y opciones

* **Prefijo** / **sufijo**: uno o ambos; si pones ambos, deben coincidir los dos.
* **Distinguir mayúsculas**: por defecto «No»; cambia a «Sí» si necesitas exactitud.
* **Hilos**: 1 / 4 / 8 / 16, por defecto 1. Súbelo si el equipo aguanta.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Patrón"><figcaption><p>Rellena prefijo y sufijo</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Mayúsculas"><figcaption><p>Activa «distinguir mayúsculas»</p></figcaption></figure>

{% hint style="warning" %}
No uses caracteres prohibidos en Base58: `0`, `O`, `I`, `l`. Un patrón largo puede tardar muchísimo.
{% endhint %}

### 3. Genera y guarda la clave

Pulsa «Generar»; la página muestra cantidad, velocidad, dificultad y tiempo estimado. Al encontrar, **guarda la clave al momento** e impórtala en Phantom. «Detener» para parar.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Generar"><figcaption><p>Hilos y «Generar / Detener»</p></figcaption></figure>

{% hint style="danger" %}
La clave equivale al control de los activos. Haz copia offline, no la envíes por mensajería y no la pierdas. Una dirección vanity es más visible y exige más cuidado.
{% endhint %}

## Resultado y avisos

* Si aparece la dirección objetivo y su clave, ha ido bien.
* Sin comisión; las operaciones en cadena tras importar necesitan SOL.
* La seguridad de base es la misma que un monedero normal, pero un vanity es más atractivo para phishing e ingeniería social.

## Preguntas frecuentes

### P: ¿Es igual de seguro que uno normal?

**R:** El algoritmo es el mismo. Al ser más visible, cuida más la clave.

### P: ¿Cuesta algo?

**R:** La generación local en GTokenTool no cobra. Desconfía de servicios que prometen vanity «al instante».

### P: ¿Puedo usar cualquier carácter?

**R:** No; debe ser Base58 y no puede incluir `0`, `O`, `I` ni `l`.

### P: ¿Se puede recuperar la clave?

**R:** No; ningún servicio la guarda; si se pierde, se pierde.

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
