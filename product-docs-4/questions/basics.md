---
description: "Qué es emitir un token, qué cadena elegir y si hace falta programar: conceptos que conviene tener claros antes de tu primer token"
---

# Conceptos básicos

Qué es emitir un token, qué cadena elegir y si hace falta programar: conceptos que conviene tener claros antes de emitir tu primer token. Para los pasos detallados, consulta el tutorial de cada función.

## Tutoriales relacionados

- [Resumen de funciones](../functions.md)
- [Compatibilidad multicadena](../evm/start/duo-lian-zhi-chi.md)
- [Comparativa de tipos de token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)

Esta sección se centra en los conceptos y la lógica básica de la emisión de tokens para que los principiantes tengan una idea correcta y eviten errores por malentendidos. Las preguntas clave son:

### 1. ¿Qué significa exactamente «emitir un token»?

* **Emitir un token**: crear un Token en una blockchain. Tú decides el nombre y la cantidad; eres el fundador de ese token.

### 2. ¿En qué cadena debería emitir un principiante?

* **Idoneidad técnica para principiantes**: por umbral técnico y coste, **BNB Smart Chain (BSC) y Solana** son las más adecuadas para empezar. GTokenTool admite muchas cadenas principales.

### 3. ¿Cómo se emite un token?

* Lo normal es que un programador escriba el código y lo despliegue en la blockchain. Si no sabes programar, usa una plataforma de emisión en un clic como GTokenTool. Basta con pagar una pequeña tarifa de servicio y el token queda creado.

### 4. ¿Las plataformas de emisión tienen puertas traseras?

* Las plataformas de emisión ganan con la tarifa de servicio, es decir, con el coste de creación. Cada vez que creas un token, GTokenTool cobra la tarifa correspondiente. Los contratos de GTokenTool son open source y se pueden verificar en el explorador de bloques. Si tienes dudas, puedes auditar el código del contrato tú mismo.

### 5. ¿Cuánto cuesta la tarifa de servicio?

* Cada blockchain tiene una tarifa distinta y normalmente se paga con la moneda nativa de esa cadena. Por ejemplo, en BNB Chain cobramos BNB; en Solana, SOL. Puedes consultar el detalle por cadena en [el documento de tarifas](https://docs.gtokentool.com/fu-wu-fei-yong).

### 6. ¿Se puede operar con el token una vez emitido?

* Sí, siempre que crees un pool de liquidez para ese token.

### 7. ¿El token puede cotizar en Binance u OKX?

* En teoría no; hace falta el respaldo del exchange.

### 8. ¿El token puede mostrar precio?

* Algunas plataformas lo muestran (por ejemplo Ave, GMGN, Dextool) y otras no. Consulta al soporte de la plataforma correspondiente.

### 9. ¿Se verán el logo y la descripción del token?

* Cada plataforma y monedero aplica sus propias reglas: algunos lo muestran directamente, otros cobran y otros no lo admiten.

### 10. ¿Mi token aparecerá en GMGN o DexScreener?

* Por supuesto. Una vez creada la liquidez y realizadas transacciones, el token se puede consultar en GMGN, Ave, Dextool, DexScreener y plataformas similares.

### 11. ¿El análisis de riesgo de mi token saldrá todo en verde? ¿Será de alto riesgo?

* El riesgo depende de la blockchain y de las funciones del token. Si te preocupa especialmente el riesgo, no crees tokens con funciones: crea un token estándar y el análisis saldrá todo en verde. En cuanto añades funciones, hay riesgo potencial.

### 12. ¿Qué es el mercado interno y en qué se diferencia de la emisión en un clic?

<table><thead><tr><th width="101.99996948242188">Tipo</th><th>Requisito de pool</th><th>Propiedad del token</th><th>Mecanismo</th><th>Control del proyecto</th></tr></thead><tbody><tr><td>Emisión en mercado interno</td><td>No requiere crear pool</td><td>Hay que comprar; no hay tokens iniciales</td><td>Sin funciones</td><td>Prácticamente sin control</td></tr><tr><td>Emisión en un clic</td><td>El pool se crea manualmente</td><td>Todo entra en tu monedero</td><td>Se pueden crear varias funciones</td><td>Mayor control</td></tr></tbody></table>

* Emisión en mercado interno: tras crear el token no hace falta abrir un pool, pero no tienes tokens y debes comprarlos. No hay mecanismos de función y el control del proyecto es prácticamente nulo.
* Emisión en un clic: todos los tokens entran en tu dirección, pero el pool se crea manualmente. El proyecto tiene más control y puede crear tokens con distintas funciones.

Hoy GTokenTool no solo admite [emisión en un clic](https://sol.gtokentool.com/zh-CN/Token/createToken), sino también [emisión en el mercado interno de Pump](https://sol.gtokentool.com/zh-CN/pump/bundle) y [emisión en LetsBonk](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken), con varias herramientas de bundling para operar con más eficiencia.

### 13. ¿Quién tiene la autoridad del token? ¿Cómo cambio sus funciones?

* Algunos tokens tienen autoridad y otros no (por ejemplo, el token estándar). Si el token que creaste tiene autoridad, por defecto la tiene la dirección del monedero que pagó la emisión. Desde nuestra consola o herramienta de gestión de autoridades puedes usar esa autoridad o renunciar a ella.
* [Gestión de tokens en Solana](https://sol.gtokentool.com/), [consola de tokens multicadena de BSC](https://www.gtokentool.com/managetokens).

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-17-34.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-20-46.png" alt=""><figcaption></figcaption></figure>

### 14. ¿Qué monedero necesito para emitir un token?

* **Monedero (software/extensión)**: si usas ordenador, instala Google Chrome y una extensión de monedero. Recomendamos MetaMask y OKX Web3 Wallet. Si usas móvil, recomendamos OKX Wallet, TokenPocket o MetaMask.
* **Activos (tokens)**: la aplicación del monedero genera una dirección y esa dirección debe tener activos para pagar la emisión. Por ejemplo, para emitir en BSC necesitas al menos 0,05 BNB en el monedero.
