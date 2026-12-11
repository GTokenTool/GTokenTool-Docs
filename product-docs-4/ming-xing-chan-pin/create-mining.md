---
description: "Crea un pool de staking mining: recompensa diaria, duración, periodo de bloqueo y comisión por referidos; los usuarios ganan por segundo según su staking."
---

# Crear staking mining

El staking mining consiste en poner tokens en un pool que genera de forma continua otro token con el tiempo. Cuanto más y durante más tiempo se hace staking, más recompensas se acumulan; las recompensas se calculan por segundo, se pueden reclamar en cualquier momento y al retirar se recuperan los tokens originales.

La herramienta de GTokenTool despliega el pool con un clic: indicas el inicio, la duración, la recompensa diaria y el periodo de bloqueo. Después los usuarios pueden hacer staking, retirar y reclamar en la página del pool, y el proyecto puede completar los datos o cambiar el bloqueo en la página de gestión.

## Antes de empezar

1. Un monedero EVM ([cómo instalar MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) con moneda nativa para la comisión de despliegue y el gas.
2. Decide los dos tokens:
   * **Token de staking**: el que depositan los usuarios.
   * **Token de recompensa**: el que ganan los usuarios, pagado por el monedero creador.
3. Prepara el token de recompensa completo: **recompensa total = recompensa diaria × días de mining**. Al desplegar se aprueba al pool que se va a crear y el pool lo toma del monedero creador.
4. Decide si fijas staking mínimo/máximo por dirección, comisión por referidos y periodo de bloqueo.

## Pasos

### 1. Conecta el monedero y elige la red

Abre [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56), conecta el monedero y elige la red. La comisión de despliegue se muestra según la red.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Rellena los parámetros del mining</p></figcaption></figure>

### 2. Rellena los parámetros del mining

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Indica token de staking, token de recompensa y recompensa diaria</p></figcaption></figure>

* **Inicio**: hasta esa fecha no empieza a generar intereses; puede ser futura.
* **Duración del mining (días)**: cuántos días funciona el pool.
* **Token de staking**: la dirección ERC-20 que depositan los usuarios.
* **Token de recompensa**: la dirección del token que ganan; la página lee nombre y decimales.
* **Dirección del propietario**: administrador del pool, puede cambiar los datos del proyecto y el bloqueo; por defecto es el monedero actual.
* **Recompensa diaria**: cuántos tokens de recompensa se reparten al día; admite decimales.

### 3. Límites opcionales

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Configura el bloqueo y los límites por dirección</p></figcaption></figure>

* **Staking máximo**: cuánto puede depositar como máximo cada dirección.
* **Staking mínimo**: cuánto debe depositar como mínimo cada dirección.
* **Comisión por referidos (%)**: el referidor se lleva una parte de los ingresos de mining de su referido.
* **Periodo de bloqueo (días)**: tras el staking hay que esperar estos días para retirar; 0 significa sin bloqueo.

La página calcula en tiempo real el «Total de recompensas»; antes de enviar, comprueba que coincide con el saldo del token de recompensa en el monedero.

### 4. Revisa las comisiones y crea

Al pie aparece la comisión de despliegue. Revisa los parámetros y pulsa «Confirmar creación del staking mining»; completa en el monedero la aprobación del token de recompensa y paga la comisión y el gas. Si la aprobación ya es suficiente, se omite y se despliega directamente.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Revisa la comisión y crea el pool</p></figcaption></figure>

## Resultado y avisos

* El pool aparece en la [lista de staking mining](https://www.gtokentool.com/miningList); los usuarios pueden buscarlo por el token de staking y entrar.
* La página del pool muestra participantes, staking total, fechas, total emitido, bloqueo y los tokens de staking/recompensa. Ahí se hace staking, se retira y se reclaman recompensas.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>Datos en cadena que muestra la página del pool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>El usuario hace staking y reclama recompensas</p></figcaption></figure>

* El propietario, en [Gestión del pool](https://www.gtokentool.com/mining/info?chainId=56), puede:
  * Cambiar nombre, descripción, web, Telegram, Twitter y YouTube del proyecto; la página de staking los muestra;
  * Cambiar el periodo de bloqueo; el nuevo plazo se cuenta desde el último staking del usuario;
  * Ver el staking, el saldo de recompensas y otros datos en cadena.
* Aparte de los datos del proyecto y el bloqueo, la recompensa, la duración y los límites no se pueden cambiar tras crear.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>Página de gestión del pool</p></figcaption></figure>

## Preguntas frecuentes

### P: ¿Cómo se calculan las recompensas?

**R:** Por segundo. La recompensa diaria del pool es fija y cada usuario recibe en proporción a su staking sobre el total; el importe pendiente que muestra la página es una instantánea en cadena y se puede reclamar cuando quieras.

### P: ¿Se llevan los tokens que depositan los usuarios?

**R:** No. Durante el staking los guarda el contrato del pool y al retirar vuelven al usuario. El creador debe preparar el token de recompensa, no el de staking.

### P: ¿Se puede retirar durante el bloqueo?

**R:** No. El bloqueo se cuenta desde el último staking y hay que esperar a que termine para retirar; durante el bloqueo sí se pueden reclamar las recompensas generadas.

### P: ¿Se pueden cambiar la recompensa diaria o la duración?

**R:** No. Esos dos parámetros están en el contrato. El propietario puede cambiar los datos del proyecto y el bloqueo; para el resto hay que crear otro pool.

### P: ¿Qué pasa si se agota el fondo de recompensas?

**R:** El pool sigue aceptando staking, pero deja de generar recompensas nuevas hasta que el proyecto reponga el token de recompensa.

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
