---
description: "Guía de apoyo para añadir y retirar liquidez en las interfaces estándar/CPMM de Raydium y comparación con CreatePool."
---

# Raydium V3: añadir y retirar liquidez

En la documentación de la comunidad, «Raydium V3» suele referirse a la ruta de **pool estándar que no exige crear OpenBook y cuesta menos (CPMM, etc.)**. Los botones exactos dependen de la UI actual de Raydium; en GTokenTool corresponde a las opciones **CPMM** (y CLMM) de CreatePool.

## Videotutorial

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Antes de empezar

1. Un monedero de Solana; prepara los permisos de congelación/acuñación según Raydium (normalmente hay que renunciar a congelación).
2. Reserva la comisión de creación (el CPMM oficial suele rondar **0,2 SOL**) y la red; GTokenTool cobra además **0,08 SOL por pool**.
3. Ten en cuenta que algunas herramientas de sniping/paneles de terceros no soportan bien CPMM/CLMM.

## Pasos

### Recomendado: GTokenTool

1. Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Elige **CPMM** (producto constante) o **CLMM**.
3. Indica el par y las cantidades/precio → firma. Detalle en [Raydium CPMM](../liquidity-management/raydium-cpmm-create-liquidity.md) y [CLMM](../liquidity-management/raydium-clmm-create-liquidity.md).

### Añadir en la interfaz oficial (apoyo)

1. Abre [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (o la entrada de liquidez de la web), conecta el monedero. Arriba a la derecha puedes cambiar el idioma:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Elige crear → AMM estándar / CPMM (para liquidez concentrada, CLMM, más complejo).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Indica cantidad de token, de cotización, hora de apertura y precio inicial → inicializa y confirma.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Raydium suele mostrar la hora de apertura en UTC y en la hora local:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Guarda la información del pool que aparece al terminar.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Retirar

* Oficial: en Portfolio / Mis posiciones, busca el pool estándar y retira por porcentaje.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* O usa [retirar liquidez](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) de GTokenTool.

Si fijaste una apertura futura, puede que no veas la posición antes.

## Preguntas frecuentes

### P: ¿Ventajas de V3/CPMM frente al V2 antiguo?

**R:** Normalmente no hay que crear Market ID, cuesta menos y soporta mejor Token-2022. La desventaja es que algunas herramientas antiguas no están adaptadas.

### P: ¿No he renunciado a la congelación?

**R:** Ve a [gestión de tokens](https://sol.gtokentool.com/zh-CN/Token/management), renuncia y reintenta; si sigue fallando, limpia la caché o cambia de red.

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
