---
description: Retira liquidez de un pool de STON.fi y recupera los dos activos según tu parte de LP.
---

# Retirar liquidez en TON

La herramienta de retirada sirve para sacar liquidez de un pool de STON.fi: elige la posición de LP que tiene el monedero, fija el porcentaje y, al confirmar, el pool devuelve el token base y el de cotización según tu parte de LP. Admite un monedero o varios importados.

La comisión de plataforma es de **2 TON por operación de monedero**, más gas.

## Antes de empezar

1. El monedero con los LP, o la clave privada/frase semilla que vayas a importar.
2. Confirma el pool y la cantidad de LP; los LP se ven en la lista de tokens o en STON.fi.
3. Comisión de 2 TON por operación de monedero, más gas.
4. La retirada devuelve los dos activos según el estado del pool al ejecutarse; la cantidad real puede diferir un poco de la vista previa.

## Pasos

### 1. Abre la página de retirada

Abre [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove).

Arriba puedes elegir el modo:

* **Operación con monedero**: usa el conectado y firma en cada paso;
* **Operación con clave privada**: importa clave o frase semilla y firma en local, útil para varios monederos.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="Retirar liquidez"><figcaption><p>Página de retirada de liquidez</p></figcaption></figure>

### 2. Encuentra y elige la posición de LP

Conecta o importa el monedero y pulsa «Refrescar»; en «Mi liquidez» aparece el pool, el saldo de LP, la participación y la valoración. Revisa el pool y pulsa «Elegir».

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="Posición de LP"><figcaption><p>Recuadro: elige la posición de LP a retirar</p></figcaption></figure>

### 3. Fija el porcentaje

Puedes elegir **25 %, 50 %, 75 % o 100 %** o indicar una cantidad de LP personalizada. La página muestra los tokens base y de cotización estimados.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Porcentaje"><figcaption><p>Recuadro: 100 % o una cantidad personalizada</p></figcaption></figure>

### 4. Firma y revisa

Pulsa «Retirar de N monederos» y confirma en el monedero. Al terminar, revisa los saldos de ambos tokens y comprueba la transacción en el explorador de TON.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Botón de retirada"><figcaption><p>Recuadro: revisa y pulsa «Retirar de 1 monedero»</p></figcaption></figure>

## Resultado y avisos

* Tras confirmar, los LP se destruyen y el pool devuelve los dos activos según las reservas actuales y tu parte, y la retirada queda hecha.
* Comisión de 2 TON por operación más gas; con varios monederos, cada uno firma y se cobra.
* La cantidad real la determina el estado del pool al ejecutarse e incluye pérdida impermanente; la vista previa es una estimación.
* La retirada no se puede deshacer; revisa pool, LP y porcentaje antes de firmar.

## Preguntas frecuentes

### P: ¿Devuelve los dos tokens?

**R:** Sí. Al destruir los LP, el pool devuelve el token base y el de cotización según las reservas y tu parte; la cantidad real depende de la ejecución.

### P: ¿Hay riesgo de precio adicional?

**R:** Sí. La proporción del pool cambia con las operaciones y la retirada liquida a la proporción del momento, con posible pérdida impermanente; la vista previa es una estimación.

### P: ¿Cómo se retira desde varios monederos?

**R:** Pasa a «Operación con clave privada», importa las claves o frases semilla, elige el porcentaje y firma uno a uno; cada monedero paga su comisión.

### P: ¿Cuánto cuesta retirar?

**R:** 2 TON de comisión por operación de monedero, más gas; manda la confirmación.

## Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
