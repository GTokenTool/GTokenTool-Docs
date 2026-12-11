---
description: Subir el logo, añadir liquidez, bloquear, gestionar la capitalización y preguntas frecuentes tras el lanzamiento
---

# Lanzamiento y circulación

Subir el logo, añadir liquidez, bloquear, gestionar la capitalización y preguntas frecuentes tras el lanzamiento. Para los pasos detallados, consulta el tutorial de cada función.

## Tutoriales relacionados

- [Liquidez y creación de pools](../evm/liquidity/README.md)
- [Bloqueo](../evm/lock/README.md)
- [Bot de capitalización](../evm/market/README.md)

Un token no vale nada hasta que circula; el proceso no termina al «crear» el token. La gestión posterior, el soporte al trading y la resolución de problemas determinan si el proyecto funciona con fluidez. Ese es el objetivo de esta sección.

### 1. ¿Dónde están los tokens después de emitirlos?

* Todos los tokens entran en la «dirección del monedero conectado al crear el token».

### 2. ¿Por qué no veo el token en el monedero?

* Algunos monederos no muestran los tokens automáticamente; hay que añadirlos manualmente con la opción de token personalizado.

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. ¿Cómo hago open source y verifico el contrato tras emitir?

* Los requisitos de verificación varían según la blockchain:
* Las cadenas EVM (BSC, ETH, Base, etc.) son open source por defecto, sin acción adicional;
* X Layer requiere open source manual ([tutorial de open source](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng));
* Solana, Sui y Ton no necesitan open source por ahora;
* TRON requiere open source manual ([tutorial de open source](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. ¿Cómo hago para que el token se pueda operar?

* Necesitas crear un pool de liquidez para que el token se pueda operar. Cada blockchain y plataforma de trading tiene su forma de añadir liquidez; consulta estos tutoriales:
* [Raydium AMM: crear liquidez (añadir pool) en Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Raydium CPMM: crear liquidez (añadir pool) en Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Añadir liquidez de stablecoin (CLMM) en Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [PumpSwap: crear liquidez y comprar en Solana](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Meteora DLMM: crear liquidez en Solana](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [BNB Chain (BSC): crear liquidez y comprar el 100% por adelantado](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Sui: crear un stable pool en Cetus](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. ¿Se puede transferir el token sin pool?

* Sí. Las transferencias entre monederos no dependen de que exista un pool; se pueden hacer en cualquier momento.

### 6. ¿Por qué mi token aparece como de alto riesgo?

* El token estándar no tiene ningún riesgo. Muchas plataformas de riesgo o custodia evalúan según las autoridades del contrato, el tamaño del pool, la distribución de tenedores y otras reglas; cada plataforma usa una lógica distinta, por lo que las funciones complejas (emisión adicional, lista negra) se marcan con más facilidad. Por ejemplo, el mismo token puede pasar en OKX y fallar en Binance. Si te importa el riesgo, crea directamente un **token estándar**.

### 7. ¿Por qué no veo el logo del token?

* Cada monedero, blockchain y plataforma aplica reglas distintas:
* **De pago**: algunas plataformas (por ejemplo Ave, el monedero TP) cobran por mostrarlo;
* **Automático**: algunas plataformas (por ejemplo OKX Wallet) pueden mostrar el logo de Solana por defecto;
* **Subida manual**: algunas cadenas (por ejemplo BSC, ETH) exigen subir el logo y aportar web y redes sociales para revisión;
* **Integración de datos**: algunas plataformas (por ejemplo PancakeSwap, el monedero Trust) toman datos de CMC y CG.
* Para subir el logo, contacta con el administrador del grupo [@xuxugege](https://t.me/xuxugege).

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. ¿Por qué el token no tiene precio?

* La visualización del precio la decide la plataforma:
* Compatible: tras crear el pool y operar, Ave, Dextool, GMGN y similares pueden mostrar precio; OKX Wallet puede mostrarlo;
* No compatible: plataformas como el monedero TP pueden mostrarlo solo si hay «mucho volumen, muchos tenedores y un pool grande»; no hay un estándar único.

### 9. ¿Hace falta crear una web y un whitepaper para el token?

* Se recomienda (si el presupuesto y la capacidad lo permiten). Un proyecto de token maduro suele tener: web, whitepaper, grupo de Telegram, cuenta de Twitter, blog en Medium y Discord.
* Recomendaciones avanzadas:
* Contactar con una empresa de auditoría para obtener un informe del token;
* Solicitar la inclusión en CMC (CoinMarketCap);
* Solicitar la inclusión en CG (CoinGecko).

### 10. ¿Puedo vincular mi token a un negocio, empresa o app offline?

* Depende de la complejidad de la integración; en general es poco probable. Hace falta un equipo técnico para la integración y el token debe cumplir la normativa.

### 11. ¿Puedo usar mi token en otra blockchain?

* Técnicamente sí, pero hay que construir un puente cross-chain. Con un puente, el token pasa de una cadena a varias blockchains. Sin soporte de puente, no es posible.

### 12. Tras emitir el token no tengo dinero para añadir liquidez ni subir el logo. ¿Puedo hacer una preventa?

* Sí. La preventa consiste precisamente en reunir fondos por adelantado con tu token y usar ese dinero para promocionarlo.
* [Preventa Rune](https://www.gtokentool.com/createInscription), [IDO private sale](https://www.gtokentool.com/idov2?chainId=56).

### 13. ¿Quién puede crear un pool de liquidez?

* En teoría, cualquier dirección que tenga el token, pero normalmente lo crea el propio proyecto. Si activas «activar trading manual», nadie más podrá crearlo.

### 14. Una vez creado el pool, ¿cómo y dónde operan los usuarios?

* Normalmente donde creaste el pool. Por ejemplo, los tokens de BSC se operan en PancakeSwap, los de ETH en Uniswap y los de Solana en Raydium.

### 15. ¿Se puede operar directamente en OKX Web3 Wallet o en el swap del monedero TP?

* No necesariamente. Los monederos usan agregadores de DEX que solo admiten tokens que cumplen sus requisitos (por ejemplo, el swap de TP y el Swap integrado de Phantom tienen requisitos claros). Si tu token no se puede operar en un monedero concreto, pregunta al soporte de ese monedero.

### 16. ¿Cuánto dinero hay que aportar para crear un pool? ¿Hay un mínimo?

* No existe un «mínimo universal» para abrir un pool por primera vez; en teoría puedes aportar muy poco. La cantidad (USDT, BNB, ETH, etc.) depende totalmente de tu presupuesto y objetivos; no hay un estándar obligatorio.

### 17. ¿Influye la cantidad de dinero que aporto?

* En general, cuanto más dinero aportas, más tokens se pueden operar.

* Con 100 USDT, un usuario puede comprar tokens por valor de 100–200 USDT por operación;
* Con 10 USDT, solo podrá comprar tokens por valor de 10 USDT por operación.

### 18. ¿Hay alguna forma de aportar poco dinero pero que los usuarios puedan comprar mucho?

* Normalmente el pool debe tener una cantidad equivalente de USDT para que el usuario compre. Con un stable pool sí es posible.
* En Solana puedes usar [crear un stable pool CLMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity). Con «añadir pool con un solo token» aportas solo tu token, sin USDT, y los usuarios pueden comprar: así se consigue el «pool pequeño, importe grande».

### 19. ¿Hay que meter todos los tokens en el pool? ¿Se puede reservar una parte?

* Claro. Al crear liquidez por primera vez puedes añadir la cantidad que quieras (sin superar el suministro total); no hace falta meterlo todo. Cuánto reservar es decisión tuya.

### 20. ¿Se pueden agotar los tokens del pool? ¿Qué pasa si se agotan?

* Según la lógica del contrato del pool, la situación «se agotan los tokens del pool» no ocurre. La cantidad baja con las compras, pero el precio sube gradualmente. Así, la cantidad tiende a cero y el precio sube de forma indefinida. La cantidad no llega a cero, solo disminuye poco a poco. Cuanto más alto el precio, menos tokens se pueden comprar. Si quieres aumentar la cantidad del pool, añade liquidez.

* <mark style="color:blue;">Aviso importante:</mark> no transfieras tokens directamente a la dirección del pool, porque podrías vaciar el USDT del pool.

### 21. ¿Se puede recuperar el dinero aportado al pool?

* Al crear el pool recibes un token LP (comprobante de liquidez) que representa tu parte. Mientras no lo quemes, puedes retirar tokens del pool cuando quieras. La cantidad que puedes retirar depende de lo que haya en el pool en ese momento.

### 22. Cuando alguien compra mi token, ¿adónde va el dinero? ¿A mi dirección?

* No. Cuando alguien compra tu token, el dinero entra en el pool y el pool le entrega tokens. Al vender, los tokens entran en el pool y el pool le entrega dinero. Todo el proceso se apoya en el pool. Si quieres recibir el dinero de las compras, debes retirar el pool.

* El usuario compra: el dinero entra en el pool y el pool le envía tokens;
* El usuario vende: los tokens entran en el pool y el pool le envía dinero;
* El proyecto cobra: hay que retirar el pool para obtener el dinero de las compras.

### 23. Si alguien compra mi token, ¿puedo congelarlo para que no venda?

* Si el token tiene función de lista negra, sí. Pero es una función de alto riesgo y el token puede marcarse como de alto riesgo.

### 24. ¿Cómo se fija el precio del token?

* El precio inicial lo determina la proporción de la primera vez que añades liquidez. Si añades 100 U y 100 tokens, el precio inicial es 1 U. Si añades 100 U y 10.000 tokens, el precio inicial es 0,01 U, y así sucesivamente.

* Añadir 100 USDT + 100 tokens → precio inicial = 1 USDT/token;
* Añadir 100 USDT + 10.000 tokens → precio inicial = 0,01 USDT/token.
* La subida y bajada del precio solo depende de las compras y ventas. Cuando hay más presión compradora que vendedora, el precio sube; al contrario, baja. En resumen: cuanto más se compra, más sube; cuanto más se vende, más baja.

### 25. ¿Se puede fijar el precio del token?

* Con un stable pool, el precio puede moverse en un rango estrecho y mantenerse relativamente estable.

* [Solana: crear un stable pool CLMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana: crear liquidez con Meteora DLMM](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Sui: crear un stable pool en Cetus](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. Dicen que para crear un pool en Solana hace falta un market ID. ¿Es cierto?

* No del todo. En Solana la plataforma ofrece seis tipos de pool: AMM, AMM V4, CPMM, CLMM, PumpSwap y DLMM stable pool. De los seis, solo AMM requiere market ID (antes de crear un AMM hay que crear el market ID y pagar el coste). Si no quieres pagarlo, elige otro tipo. Consulta estos tutoriales:

* [Raydium AMM: crear liquidez (añadir pool) en Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Raydium CPMM: crear liquidez (añadir pool) en Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Añadir liquidez de stablecoin (CLMM) en Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [PumpSwap: crear liquidez y comprar en Solana](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Meteora DLMM: crear liquidez en Solana](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. Entonces, ¿qué es un market ID?

* El Openbook Market ID es un identificador único que permite operar tu token en plataformas DeFi. Con ese ID, las plataformas reconocen tu liquidez, por lo que un ID solo sirve para un par de trading (por ejemplo USDT/SOL). Es un producto histórico y no es un paso obligatorio.

* [Herramienta para crear market ID](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [tutorial para crear market ID](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. He creado el pool, pero al operar me dice que no hay liquidez suficiente. ¿Por qué?

* Normalmente hay dos causas:

* El DEX no admite esa liquidez (por ejemplo, el agregador de OKX Wallet no admite algunos pools);
* La cantidad de la operación supera los tokens del pool: añade liquidez o reduce el importe.

### 29. La liquidez que creé usa el par BNB. ¿Se puede comprar con USDT?

* Sí. El pool convierte automáticamente el USDT en BNB dentro del pool, así que no te preocupes: puedes intercambiar con normalidad.
