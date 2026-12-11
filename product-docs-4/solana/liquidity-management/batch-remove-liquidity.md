---
description: "Retira en lote las posiciones de LP de PumpSwap del monedero; 0,001 SOL por posición."
---

# Retirar liquidez en lote en Solana

La herramienta de **retirada en lote** de GTokenTool escanea las posiciones de LP de **PumpSwap** del monedero y permite retirar varias con un clic. La parte bloqueada no entra en la retirada en lote; hay que tratarla en la gestión de bloqueos al vencer.

La comisión es de **0,001 SOL por cada posición seleccionada** (resumen: `comisión 0,001 SOL × N`), más red.

## Antes de empezar

1. El monedero con LP de PumpSwap ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), en **Solana Mainnet**.
2. Reserva `0,001 SOL × posiciones` más red.
3. Si solo quieres retirar un pool que no es PumpSwap, usa [retirar liquidez](remove-liquidity.md).

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="Lote"><figcaption><p>Retirada en lote (posiciones 0 / 0,001 SOL × 0)</p></figcaption></figure>

### 2. Consulta las posiciones

Al conectar, la página lista las posiciones de PumpSwap con LP > 0 y distingue retirables / parcialmente bloqueadas / totalmente bloqueadas. Las bloqueadas no entran en el lote.

### 3. Marca las posiciones

Cada posición se marca por separado. La página retira **todo** el LP de las marcadas; para retirar una parte, usa la página de un solo pool.

### 4. Confirma y firma

Revisa «seleccionadas» y «comisión 0,001 SOL × N», ejecuta y confirma. Normalmente cada pool es una transacción independiente, así que el monedero puede pedir varias firmas seguidas.

## Resultado y avisos

* El SOL y los tokens retirados vuelven al monedero.
* El LP bloqueado se trata al vencer en [gestión de bloqueos](https://sol.gtokentool.com/zh-CN/locks/managementLock).

## Preguntas frecuentes

### P: ¿Se pueden marcar solo algunas posiciones?

**R:** Sí, con las casillas.

### P: ¿Por qué hay varias transacciones?

**R:** Cada pool va por separado; la página las envía una a una.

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
