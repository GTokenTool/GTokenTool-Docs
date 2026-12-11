---
description: "Desde abrir la página de creación hasta desplegar con éxito: conectar el monedero, rellenar parámetros y confirmar tarifas"
---

# Práctica de emisión

Desde abrir la página de creación hasta desplegar con éxito: conectar el monedero, rellenar parámetros y confirmar tarifas. Para los pasos detallados, consulta el tutorial de cada función.

## Tutoriales relacionados

- [Token estándar](../chuang-jian-dai-bi/standard-token.md)
- [Comparativa de tipos de token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Tarifas de servicio](../fu-wu-fei-yong.md)

Esta sección repasa el flujo técnico de la emisión, desde elegir la cadena hasta desplegar el token, en lenguaje sencillo. Las preguntas clave son:

### 1. Parámetros básicos

* **Nombre completo**: el nombre del token, por ejemplo Bitcoin. Puede ser en español, inglés o una combinación.
* **Símbolo**: la abreviatura del token, por ejemplo BTC o ETH. Puede ser en español, inglés o una combinación.
* **Suministro total**: el número máximo de tokens. Se recomienda moverse entre 1.000 y 10.000 millones. (La cantidad se emite de una vez; no se puede repartir ni minar.)
* **Decimales**: la unidad mínima divisible del token. Deja el valor por defecto.
* **Logo**: algunas cadenas permiten subir logo, como Solana; otras no, como BSC. Aunque lo subas, no garantiza que se muestre.

### 2. Funciones avanzadas

* **Emisión adicional**: se pueden acuñar más tokens en cualquier momento, sin límite de suministro.
* **Lista negra**: cuando una dirección entra en la lista negra, no puede enviar ni vender el token.
* **Lista blanca**: cuando una dirección entra en la lista blanca, obtiene exenciones, por ejemplo de impuestos o de límites de tenencia.
* **Comisión de quema**: una parte de cada transacción se envía a la dirección black hole, creando un efecto deflacionario.
* **Comisión de marketing**: una parte de cada transacción se transfiere automáticamente al monedero de marketing para las acciones promocionales del proyecto.
* **Comisión de recompra de liquidez**: una parte de cada transacción se añade automáticamente al pool para que siempre haya liquidez.
* **Comisión de dividendos para tenedores**: una parte de cada transacción se usa para comprar el token de dividendos y repartirlo entre los tenedores.
* **Comisión de dividendos LP**: una parte de cada transacción se usa para comprar el token de dividendos y repartirlo entre los tenedores de LP.
* **Tenencia máxima**: la cantidad máxima de tokens que puede tener una dirección, para evitar que una «ballena» controle el mercado.
* **Recompensas por referidos**: los usuarios pueden vincular una relación de referidor y referido mediante airdrops; cuando el referido opera, el referidor recibe una comisión. Las recompensas por referidos solo se pueden añadir hasta 3 niveles; el impuesto de referidos se expresa en %.
* **Activar trading manual**: tras crear el pool, hay que activar manualmente esta función para que el token se pueda operar; si no, no habrá trading.
* **Añadir tenedores**: al operar, se envían tokens en la unidad mínima a direcciones aleatorias para aumentar el número de tenedores; máximo 10.
* **Antibots**: al activar el trading, las direcciones que compran en muy poco tiempo pueden marcarse como «bots» y bloquearse para evitar ataques.
* **Token estándar**: sin funciones, impuestos ni autoridades; un token puro y con análisis de riesgo todo en verde.
* **Dividendos para tenedores**: basta con mantener el token para recibir dividendos en otro token (por ejemplo USDT o BNB).
* **Token de marketing con recompra**: permite configurar impuestos que añaden liquidez automáticamente para que el pool nunca se seque. También se puede configurar un impuesto de marketing para generar ingresos extra al proyecto.
* **Token con dividendos LP**: las direcciones que añaden liquidez y se convierten en LP reciben recompensas extra en tokens (normalmente USDT o BNB).
* **Token de interés compuesto para tenedores**: basta con mantener el token para que el saldo crezca automáticamente por interés compuesto (los dividendos anteriores vienen de las transacciones; el interés compuesto viene de la emisión de nuevos tokens).
* **Dividendos NFT + dividendos LP**: token que se reparte como dividendo (debe existir un pool para el par elegido o un token igual al del pool base; un pool de U reparte U y un pool de BNB reparte WBNB).
* **Dividendos black hole**: los usuarios que envían tokens a la dirección black hole para quemarlos obtienen derecho a dividendos.
* **Protocolo 314**: contrato de token que permite operar sin pasar por un Swap.
* **Rune**: el usuario envía BNB o ETH a la dirección de preventa para acuñar y recibir tokens (una forma de recaudar fondos al inicio del proyecto).
* **Quema del pool base**: una parte de los tokens del pool se quema periódicamente; si el token par (por ejemplo USDT o BNB) no cambia, el precio sube automáticamente.
* **LP mining**: los usuarios que añaden liquidez y se convierten en LP reciben recompensas de mining.

### 3. Diferencias entre cadenas

* **Cadenas EVM (BSC, ETH, Base, X Layer, etc.)**
  * Ventajas: funciones más completas, ideales para lógica de contrato compleja.
  * Desventajas: mayor coste y complejidad operativa.
  * Regla especial: normalmente no admiten mostrar logo directamente.
* **Solana**
  * Ventajas: mucha popularidad; permite logo; admite tokens con precio estable.
  * Desventajas: funciones sencillas: solo token estándar, token con impuesto (Token-2022) y dividendos para tenedores.
  * Regla especial: tiene lista negra, emisión adicional y actualización de datos del token.
* **Sui**
  * Ventajas: permite logo; admite tokens con precio estable.
  * Desventajas: solo un tipo de token y no se pueden configurar impuestos.
  * Regla especial: tiene lista negra, emisión adicional y actualización de datos del token.
* **TRON**
  * Ventajas: permite configurar y cambiar logo, descripción, etc.
  * Desventajas: emisión cara; funciones limitadas: hoy solo token estándar y token con impuesto puro.
  * Regla especial: los nombres que son URL, tokens imitación o en chino se bloquean con más facilidad.
* **TON**
  * Ventajas: admite logo.
  * Desventajas: funciones limitadas; solo un tipo de token.
  * Regla especial: permite emisión adicional y actualizar los datos del token.
