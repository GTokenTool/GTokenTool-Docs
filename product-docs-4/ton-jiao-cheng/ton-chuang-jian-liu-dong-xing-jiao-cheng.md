---
description: Crea un pool de liquidez en STON.fi para un token de TON y fija el precio inicial.
---

# Crear liquidez en TON

La herramienta de creación de liquidez sirve para crear un par en STON.fi entre TON y un Jetton: eliges el token, indicas las cantidades de ambos lados; la proporción del primer depósito fija el precio inicial, y al confirmar y firmar en el monedero se crea el pool y recibes LP. Sirve para abrir el mercado justo después de emitir el token.

La comisión de plataforma es de **2 TON por operación de monedero**, más el gas de la cadena; admite conectar el monedero o importar la clave privada o la frase semilla para firmar en local.

## Antes de empezar

1. Monedero Tonkeeper ([tutorial de Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)) o la clave privada/frase semilla que vayas a importar.
2. TON y el Jetton suficiente en el monedero; prepara ambos lados según el precio de apertura previsto.
3. El contrato principal del Jetton objetivo.
4. Comisión de plataforma de 2 TON por operación de monedero, más gas; con varios monederos se cobra por monedero.

## Pasos

### 1. Abre la página de creación de liquidez

Abre [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create).

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="Crear liquidez"><figcaption><p>Página de creación de liquidez</p></figcaption></figure>

### 2. Prepara el monedero

* **Monedero conectado**: se usa el de arriba a la derecha, sin pegar claves;
* **Clave privada/frase semilla**: se importa en la zona del monedero y solo se usa para firmar en local, sin subirse.

Tras importar, la página muestra la dirección y el saldo de TON.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="Preparar el monedero"><figcaption><p>Conecta el monedero o importa clave/frase semilla abajo</p></figcaption></figure>

### 3. Elige el DEX

En «DEX» confirma **STON.fi**. Ahora solo se admite STON.fi; los demás DEX están en integración.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="Elegir DEX"><figcaption><p>Recuadro: elige STON.fi</p></figcaption></figure>

### 4. Configura Token A y Token B

* **Token A**: por defecto el TON nativo; indica cuánto TON entra en el pool;
* **Token B**: busca o pega el contrato principal del Jetton e indica cuántos tokens entran en el pool;
* La página calcula el **precio inicial estimado** y los **LP estimados** según las dos cantidades.

La proporción del primer depósito es el precio inicial del pool. Por ejemplo, 100 TON y 10.000 tokens dan un precio inicial de 1 TON = 100 tokens.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Token A/B"><figcaption><p>Recuadro: elige Token B y rellena ambas cantidades</p></figcaption></figure>

### 5. Revisa slippage y comisiones

* **Slippage (%)**: 1 % por defecto; los LP estimados se reducen en esa proporción como mínimo garantizado;
* **Comisión**: 2 TON por operación de monedero, más gas;
* Confirma que tienes TON y Jetton suficiente.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="Slippage y comisiones"><figcaption><p>Recuadro: slippage; debajo, la comisión</p></figcaption></figure>

### 6. Crea la liquidez

Pulsa «Crear liquidez» y confirma en el monedero. Cuando la transacción se confirme, el pool aparece en STON.fi y los LP entran en tu monedero.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="Botón de creación"><figcaption><p>Recuadro: «Crear liquidez»; se activa al conectar y rellenar</p></figcaption></figure>

## Resultado y avisos

* Si tras confirmar el monedero la página muestra los datos del pool y los LP, la creación ha ido bien; puedes comprobarlo en STON.fi o en el explorador de TON.
* El precio inicial lo fija la proporción del primer depósito; después se puede cambiar añadiendo/retirando liquidez y operando, pero no directamente.
* Comisión de 2 TON por operación de monedero más gas; con varios monederos, se cobra por monedero.
* Antes de crear, confirma el contrato y las cantidades; los activos del pool quedan bloqueados por participación y para salir hay que retirar liquidez.

## Preguntas frecuentes

### P: ¿Cómo se fija el precio inicial?

**R:** Lo fija la proporción del primer depósito. Con 100 TON y 10.000 tokens, el precio inicial es 1 TON = 100 tokens.

### P: ¿Cuánto cuesta crear el pool?

**R:** 2 TON de comisión por operación de monedero, más gas; manda la confirmación del monedero.

### P: ¿En qué se diferencia de crear el pool directamente en STON.fi?

**R:** Aquí eliges token, cantidades, precio inicial y LP en una sola página, y puedes importar monederos en lote; la plataforma cobra 2 TON por operación. Hacerlo en STON.fi no cobra esa comisión, pero tiene más pasos.

### P: ¿Se puede cambiar el precio inicial después?

**R:** No directamente. El precio depende de la proporción actual de activos del pool; solo cambia añadiendo/retirando liquidez y operando.

### P: ¿Admite otros DEX?

**R:** Ahora solo STON.fi; los demás están en integración.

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
