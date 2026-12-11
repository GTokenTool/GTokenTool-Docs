---
description: "Retira liquidez de pools directos Raydium / PumpSwap / Meteora; 0,005 SOL por operación."
---

# Retirar liquidez en Solana

La herramienta de **retirar liquidez** de GTokenTool busca tu posición directa por «contrato del token + moneda de cotización + tipo de pool» y, tras firmar, devuelve el SOL y los tokens al monedero.

La comisión es de **0,005 SOL por operación** (página: `coste 0,005 SOL`), más red.

Compatible con **Raydium AMM V4, CPMM, CLMM, PumpSwap y Meteora DAMM V2**.

## Antes de empezar

1. El monedero con la posición ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), en **Solana Mainnet**.
2. Reserva **0,005 SOL** más la red.
3. El tipo de pool y la moneda de cotización (SOL / USDT / USDC) usados al crear.

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Retirar"><figcaption><p>Retirar liquidez (sin conectar / 0,005 SOL)</p></figcaption></figure>

### 2. Indica token, cotización y tipo

Elige el mismo **V4 / CP / CL / PS / D2** que al crear e indica el contrato y la cotización. La herramienta solo reconoce el pool directo del tipo correcto.

### 3. Consulta la posición y la cantidad

Tras mostrar el ID del pool, el LP total y tu saldo:

* AMM / CPMM / PumpSwap: retira por **cantidad de LP**, con atajos 25/50/75/100 %.
* CLMM / DAMM V2: retira por **porcentaje 0–100 %**; el 100 % cierra el NFT de posición.

### 4. Firma

Confirma **0,005 SOL** y firma. Los activos vuelven al monedero conectado. La página no da una estimación exacta; manda la liquidación en cadena.

## Resultado y avisos

* Si no encuentra la posición, suele ser moneda o tipo incorrectos, o que la posición está en otro DEX.
* Para renunciar para siempre a retirar, usa [quemar liquidez](burn-liquidity.md).
* Con varias posiciones de PumpSwap, usa la [retirada en lote](batch-remove-liquidity.md).

## Preguntas frecuentes

### P: ¿Se ve cuánto se recupera antes?

**R:** La página muestra el pool y el LP; la cantidad real se liquida con la proporción del pool en el momento.

### P: ¿Además de 0,005 SOL se paga algo?

**R:** La red y la prioridad de Solana, a cargo del monedero conectado.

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
