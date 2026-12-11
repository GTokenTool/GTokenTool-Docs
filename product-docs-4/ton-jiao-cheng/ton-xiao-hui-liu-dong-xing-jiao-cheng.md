---
description: Envía los LP tokens a una dirección de quema para destruir esa liquidez para siempre.
---

# Quemar liquidez en TON

La herramienta de quema envía los LP tokens de STON.fi del monedero a una dirección de quema, retirándolos para siempre de la circulación. Después nadie puede canjear esos LP y la liquidez correspondiente queda bloqueada de forma permanente; es una operación **irreversible**.

La comisión de plataforma es de **2 TON por operación de monedero**, más gas; admite conectar el monedero o importar clave privada/frase semilla para firmar en local.

## Antes de empezar

1. El monedero con los LP, o la clave privada/frase semilla que vayas a importar.
2. Confirma que esos LP ya no hace falta recuperarlos; tras quemar no se pueden restaurar.
3. Comisión de 2 TON por operación de monedero, más gas.
4. Prueba primero con una cantidad pequeña de LP y confirma que la operación y los avisos son correctos.

## Pasos

### 1. Abre la página de quema

Abre [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn).

Arriba puedes elegir el modo:

* **Operación con monedero**: usa el conectado y firma en cada paso;
* **Operación con clave privada**: importa clave o frase semilla y firma en local.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="Quemar liquidez"><figcaption><p>Página de quema de liquidez</p></figcaption></figure>

### 2. Encuentra y elige la posición de LP

Conecta o importa el monedero y pulsa «Refrescar»; «Mi liquidez» lista el pool, el saldo de LP y la participación. Revisa el pool y pulsa «Elegir».

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="Posición de LP"><figcaption><p>Recuadro: elige la posición de LP a quemar</p></figcaption></figure>

### 3. Indica la cantidad y confirma lo irreversible

Elige 25 %, 50 %, 75 % o 100 %, o indica una cantidad de LP. La página muestra los LP a quemar, el valor que queda bloqueado y el aviso «La quema envía los LP a una dirección de quema; nadie podrá recuperarlos».

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Cantidad"><figcaption><p>Recuadro: 100 % o una cantidad; debajo, el aviso irreversible</p></figcaption></figure>

### 4. Firma la quema

Revisa el pool, la cantidad de LP y el aviso de pérdida impermanente, pulsa «Quemar LP de N monederos» y confirma en el monedero. Al terminar, compruébalo en el explorador de TON; el saldo de LP baja.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Botón de quemar"><figcaption><p>Recuadro: revisa y pulsa «Quemar LP de 1 monedero»</p></figcaption></figure>

## Resultado y avisos

* Si sale bien, los LP se envían a la dirección de quema y esa liquidez queda para siempre en el pool, sin poder canjearse.
* Comisión de 2 TON por operación más gas; con varios monederos, cada uno firma y se cobra.
* La quema no quema los tokens del pool, solo los LP correspondientes; los activos siguen en el pool, pero el control de esa parte se abandona para siempre.
* La quema es irreversible; antes de firmar, confirma el pool, la cantidad de LP y el impacto en el proyecto.

## Preguntas frecuentes

### P: ¿Quemar LP quema los tokens del pool?

**R:** No. Los tokens siguen en el pool, pero los LP de esa parte se destruyen para siempre, así que esa liquidez ya no se puede canjear.

### P: ¿Se puede recuperar tras quemar?

**R:** No. Los LP van a una dirección de quema y nadie puede recuperarlos; es irreversible.

### P: ¿En qué se diferencia de retirar liquidez?

**R:** Retirar destruye los LP y recupera los dos activos; quemar solo destruye los LP y deja la liquidez bloqueada para siempre en el pool.

### P: ¿Cuánto cuesta quemar?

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
