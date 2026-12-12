---
description: "En la página única de creación, elige Raydium CLMM de liquidez concentrada; 0,08 SOL por pool."
---

# Liquidez de stablecoin (CLMM) en Solana

La herramienta de **creación de pools** reúne varios DEX en una página: conectas el monedero, eliges **CLMM stable**, indicas el par y las cantidades (o el precio) y firmas. La entrada actual es [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); este artículo solo cubre **CLMM stable**.

## Videotutorial

{% embed url="https://youtu.be/cGobK9dgxZ4" %}

La comisión es de **0,08 SOL por pool** (una vez). Aparte, la cadena cobra la creación y el alquiler: oficialmente unos **0,15 SOL**; se recomienda reservar unos **0,25 SOL**. Raydium **CLMM** es liquidez concentrada; sirve para aportar alrededor de un rango de precio y admite pool de una sola moneda (solo el token objetivo).

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), en **Solana Mainnet**.
2. Reserva **0,08 SOL** de comisión, el coste en cadena y algo de red.
3. El **token objetivo** (SPL fungible o Token-2022; NFT no) y saldo de cotización.
4. Unos **0,15 SOL** de creación CLMM; se recomienda un total de unos **0,25 SOL** más 0,08 de plataforma, según la página.
5. Conexión estable (VPN si hace falta).

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Confirma el idioma y **Solana Mainnet** y pulsa «Connect».

<figure><img src="../../.gitbook/assets/en-solliq-createpool-clmm-stable.png" alt="CLMM"><figcaption><p>Crear pool · Raydium CLMM stable (0,08 SOL por pool)</p></figcaption></figure>

### 2. Elige «CLMM stable»

Arriba selecciona **CLMM stable**. Cada opción es un DEX y contrato distintos; las posiciones no se comparten.

CLMM pide **precio inicial** y cantidad, y hay que entender el rango: solo si el precio está dentro de tu rango sigues cobrando comisiones.

### 3. Elige el par y rellena los parámetros

* **Precio inicial**: cuánto vale 1 token objetivo en cotización.
* **Cantidad a depositar**: según la página; puedes usar pool de una sola moneda (solo el token).
* **Nivel de comisión**: elige entre los que ofrezca la página.

### 4. Revisa el coste, crea y firma

La línea muestra **0,08 SOL por pool**. Revisa precio y cantidades, pulsa crear/confirmar y firma.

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

**R:** 0,08 SOL de comisión, más la creación/alquiler del DEX y la red; consulta «Antes de empezar» y la página.

### P: ¿Admite Token-2022?

**R:** Sí, SPL fungible y Token-2022 con extensiones de la lista; las no admitidas se rechazan antes. Un NFT no puede crear pool.

### P: ¿Hace falta OpenBook?

**R:** Con **AMM V4** se crea automáticamente; CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca no lo usan.

### P: ¿El pool bloquea los tokens?

**R:** No; recibes LP o posición y puedes retirar. Solo quemar o bloquear limita la retirada.

### P: ¿Qué es un pool de una sola moneda?

**R:** Permite depositar solo el token objetivo dentro de un rango de precio y el otro lado se forma al operar; usa menos capital, pero depende de que el precio se quede en el rango.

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

