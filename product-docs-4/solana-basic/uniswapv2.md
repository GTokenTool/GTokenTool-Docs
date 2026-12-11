---
description: "Crear o añadir liquidez en Uniswap V2: configurar cantidades de ambos lados, autorizar y confirmar."
---

# Uniswap V2: añadir / retirar liquidez

Uniswap V2 usa un modelo de automated market maker (AMM): depositas dos tokens en proporción, recibes tokens LP y ganas comisiones. Los tokens con dividendos, impuesto de transferencia y mecanismos similares suelen necesitar un pool V2.

## Preparación

1. Un monedero EVM ([Cómo instalar el monedero MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) y cambia a Ethereum.
2. ETH en el monedero para el gas y los dos tokens que vas a añadir.
3. Dirección del contrato del token y moneda base (ETH o una stablecoin como USDT).
4. Decide las cantidades de ambos lados y el precio inicial.

## Pasos

### 1. Abre la página de añadir liquidez de Uniswap y conecta el monedero

Abre: [https://app.uniswap.org/pool](https://app.uniswap.org/pool)

Pulsa «Pools» y conecta el monedero.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>Abre la página Pools</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Conecta el monedero</p></figcaption></figure>

### 2. Elige el pool V2

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>Elige V2</p></figcaption></figure>

### 3. Crea el pool o añade liquidez V2

Al abrir V2 verás la liquidez añadida; si no hay, aparece «No se encontró liquidez».

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>Crear el par o añadir liquidez V2</p></figcaption></figure>

* **Crear par**: crea un par nuevo; elige esta opción la primera vez.
* **Importar pool**: importa un pool existente.
* **Añadir liquidez V2**: añade liquidez a un pool existente.

### 4. Elige los tokens y fija la proporción

Busca el token por la dirección del contrato y emparéjalo con ETH (u otra moneda base).

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Elige el token por la dirección del contrato</p></figcaption></figure>

Introduce las cantidades de ambos lados. La proporción define el precio inicial.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>Introduce las cantidades de ambos lados</p></figcaption></figure>

### 5. Autoriza y confirma

Pulsa «Approve» y confirma la autorización en el monedero; después pulsa «Supply» y confirma la operación. Cuando terminen los dos pasos, los tokens LP entran en tu monedero.

## Resultado y avisos

* Al añadir el pool recibes token LP y ganas comisiones de ese par según tu parte.
* La primera vez que añades un token hay que autorizar; las siguientes operaciones con el mismo token no suelen requerirlo.
* Al retirar, recuperas los dos tokens según la proporción actual; las cantidades pueden diferir de las depositadas y puede haber pérdida impermanente.
* Si el pool no existe, la primera operación crea el par; revisa la proporción y el precio inicial antes de enviar.
* Cada paso requiere gas; revisa el importe y la dirección del contrato en el monedero antes de confirmar.

## Preguntas frecuentes

### P: ¿Qué es un pool de liquidez?

**R:** Dos tokens bloqueados en un contrato inteligente; los traders los usan para comprar y vender, y los proveedores de liquidez ganan comisiones según su parte.

### P: ¿Cuál es la diferencia entre Uniswap V2 y V3?

**R:** V2 usa todo el rango de precios y admite cualquier token estándar; V3 usa liquidez concentrada y solo sirve para tokens estándar; los tokens con mecanismos deben ir a V2.

### P: ¿Cómo cambian mis activos tras añadir liquidez?

**R:** Los dos tokens entran en el pool y recibes token LP. El valor cambia con el precio; al retirar recuperas ambos activos según la proporción y puede haber pérdida impermanente.

### P: ¿Cómo se calcula la liquidez del pool?

**R:** V2 usa `x × y = k`. El producto de las reservas se mantiene constante; las operaciones cambian la proporción y el precio.

### P: ¿Puedo salir cuando quiera?

**R:** Sí. La retirada no cobra tarifa de plataforma, solo gas; recuperas los dos tokens según la proporción actual.

## Conecta con GTokenTool

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para las últimas novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación de GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriales en vídeo**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de riesgo y exención de responsabilidad**
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. El precio de los activos virtuales es muy volátil y operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**
