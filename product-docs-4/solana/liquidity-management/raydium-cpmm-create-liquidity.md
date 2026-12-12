---
description: "En la página única de creación, elige Raydium CPMM: sin OpenBook y compatible con Token-2022; 0,08 SOL por pool."
---

# Raydium CPMM: crear liquidez

La herramienta de **creación de pools** reúne varios DEX en una página: conectas el monedero, eliges **CPMM**, indicas el par y las cantidades (o el precio) y firmas. La entrada actual es [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); este artículo solo cubre **CPMM**.

## Videotutorial

{% embed url="https://youtu.be/LuwCsEjAEJg" %}

La comisión es de **0,08 SOL por pool** (una vez). Aparte, la cadena cobra la creación y el alquiler: unos **0,26–0,28 SOL** de coste en cadena (más red), según la página. Raydium **CPMM** es el pool estándar de producto constante; la página indica que Raydium cobra unos **0,2 SOL** por crear un CPMM nuevo (incluye cuentas y gas; manda la página).

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), en **Solana Mainnet**.
2. Reserva **0,08 SOL** de comisión, el coste en cadena y algo de red.
3. El **token objetivo** (SPL fungible o Token-2022; NFT no) y saldo de cotización.
4. Además de los 0,08 SOL, el CPMM cuesta unos **0,26–0,28 SOL** en cadena (la página también menciona unos 0,2 SOL oficiales); reserva según lo que muestre antes de enviar.
5. Conexión estable (VPN si hace falta).

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Confirma el idioma y **Solana Mainnet** y pulsa «Connect».

<figure><img src="../../.gitbook/assets/en-solliq-createpool-cpmm.png" alt="CPMM"><figcaption><p>Crear pool · Raydium CPMM (0,08 SOL por pool)</p></figcaption></figure>

### 2. Elige «CPMM»

Arriba selecciona **CPMM**. Cada opción corresponde a un DEX y contrato distintos; las posiciones no son intercambiables.

CPMM **no necesita** Market ID de OpenBook, suele costar menos que la ruta antigua con mercado manual y encaja mejor con Token-2022.

### 3. Elige el par y rellena los parámetros

* **Cantidad del token base**.
* **Cantidad de la cotización** (SOL, etc.).
* **Precio inicial**: se estima con la proporción.

### 4. Revisa el coste, crea y firma

La línea de coste muestra **0,08 SOL por pool**. Revisa el precio y las cantidades, pulsa crear/confirmar y firma.

{% hint style="warning" %}
Al crear, el pool ya es operable. La primera vez usa solo fondos que puedas perder. Las extensiones de Token-2022 no admitidas se bloquean antes de firmar.
{% endhint %}

### 5. Guarda la información del pool

Guarda la **dirección** y la firma, y confirma que recibiste LP o el NFT de posición antes de añadir, bloquear o quemar.

## Resultado y avisos

* Comisión **0,08 SOL por pool** más creación en cadena y red.
* Crear no es bloquear: después puedes [retirar liquidez](remove-liquidity.md); para que «no se retire», usa [quemar](burn-liquidity.md) o [crear un bloqueo](../lock/create-lock.md).
* Una posición creada en A no aparece en B.

## Preguntas frecuentes

### P: ¿Cuánto cuesta crear el pool?

**R:** 0,08 SOL de comisión, más el coste y alquiler del DEX y la red; consulta «Antes de empezar» y la página.

### P: ¿Admite Token-2022?

**R:** Sí, SPL fungible y Token-2022, solo con las extensiones incluidas en la lista de la plataforma; las demás se rechazan. Un NFT no puede crear pool.

### P: ¿Hace falta OpenBook?

**R:** Con **AMM V4** se crea automáticamente; CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca no usan OpenBook.

### P: ¿El pool bloquea los tokens?

**R:** No; recibes LP o posición y puedes retirar. Solo quemar o bloquear limita la retirada.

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

