---
description: Las 14 redes EVM compatibles con GTokenTool y qué funciones se pueden usar en cada cadena
---

# Compatibilidad multicadena

La página de creación y la mayoría de herramientas de GTokenTool siguen el selector de red de la parte superior: lo que haces en BNB Chain es igual en Ethereum, Base, Arbitrum y el resto. Abajo se detallan las pocas funciones que solo están disponibles en cadenas concretas.

Cómo emitir un token y cada paso están explicados en [Token estándar](../../chuang-jian-dai-bi/standard-token.md).

## Redes EVM (14)

Cambia de red desde el menú superior; una URL con `?chainId=` también abre directamente la red correspondiente.

| Red | chainId | Notas |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20; red principal para emitir tokens y para casi todas las herramientas |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | L2 de Ethereum de Coinbase |
| Arbitrum One | 42161 | L2 de Ethereum |
| Polygon | 137 | Red EVM |
| opBNB | 204 | L2 de BNB Chain |
| Core | 1116 | Compatible con EVM |
| X Layer (cadena OKB) | 196 | Red EVM de OKX |
| Conflux eSpace | 1030 | Espacio compatible con EVM de Conflux |
| ApeChain | 33139 | Red EVM |
| Morph | 2818 | Red EVM |
| ARC | 5042 | Red EVM |
| Robinhood | 4663 | Red EVM |
| BNB Chain Testnet | 97 | Red de prueba; sus tokens no tienen valor real |

El gas público se paga con la moneda nativa de cada cadena; la tarifa de despliegue de la plataforma varía según la red y el tipo de token (token estándar: BSC 0,05 BNB, ETH/Base/ARB 0,02 ETH, Core 1 CORE, X Layer 0,2 OKB, Conflux 200 CFX). El resto se muestra en la página de creación.

## Funciones multicadena

Siguen el selector de red y funcionan al cambiar de cadena:

* Emisión y gestión de tokens (7 tipos)
* Creación de pools y liquidez: añadir/retirar liquidez V2, crear liquidez y comprar
* Herramientas masivas: envío masivo, muchos a muchos, NFT en masa, añadir tenedores, comprobación masiva de saldos, recolección masiva
* Bloqueo: token, LP y registros
* Herramientas de monedero: creación masiva, monedero vanity, consulta de saldos, transferencia privada, migración de activos
* Herramientas on-chain: gestión de autoridades, vanity de contrato, llamadas masivas, inscripción, snapshot de token, subida de imágenes
* Sitio web, IDO, NFT, mining, lanzamientos

## Funciones exclusivas de BNB Chain

* **Stable pool V3**: solo en la red principal y la red de prueba de BNB Chain.
* **Mercado interno y bundling**: creación, compra agrupada y venta en un clic de FOUR / Flap solo en la red principal de BNB Chain.
* **Bot de capitalización y copy trading**: el bot sigue el menú de redes y funciona en todas; la **membresía de capitalización** solo se abre en BNB Chain y luego sirve en todas las cadenas.

Si eliges la cadena equivocada, la página sigue visible, pero las operaciones se desactivan o avisan de que cambies de red.

## Preguntas frecuentes

### P: ¿Por qué algunas funciones no funcionan al cambiar de cadena?

**R:** El stable pool V3 y el mercado interno con bundling solo están en BNB Chain; la membresía de capitalización se abre en BNB Chain. El resto sigue el selector de red.

### P: ¿Las tarifas son iguales al cambiar de red?

**R:** No. La tarifa de despliegue varía por red y tipo de token, y el gas on-chain también cambia. La referencia es la página y la pantalla de confirmación del monedero.
