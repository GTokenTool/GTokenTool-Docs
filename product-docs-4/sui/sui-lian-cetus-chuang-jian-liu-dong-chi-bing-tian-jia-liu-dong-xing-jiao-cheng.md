---
description: "Crear un pool en Cetus (Sui): creación de un pool CLMM con liquidez inicial."
---

# Crear un pool en Cetus y añadir liquidez (Sui)

Cetus es uno de los mayores exchanges descentralizados (DEX) del ecosistema Sui. Usa un mecanismo similar a Uniswap V3, con el protocolo CLMM (market maker de liquidez concentrada) como núcleo. Este artículo muestra el flujo completo de crear un pool en Cetus e inyectar la liquidez inicial.

Atención: Cetus no puede crear pools AMM, solo pools CLMM.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Sui Wallet instalado y con copia de seguridad: [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. SUI suficiente en el monedero para el gas.
3. Los dos tokens del par, con saldo suficiente para la liquidez inicial.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Pasos

### 1. Conecta el monedero

Abre la web de Cetus: [https://app.cetus.zone/](https://app.cetus.zone/) y pulsa «Conectar monedero» arriba a la derecha.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Elige la app de monedero que uses:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

Tras conectar, la dirección aparece arriba a la derecha. Pulsa **Earn** → **Pools** arriba a la izquierda o abre [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Entra en la página de creación de pool

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. Elige el par

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

Para editar el par, pulsa el token que quieras cambiar y elige otro; puedes pegar la dirección para buscarlo. En el ejemplo, SUI y GToken (token propio).

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

Cuando esté listo, pulsa continue:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Indica el depósito y mete los tokens al pool

Indica el importe del depósito; esa parte de tokens entra en el pool al crear:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Pulsa crear:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Revisa los datos del pool y pulsa el botón:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

Se abre la confirmación del monedero:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

Al confirmar, el pool se crea con la liquidez añadida:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Busca el pool nuevo

Vuelve a la primera página, indica la dirección del token y pulsa «Todos los pools». El frontend de Cetus suele tardar unos 3 minutos en mostrar el nuevo pool:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Ya puedes ver los datos del pool recién creado:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Resultado y avisos

* Al confirmar, el pool se crea y la liquidez se inyecta en la confirmación.
* Cetus solo crea pools CLMM; para AMM, usa otra plataforma.
* El pool nuevo puede tardar unos 3 minutos en aparecer en el frontend; es normal.
* El flujo se hace en la plataforma de terceros Cetus; gas y reglas de creación mandan según la página de Cetus.

## Preguntas frecuentes

### P: ¿Por qué no puedo crear un pool AMM?

**R:** Cetus solo admite pools CLMM de liquidez concentrada, no AMM tradicional; usa una plataforma que admita AMM.

### P: No veo el pool tras crearlo.

**R:** El frontend de Cetus tarda unos 3 minutos; espera y vuelve a buscar por la dirección del token.

### P: ¿El depósito entra en el pool de inmediato?

**R:** Sí. Al confirmar la creación, los tokens indicados se depositan en el pool.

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
