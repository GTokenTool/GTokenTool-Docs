---
description: "Guía de apoyo para crear y retirar liquidez en la interfaz antigua de Raydium (V2 / AMM); se recomienda usar CreatePool de GTokenTool."
---

# Raydium V2: crear y retirar liquidez

Esta página describe el flujo aproximado para añadir y retirar liquidez en la **interfaz antigua de Raydium** (a menudo llamada V2 / AMM estándar, que usa mercado de OpenBook). Si usas sobre todo GTokenTool, es mejor crear el pool directamente en la página de la plataforma; costes y pasos mandan según la web actual.

## Antes de empezar

1. Un monedero de Solana como Phantom, en Mainnet.
2. El token objetivo suele necesitar **el permiso de congelación renunciado** (si no, la creación oficial puede dar `freeze authority enabled`). Se hace en [gestión de tokens](https://sol.gtokentool.com/zh-CN/Token/management).
3. En la ruta oficial antigua V2 normalmente hace falta un **Market ID de OpenBook**. En GTokenTool usa [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) con **AMM V4** (crea el mercado automáticamente, sin mantener una página aparte de Market ID).
4. Reserva la comisión oficial de creación, el alquiler del mercado y la red (varía según Raydium/OpenBook; manda cada página).

## Pasos

### Opción recomendada: GTokenTool

Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), elige **AMM V4** (o CPMM) y sigue el tutorial de [gestión de liquidez](../liquidity-management/). La comisión es de **0,08 SOL por pool**.

### Añadir en la interfaz oficial V2 (apoyo)

1. Con el Market ID, abre la página de liquidez de Raydium (el dominio y la entrada oficiales cambian; guíate por [raydium.io](https://raydium.io); la documentación antigua usa `v2.raydium.io/pools`). Si no guardaste el Market ID, búscalo en el explorador con el hash de creación, en el detalle de la transacción:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Conecta el monedero → crear pool → indica el Market ID de OpenBook.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Indica las cantidades de ambos lados y la hora de apertura → confirma la inicialización. Normalmente hay que aprobar **varias** transacciones; si falta una, falla.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. Guarda el ID del AMM/pool. Si la apertura es futura, puede que aún no veas la posición.

### Retirar en la interfaz oficial

1. En «Liquidez / Portfolio» de Raydium busca tu posición.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Elige retirar, indica LP o porcentaje (MAX = todo) → confirma.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

También puedes usar [retirar liquidez](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) de GTokenTool (**0,005 SOL**).

## Resultado y avisos

* Los tirones de la UI oficial son habituales; si no responde, refresca, cambia de nodo o usa GTokenTool.
* En Solana, «bloquear el pool» suele hacerse [quemando LP](../liquidity-management/burn-liquidity.md) o [creando un bloqueo](../lock/create-lock.md), no con plataformas centralizadas.

## Preguntas frecuentes

### P: Aparece «base token freeze authority enabled».

**R:** Renuncia antes al permiso de congelación y vuelve a crear.

### P: Aparece «base lot size is zero».

**R:** Falta saldo o la cantidad de cotización es muy baja; sube la cantidad de la moneda de cotización.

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
