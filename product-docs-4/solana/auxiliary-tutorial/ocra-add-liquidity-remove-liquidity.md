---
description: "Guía de apoyo para crear y retirar liquidez en Orca o en GTokenTool."
---

# Orca: crear y retirar liquidez

Orca es uno de los DEX principales de Solana. Puedes añadir liquidez en la UI oficial de Orca o en [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) de GTokenTool eligiendo **Orca**.

## Antes de empezar

1. Un monedero de Solana; reserva la comisión (**0,08 SOL por pool** en GTokenTool) y las cuentas/red de Orca.
2. Saldo del token objetivo y de la cotización; entiende los parámetros de pool estable/concentrado.

## Pasos

### Recomendado: GTokenTool

1. Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Elige **Orca**.
3. Rellena precio inicial y cantidad → firma. Detalle en [Orca: crear pool](../liquidity-management/orca-create-stable-liquidity.md).

### Interfaz oficial (apoyo)

1. Abre la entrada de liquidez/pools de [https://www.orca.so](https://www.orca.so) (la documentación antigua usa `orca.so/create-pool`) y conecta el monedero. Rellena los datos del token:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. Elige el par y el tipo de pool, e indica cantidad o rango de precio.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. Confirma la transacción y guarda la posición. Puedes verla en liquidez / Portfolio:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. Para retirar, reduce la liquidez o cierra la posición y confirma en el monedero.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## Preguntas frecuentes

### P: ¿Se puede compartir con un pool de Raydium?

**R:** No. Las posiciones de cada DEX son independientes; al retirar hay que elegir la plataforma correcta.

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
