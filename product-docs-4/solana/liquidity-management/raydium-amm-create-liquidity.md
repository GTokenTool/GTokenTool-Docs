---
description: "En la página única de creación, elige Raydium AMM V4: crea el mercado OpenBook e inyecta liquidez automáticamente; 0,08 SOL por pool."
---

# Raydium AMM: crear liquidez

La herramienta de **creación de pools** de GTokenTool reúne varios DEX en una página: conectas el monedero, eliges el tipo de pool **AMM V4**, indicas el par y las cantidades (o el precio) y firmas. La entrada actual es [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); este artículo solo cubre **AMM V4**.

La comisión es de **0,08 SOL por pool** (una vez al crear). Aparte, la cadena cobra la comisión del DEX y el alquiler de cuentas: en Mainnet suele reservarse un total de unos **0,80 SOL** (incluido el mercado automático); en la red de prueba, con la comisión de Raydium más alta, puede rondar **1,65 SOL**. Raydium **AMM V4** es el pool estándar (en la documentación también AMM V2/V4/estándar).

## Videotutorial

{% embed url="https://youtu.be/N6rQNz1uoxw" %}

{% embed url="https://youtu.be/pGsl0PbSzCY" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), conectado a **Solana Mainnet**.
2. Reserva **0,08 SOL por pool** de comisión, el coste de creación en cadena y algo de red.
3. El **token objetivo** (SPL fungible o Token-2022; NFT no) y saldo de la moneda de cotización.
4. En AMM V4, además de la liquidez de cotización, reserva unos **0,65 SOL** (alquiler de OpenBook/pool, comisión y gas); en Mainnet suele ser un total de unos **0,80 SOL** más lo inyectado, según la página.
5. Conexión estable (VPN si hace falta).

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Confirma el idioma y **Solana Mainnet** y pulsa «Connect» con el monedero que tiene el token.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-amm-v4.png" alt="AMM V4"><figcaption><p>Crear pool · Raydium AMM V4 (0,08 SOL por pool)</p></figcaption></figure>

### 2. Elige «AMM V4»

Arriba selecciona **AMM V4**. Cada opción corresponde a un DEX y contrato distintos; las posiciones no son intercambiables.

AMM V4 **crea el mercado de OpenBook automáticamente** al hacer el pool; no hay que crear ni indicar el Market ID.

### 3. Elige el par y rellena los parámetros

* **Cantidad del token base**: el token objetivo, sin superar el saldo.
* **Cantidad de la moneda de cotización**: SOL/USDC, sin superar el saldo.
* **Precio inicial**: se estima con la proporción de ambos lados; revísalo antes de firmar.

### 4. Revisa el coste, crea y firma

La línea de coste muestra la comisión (**0,08 SOL por pool**). Revisa el precio inicial y las cantidades, pulsa crear/confirmar y firma.

{% hint style="warning" %}
Al crear, el pool ya es operable. La primera vez usa solo fondos que puedas perder. Si un Token-2022 tiene extensiones no admitidas, la página lo bloquea antes de firmar.
{% endhint %}

### 5. Guarda la información del pool

Guarda la **dirección del pool** y la firma, y confirma que el monedero recibió LP o el NFT de posición antes de añadir liquidez, bloquear o quemar.

## Resultado y avisos

* Comisión **0,08 SOL por pool** más creación en cadena y red.
* Crear no es bloquear: después puedes [retirar liquidez](remove-liquidity.md); para demostrar que «no se retira», usa [quemar liquidez](burn-liquidity.md) o [crear un bloqueo](../lock/create-lock.md).
* Una posición creada en la plataforma A no aparece en la entrada B.

## Preguntas frecuentes

### P: ¿Cuánto cuesta crear el pool?

**R:** 0,08 SOL de comisión, más la creación/alquiler del DEX y la red; consulta «Antes de empezar» y la página.

### P: ¿Admite Token-2022?

**R:** Admite SPL fungible y Token-2022, pero cada plataforma solo acepta extensiones incluidas en su lista; las no admitidas se rechazan antes de crear. Un NFT (decimales 0, suministro 1) no puede crear pool.

### P: ¿Hay que crear antes el Market ID de OpenBook?

**R:** Con **AMM V4** lo crea el proceso automáticamente; no hay que rellenarlo. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca no usan OpenBook.

### P: ¿El pool bloquea los tokens para siempre?

**R:** No. Recibes LP o NFT de posición y puedes retirar; solo quemar el LP o usar un bloqueo limita la retirada.

### P: ¿Raydium AMM admite Token-2022?

**R:** El AMM V4 tradicional está pensado para SPL estándar; para Token-2022, mejor **CPMM** u otro pool compatible.

### P: ¿Y si la liquidez inicial es muy baja?

**R:** Raydium puede rechazarla (por ejemplo, error 0x39); sube ambos lados, sobre todo la cotización.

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
