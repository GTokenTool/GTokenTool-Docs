---
description: "GTokenTool convierte todo el proceso operativo on-chain «emitir token → añadir liquidez → bloquear → distribuir en masa → gestionar la capitalización» en herramientas listas para usar: cambia de cadena y empieza."
---

# Resumen de funciones

### BNB Chain (www.gtokentool.com)

| Categoría | Función | En una frase | Acceso |
| ------- | -------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| Emisión | Crear token en un clic | Estándar / dividendos black hole / marketing con recompra / dividendos para tenedores / LP con pool / interés para tenedores / dividendos NFT: 7 tipos | [tokenfactory](https://www.gtokentool.com/tokenfactory) |
| Lanzamiento | Crear lanzamiento (Rune / Inscription) | Precio unitario fijo, airdrop con quema y límites de compra | [createInscription](https://www.gtokentool.com/createInscription) |
| Lanzamiento | Lanzamiento nuevo | Consigue tokens nuevos a precio unitario fijo on-chain y consulta precio, progreso y cantidad por lote en tiempo real | [fwlist](https://www.gtokentool.com/fwlist) |
| Liquidez | Añadir / retirar liquidez V2 | Añadir y retirar pools normales | [addliquidity](https://www.gtokentool.com/addliquidity) |
| Liquidez | Crear stable pool V3 | Crear un pool de rango estrecho en PancakeSwap V3 con un solo token | [stableSwap](https://www.gtokentool.com/stableSwap) |
| Liquidez | Crear pool y comprar a la vez | Crear el pool y hacer la primera compra en el mismo bloque | [createLiquidityAndBuy](https://www.gtokentool.com/createLiquidityAndBuy) |
| Mercado interno / trading | Mercado interno Flap | Crear en el mercado interno y comprar en lote | [flap](https://www.gtokentool.com/flap) |
| Mercado interno / trading | Zona Four | Crear en Four.meme y comprar agrupado | [bundle](https://www.gtokentool.com/bundle) |
| Mercado interno / trading | Vender en un clic | Vender desde varias direcciones en el mismo bloque; compatible con FOUR / V2 / V3 | [FourSell](https://www.gtokentool.com/FourSell) |
| Masivo | Transferencia masiva / airdrop | Enviar tokens a hasta 200 direcciones de una vez | [sendertoken](https://www.gtokentool.com/sendertoken) |
| Masivo | Recolectar activos en masa | Reunir activos de varios monederos en una dirección | [collection](https://www.gtokentool.com/collection) |
| Masivo | Enviar NFT en masa | Enviar varios NFT a la vez | [sendernft](https://www.gtokentool.com/sendernft) |
| Bloqueo | Bloqueo de token | Bloquear tus tokens de forma periódica o lineal | [tokenlock](https://www.gtokentool.com/tokenlock) |
| Bloqueo | Bloqueo de liquidez LP | Bloquear el pool como prueba de que no se va a retirar | [lplock](https://www.gtokentool.com/lplock) |
| Bloqueo | Mis registros de bloqueo | Consultar tus bloqueos | [lockrecords](https://www.gtokentool.com/lockrecords) |
| Staking mining | Crear staking mining | Recompensas diarias, periodo de bloqueo y referidos | [mining](https://www.gtokentool.com/mining) |
| Staking mining | Lista de staking mining | Ver tokens en staking, recompensas y participantes | [miningList](https://www.gtokentool.com/miningList) |
| Staking mining | Crear staking NFT | Combinar mining de NFT con token de recompensa | [pledgeNFT](https://www.gtokentool.com/pledgeNFT) |
| Staking mining | Lista de staking NFT | Recompensas y participantes de pools NFT | [miningListnft](https://www.gtokentool.com/miningListnft) |
| Operación | Gestión de capitalización (bot) | Genera volumen y capitalización automáticamente; membresía y referidos consultables | [bot](https://www.gtokentool.com/bot) |
| Operación | Preventa IDO | Configurar fechas, cupo, tipo de cambio y recompensas por referidos | [idov2](https://www.gtokentool.com/idov2) |
| Operación | Añadir tenedores | Aumentar el número de direcciones tenedoras mediante un mecanismo | [increaseAddr](https://www.gtokentool.com/increaseAddr) |
| Monedero | Herramientas de monedero | Crear en masa, monederos vanity, comprobar saldos, transferencia privada | [wallet](https://www.gtokentool.com/wallet) |
| Activos | Gestión de tokens | Gestionar tokens ya emitidos | [managetokens](https://www.gtokentool.com/managetokens) |
| Herramientas | Crear NFT | Acuñar NFT en un clic | [nft](https://www.gtokentool.com/nft) |
| Herramientas | Vanity de contrato | Generar direcciones de contrato fáciles de recordar | [tool/vanity](https://www.gtokentool.com/tool/vanity) |

### Solana (sol.gtokentool.com)

| Categoría | Función | En una frase | Acceso |
| --- | ------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Emisión | Crear token en un clic | Estándar / token con comisión Token-2022 / dividendos para tenedores | [Token/createToken](https://sol.gtokentool.com/Token/createToken) |
| Emisión | Clonar token | Replicar un token existente | [Token/cloneToken](https://sol.gtokentool.com/Token/cloneToken) |
| Emisión | Gestión de autoridades | Emitir, actualizar metadatos, cambiar autoridad, congelar, quemar, retirar comisiones | [Token/management](https://sol.gtokentool.com/Token/management) |
| Emisión | Snapshot / auditoría del token | Snapshot de tenedores y auditoría del contrato | [Token/Snapshot](https://sol.gtokentool.com/Token/Snapshot) · [Token/audit](https://sol.gtokentool.com/Token/audit) |
| NFT | Acuñar NFT | Acuñar NFT en un clic | [nft-mint](https://sol.gtokentool.com/nft-mint) |
| Liquidez | Crear / retirar pool | Crear pools y retirarlos uno a uno o en masa | [liquidityManagement](https://sol.gtokentool.com/liquidityManagement/CreatePool) |
| Bloqueo | Crear bloqueo | Bloquear tokens | [locks/createLock](https://sol.gtokentool.com/locks/createLock) |
| Masivo | Transferencia / recolección masiva | Envíos y recolección en masa | [batchTransfer](https://sol.gtokentool.com/batchTool/batchTransfer) · [gather](https://sol.gtokentool.com/batchTool/gather) |
| Monedero | Crear monederos en masa / vanity / migrar activos / transferencia relé / WSOL | Gestión de múltiples cuentas y migración de activos | [walletManagement](https://sol.gtokentool.com/walletManagement) |
| IDO | Preventa | Emisión y suscripción | [ido](https://sol.gtokentool.com/ido) |
| Operación | Capitalización / compra dirigida / copy-sell / auto-congelación | Herramientas de market making y trading en Raydium / Pump / Jup, etc. | [market](https://sol.gtokentool.com/market) |
| Operación | Set de herramientas Pump | Compra agrupada / venta / migrar y comprar / micro trading / compras para volumen | [pump](https://sol.gtokentool.com/pump) |

### Otras cadenas (resumen)

* **Ethereum / Arbitrum / Base / Core / OKB (X Layer)/ Polygon / CFX**: usan las mismas herramientas de emisión y masivas del sitio principal; basta con cambiar de red arriba. Emisión directa: [Ethereum](https://www.gtokentool.com/tokenfactory?chainId=1) · [Arbitrum](https://www.gtokentool.com/tokenfactory?chainId=42161) · [Base](https://www.gtokentool.com/tokenfactory?chainId=8453) · [Core](https://www.gtokentool.com/tokenfactory?chainId=1116) · [OKB (X Layer)](https://www.gtokentool.com/tokenfactory?chainId=196) · [Polygon](https://www.gtokentool.com/tokenfactory?chainId=137) · [CFX](https://www.gtokentool.com/tokenfactory?chainId=1030)
* **TRON** ([tron.gtokentool.com](https://tron.gtokentool.com)): [emitir token (incluye open source)](https://tron.gtokentool.com/createToken) · [envío masivo](https://tron.gtokentool.com/batchSender) · [recolección masiva](https://tron.gtokentool.com/collect) · [alquiler de energía](https://tron.gtokentool.com/energy)
* **TON** ([ton.gtokentool.com](https://ton.gtokentool.com)): [emitir token](https://ton.gtokentool.com/create) · [envío multifirma](https://ton.gtokentool.com/send?tab=0) · [crear monederos en masa](https://ton.gtokentool.com/send?tab=2) · [recolección masiva](https://ton.gtokentool.com/collection) · [liquidez](https://ton.gtokentool.com/fluidity/create)
* **SUI** ([sui.gtokentool.com](https://sui.gtokentool.com)): [emitir token](https://sui.gtokentool.com/Token/createToken) · [emitir más](https://sui.gtokentool.com/Token/mint) · [gestión de autoridad / renunciar](https://sui.gtokentool.com/Token/management) · [quemar](https://sui.gtokentool.com/Token/burn) · [bloquear / congelar](https://sui.gtokentool.com/Token/block) · [transferencia masiva](https://sui.gtokentool.com/batchTool/batchTransfer) · [crear pool y LP](https://sui.gtokentool.com/LiquidityManagement/createPool) · [bot de volumen](https://sui.gtokentool.com/market)

### Límites de compatibilidad

* **Las herramientas de juego del sitio principal (mercado interno Flap, Zona Four, compra / venta en el mismo bloque, gestión de capitalización, IDO, lanzamientos, mining, etc.) solo están disponibles en la red principal de BNB Chain**; en cadenas no compatibles la página se puede abrir, pero los botones de operación se desactivan y avisan de que hay que cambiar de red.
* Solana tiene su **propio** conjunto de herramientas de capitalización / Pump, independiente del de BNB.
* Cualquier herramienta se puede abrir directamente en una red EVM con `?chainId=`, por ejemplo `?chainId=56` (BNB) o `?chainId=8453` (Base).

### Tarifas

Consulta [Tarifas de servicio](https://docs.gtokentool.com/fu-wu-fei-yong); el importe válido es el que muestra la plataforma en tiempo real.

### Por dónde empezar

* Emitir un token en BNB → [tokenfactory](https://www.gtokentool.com/tokenfactory)
* Emitir un token en Solana → [Token/createToken](https://sol.gtokentool.com/Token/createToken)
* Ya tienes token y quieres abrir el mercado → [añadir liquidez](https://www.gtokentool.com/addliquidity) (BNB)· [crear pool](https://sol.gtokentool.com/liquidityManagement/CreatePool) (Solana)
