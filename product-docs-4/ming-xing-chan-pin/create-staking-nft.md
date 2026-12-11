---
description: "Crea un pool de staking de NFT: los usuarios depositan NFT de una colección y ganan recompensas por segundo, con bloqueo opcional y comisión por referidos."
---

# Crear staking de NFT

El staking de NFT consiste en meter NFT en un pool que genera de forma continua tokens de recompensa con el tiempo. Un usuario puede depositar varios NFT a la vez, las recompensas se acumulan por segundo y se reclaman cuando quiera, y al retirar recupera los mismos NFT.

El proceso es casi idéntico al de [Crear staking mining](create-mining.md); la diferencia es que lo depositado pasa de un ERC-20 a una colección NFT.

## Antes de empezar

1. Un monedero EVM ([cómo instalar MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) con moneda nativa para la comisión de despliegue y el gas.
2. La **dirección del contrato NFT** que se va a aceptar. El pool solo admite NFT de esa colección, y el usuario debe aprobar el NFT antes de hacer staking.
3. **Token de recompensa**: el que ganan los usuarios, pagado por el monedero creador. Prepara «recompensa diaria × días» de tokens.
4. Decide si fijas periodo de bloqueo y comisión por referidos.

## Pasos

### 1. Conecta el monedero y elige la red

Abre [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56), conecta el monedero y elige la red.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>Rellena los parámetros del staking de NFT</p></figcaption></figure>

### 2. Rellena los parámetros del mining

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>Indica el contrato NFT, el token de recompensa y la recompensa diaria</p></figcaption></figure>

* **Inicio**: hasta esa fecha no empieza a generar intereses.
* **Duración del mining (días)**: cuántos días funciona el pool.
* **Dirección del contrato NFT**: solo acepta NFT de esta colección.
* **Token de recompensa**: la dirección del token que ganan los usuarios.
* **Dirección del propietario**: administrador del pool, puede cambiar los datos del proyecto y el bloqueo; por defecto el monedero actual.
* **Recompensa diaria**: cuántos tokens se reparten al día; admite decimales.

### 3. Límites opcionales

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Configura el bloqueo y los límites por dirección</p></figcaption></figure>

Al activar los interruptores correspondientes puedes fijar:

* **Staking máximo / mínimo**: limita la cantidad por dirección.
* **Comisión por referidos (%)**: el referidor se lleva una parte de los ingresos de mining de su referido.
* **Periodo de bloqueo (días)**: tras el staking hay que esperar estos días para retirar; 0 significa sin bloqueo.

La página calcula en tiempo real el total de recompensas; antes de enviar, comprueba el saldo del token de recompensa.

### 4. Revisa las comisiones y crea

Revisa los parámetros y pulsa «Confirmar creación del staking NFT»; completa en el monedero la aprobación del token de recompensa y paga la comisión y el gas. Si todo va bien, el pool aparece de inmediato en la [lista de staking de NFT](https://www.gtokentool.com/miningListnft).

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Revisa las comisiones y confirma la creación</p></figcaption></figure>

## Resultado y avisos

* Los usuarios encuentran el pool en la [lista de staking de NFT](https://www.gtokentool.com/miningListnft) y, al entrar, pueden depositar varios NFT a la vez, retirar y reclamar recompensas.
* La página del pool muestra participantes, staking total, fechas, total emitido, bloqueo, la colección NFT aceptada y el token de recompensa.
* El propietario, en [Gestión del pool](https://www.gtokentool.com/mining/info?chainId=56), puede cambiar nombre, descripción, redes y bloqueo; la recompensa, la duración y los límites no se pueden cambiar tras crear.
* Durante el staking los NFT los guarda el pool y al retirar se devuelven los mismos tokenId.

## Preguntas frecuentes

### P: ¿Qué NFT se pueden depositar?

**R:** Solo los de la colección indicada al desplegar el pool. La página muestra la dirección de la colección; compruébala antes de hacer staking.

### P: ¿Cuántos NFT se pueden depositar a la vez?

**R:** Puedes seleccionar varios; el máximo depende de cuántos NFT de esa colección tengas. Cada dirección sigue sujeta a los límites máximo/mínimo.

### P: ¿Vuelven los mismos NFT?

**R:** Sí. Durante el staking los guarda el contrato del pool y al retirar se devuelven los mismos tokenId.

### P: ¿Se puede retirar durante el bloqueo?

**R:** No. El bloqueo se cuenta desde el último staking y hay que esperar a que termine; durante el bloqueo sí se pueden reclamar las recompensas generadas.

### P: ¿Qué pasa si se agota el fondo de recompensas?

**R:** Se puede seguir haciendo staking, pero no se generan ingresos nuevos hasta que el proyecto reponga el token de recompensa.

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
