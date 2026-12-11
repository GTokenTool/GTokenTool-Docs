---
description: "Guía de apoyo para crear y retirar liquidez DLMM / DAMM en Meteora o en GTokenTool."
---

# Meteora swap: añadir y retirar liquidez

Meteora ofrece infraestructura de liquidez en Solana (pools dinámicos, DLMM, etc.). Al crear un pool, el token puede ser enrutado por agregadores como Jupiter (depende de sus reglas y de la calidad del pool).

## Antes de empezar

1. Un monedero de Solana con el token objetivo y la cotización (SOL/USDC, etc.).
2. Si quieres que los agregadores lo recojan antes, cumple sus requisitos de liquidez (según la documentación de Jupiter).
3. También puedes usar CreatePool de GTokenTool con **DLMM** o **DAMM V2**.

## Pasos

### Recomendado: GTokenTool

Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), elige **DLMM** o **DAMM V2** y sigue el tutorial correspondiente. Comisión **0,08 SOL por pool**.

### Interfaz oficial (apoyo)

1. Abre la app de Meteora: [https://app.meteora.ag](https://app.meteora.ag) (la entrada por tipo de pool depende de la web). Busca Create Pool / crear pool:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Elige Create Pool y el tipo según el proyecto (pool volátil / estable, etc.; algunas opciones meme pueden bloquear la liquidez para siempre; lee el aviso).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Elige Base (tu token) y Quote (SOL/USDC, etc.) e indica la cantidad inicial para fijar el precio.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. Tras confirmar, entras en la página del pool y puedes usar Deposit / Withdraw / Swap.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### Retirar

En la página oficial del pool elige **Withdraw**, o usa [retirar liquidez](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) de GTokenTool (con DAMM V2 hay que elegir el tipo correcto).

## Preguntas frecuentes

### P: ¿Hacen falta 500 USD de liquidez?

**R:** Ese era un umbral empírico de la documentación antigua para aparecer más fácil en Jupiter, no un requisito en cadena; manda lo que pida Jupiter hoy.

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
