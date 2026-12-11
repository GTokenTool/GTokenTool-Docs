---
description: "Convierte SOL y WSOL 1:1; la página lo marca como gratis por tiempo limitado y el desempaquetado solo admite el total."
---

# Cambio de WSOL

La herramienta de **cambio de WSOL** de GTokenTool convierte SOL nativo y Wrapped SOL (WSOL) a razón **1 SOL = 1 WSOL**, sin AMM ni slippage. Sirve cuando necesitas WSOL para DeFi, market making u operaciones en lote.

La página marca la comisión como **gratis por tiempo limitado** (sin comisión). La primera vez que envuelves SOL se crea una cuenta WSOL con unos **0,00204 SOL** de alquiler, que se devuelve al desenvolver y cerrar la cuenta. Por el mecanismo, **WSOL → SOL solo se puede cambiar el total**.

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Para envolver, SOL suficiente (cantidad, alquiler y red); para desenvolver, WSOL en el monedero.
3. Elige **Solana Mainnet**. La captura puede mostrar «Connect»; conecta y elige la principal.

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

La dirección por defecto es **SOL → WSOL**.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="WSOL"><figcaption><p>Envolver: SOL arriba, WSOL abajo</p></figcaption></figure>

### 2. Indica la cantidad y confirma

Escribe el importe o usa **25 % / 50 % / 75 % / MAX**. Confirma el 1:1 y firma en el monedero.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="Confirmar"><figcaption><p>1 SOL = 1 WSOL; confirma y firma</p></figcaption></figure>

### 3. Cambia a desenvolver (WSOL → SOL)

Pulsa la flecha central para cambiar a WSOL → SOL. Los botones de porcentaje desaparecen; la página recuerda que solo se puede cambiar el total.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="Desenvolver"><figcaption><p>Cambia a WSOL → SOL (solo total)</p></figcaption></figure>

{% hint style="warning" %}
Desenvolver solo admite el total. Si solo quieres sacar una parte de WSOL, hazlo en otra herramienta o envuelve solo lo necesario.
{% endhint %}

### 4. Confirma el desempaquetado

Confirma y firma. Al desenvolver con éxito y cerrar la cuenta WSOL, se devuelve el alquiler bloqueado.

## Resultado y avisos

* Si el saldo SOL/WSOL cambia como esperas, compruébalo en [Solscan](https://solscan.io).
* Comisión según «gratis por tiempo limitado»; la red se cobra en la cadena.
* El alquiler de unos 0,00204 SOL del primer envolvimiento se devuelve al cerrar la cuenta WSOL (desenvolver el total).

## Preguntas frecuentes

### P: ¿Hay slippage?

**R:** No; es envolver/desenvolver 1:1, sin AMM.

### P: ¿Por qué no se puede desenvolver solo una parte?

**R:** Por el mecanismo de la cuenta WSOL; la página exige el total.

### P: ¿Por qué baja un poco el SOL al envolver?

**R:** Además de la cantidad envuelta, la primera creación de la cuenta WSOL necesita unos 0,00204 SOL de alquiler y la red.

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
