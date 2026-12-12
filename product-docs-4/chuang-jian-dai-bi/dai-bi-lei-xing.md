---
description: "Diferencias de mecanismo y consejos para elegir entre los 7 tipos de token de GTokenTool: estándar, dividendos black hole, marketing con recompra, dividendos para tenedores, dividendos LP, interés para tenedores y dividendos NFT"
---

# Tipos de token (7)

Elige una vez en «Seleccionar tipo de token» en la página de creación; el tipo define el mecanismo de transacción y la estructura de comisiones del contrato. Si te equivocas tendrás que desplegar de nuevo, así que contrasta primero la tabla con lo que necesitas.

## Videotutorial

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Tipo | Mecanismo | Adecuado para | Tarifa BSC | Notas |
| --- | --- | --- | --- | --- |
| [Token estándar](../evm/start/duo-lian-zhi-chi.md) | Sin impuesto de transacción ni mecanismos extra; contrato limpio | Proyectos que necesitan un contrato genérico y operarlo ellos mismos | 0,05 BNB | Se reconoce como token estándar en monederos, DEX y exploradores |
| [Dividendos black hole](black-hole-dividends.md) | La comisión se envía a la dirección black hole para quemarla y se convierte en peso de dividendos para tenedores | Modelos deflacionarios que reinvierten el volumen en los tenedores | 0,01 BNB; 0,25% en cada transacción | Lógica compleja y gas más alto; no se recomienda en cadenas con gas caro |
| [Marketing con recompra](liquidity-generator-token.md) | El impuesto vuelve al monedero de marketing y se recompra para añadir liquidez | Proyectos con presupuesto de promoción a largo plazo | 0,05 BNB | Impuesto de compra y venta configurables por separado |
| [Dividendos para tenedores](baby-token.md) | El impuesto se reparte en un token principal según la tenencia | Proyectos de comunidad que premian mantener | 0,05 BNB | Permite umbral de reparto y tenencia mínima; gas alto |
| [Añadir liquidez (dividendos LP)](add-pool-lp-dividend-token.md) | El impuesto se reparte entre los tenedores de LP según proporción | Profundizar el pool y reducir el slippage | 0,05 BNB | El usuario debe añadir liquidez antes para tener LP que repartir |
| [Interés para tenedores (compuesto)](interest-bearing-token.md) | El saldo crece automáticamente por interés compuesto | Fomentar la tenencia a largo plazo sin vender | 0,05 BNB | Los parámetros se pueden cambiar antes de empezar y se bloquean al iniciar; si se desactiva no genera interés y se puede reactivar después |
| [Dividendos NFT + dividendos LP](nft-dividend-token.md) | El impuesto se reparte entre tenedores de NFT y LP a la vez | Comunidades NFT que quieren vincular NFT y token | 0,05 BNB | Requiere un contrato NFT previo; los pesos de NFT y LP son ajustables |

Los precios de la tabla son del token estándar en BSC. ETH, Base y Arbitrum 0,02 ETH; X Layer 0,2 OKB; Core 1 CORE; las demás cadenas y tipos se muestran en la página de creación. El gas on-chain se calcula aparte. El rango real de tipos disponibles en cada cadena depende de la página de creación.

## Cómo elegir: responde tres preguntas

1. **¿Necesitas impuesto de transacción?** Si no, elige token estándar: contrato más simple y menos limitaciones al integrar herramientas.
2. **¿A quién va el impuesto?** A los tenedores → dividendos para tenedores; a promoción → marketing con recompra; a profundizar el pool → dividendos LP; a deflación → dividendos black hole.
3. **¿Tienes otros activos?** Si hay comunidad NFT, puedes sumar dividendos NFT; si quieres crecimiento compuesto, elige interés para tenedores.

## El impuesto no es una comisión de la plataforma

El 0,25% que descuenta el token de dividendos black hole lo ejecuta el contrato del token y no tiene relación con la tarifa de la plataforma. La tarifa de plataforma se cobra una sola vez al desplegar; consulta [Tarifas de servicio](../fu-wu-fei-yong.md).

## Preguntas frecuentes

### P: Si elijo un tipo con impuesto, ¿puedo cambiar la tasa después?

Depende de si el contrato del tipo elegido ofrece una entrada para modificarla; la página de creación lo indica. En los tipos sin entrada de modificación, la tasa queda fijada al desplegar.

### P: ¿Cuándo se bloquean los parámetros del token de interés compuesto?

Los parámetros de reparto se pueden cambiar antes de iniciar el interés; una vez iniciado quedan bloqueados y no se pueden modificar. Desactivar el interés solo detiene la generación de interés y se puede reactivar después.

### P: ¿Puedo emitir un token estándar y un token con dividendos en la misma cadena?

Sí. Son dos despliegues independientes, generan dos contratos no relacionados y cada uno cobra una tarifa de plataforma.

### P: ¿Cómo combino tipo y cadena?

El tipo sirve en todas las cadenas EVM y el flujo es el mismo. Elige el tipo en esta página y luego la cadena y el acceso en [los tutoriales de emisión por cadena](biao-zhun-dai-bi/README.md).

