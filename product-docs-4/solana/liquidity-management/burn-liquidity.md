---
description: "Quema los LP o NFT de posición de pools Raydium / PumpSwap / Meteora y renuncia para siempre a retirar; 0,01 SOL."
---

# Quemar liquidez en Solana

La herramienta de **quema de liquidez** de GTokenTool destruye los LP o el NFT de posición en los pools compatibles y elimina para siempre el derecho a retirar esa liquidez. Las reservas siguen en el pool para operar, pero la parte quemada ya no se puede retirar.

La comisión es de **0,01 SOL** (página: `coste 0,01 SOL`), más la red.

Pools compatibles: **Raydium AMM V4, CPMM, CLMM, PumpSwap y Meteora DAMM V2**.

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) con los LP/posición a quemar.
2. Reserva **0,01 SOL** de comisión más la red.
3. Conoce el **tipo de pool** y la **moneda de cotización** (SOL / USDT / USDC) usados al crear.
4. Confirma que quieres renunciar para siempre a retirar; es irreversible.

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

Confirma el idioma y **Solana Mainnet** y pulsa «Connect».

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Quemar"><figcaption><p>Quemar liquidez (sin conectar / 0,01 SOL)</p></figcaption></figure>

### 2. Indica el token, la moneda de cotización y el tipo de pool

* **Contrato del token** (también admite LP o dirección de pool; la página lo reconoce).
* **Moneda de cotización**: **SOL / USDT / USDC**.
* **Tipo de pool**: **V4 / CP / CL / PS / D2** (debe coincidir con el usado al crear).

### 3. Revisa la posición

Si coincide, se muestran el ID del pool, los datos del LP y tu saldo. Si dice que no hay posición, revisa el tipo y la moneda.

### 4. Indica la cantidad y confirma

* AMM V4 / CPMM / PumpSwap: cantidad de LP no superior al saldo, o atajos **25 % / 50 % / 75 % / 100 %**.
* CLMM / DAMM V2: la posición es un NFT y se quema **entera**; no hay campo parcial.

Confirma el coste **0,01 SOL**, envía y firma.

{% hint style="danger" %}
Quemar es irreversible: al destruir el LP o enviar el NFT a una dirección de quema, esa liquidez no se puede recuperar ni genera más comisiones.
{% endhint %}

## Resultado y avisos

* Quemar no es retirar: las reservas siguen en el pool y la curva de precio no cambia; lo que desaparece es tu derecho de LP.
* Si solo quieres recuperar los tokens, usa [retirar liquidez](remove-liquidity.md), no quemar.

## Preguntas frecuentes

### P: ¿Diferencia entre quemar y retirar?

**R:** Retirar devuelve SOL/tokens al monedero; quemar destruye el derecho de LP sin devolver el principal, y sirve para demostrar que la liquidez «no se puede retirar».

### P: ¿Se puede quemar solo una parte?

**R:** En pools con LP sustituible sí; CLMM / DAMM V2 solo la posición entera.

### P: ¿Cuánto cuesta?

**R:** **0,01 SOL** de comisión por operación más red.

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
