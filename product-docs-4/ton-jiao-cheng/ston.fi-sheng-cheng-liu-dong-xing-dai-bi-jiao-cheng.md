---
description: Pasos completos para añadir liquidez a un token de TON en STON.fi y generar LP tokens.
---

# Generar LP tokens en STON.fi

STON.fi es uno de los principales DEX AMM de TON; permite crear pools, añadir y retirar liquidez con TON y cualquier Jetton. Al añadir liquidez recibes LP tokens que representan tu parte del pool; las comisiones del trading se reflejan en su valor.

Este tutorial sigue el orden «conectar monedero → elegir token → indicar cantidad → confirmar» para explicar el flujo completo de añadir liquidez y generar LP tokens en STON.fi.

## Antes de empezar

1. Monedero de TON: Tonkeeper ([tutorial](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), OpenMask o MyTonWallet.
2. TON de la red principal para el gas; se recomiendan al menos 5–10 TON.
3. El par al que vas a aportar liquidez, con ambos lados de valor similar.
4. Confirma el contrato y las cantidades; crear el pool con gas suele costar unos 1,7 TON adicionales, así que hacen falta al menos 2,7 TON para enviar.
5. Seguridad: descarga el monedero de fuentes oficiales, prueba con importes pequeños y guarda la frase semilla sin conexión.

## Pasos

### 1. Conecta el monedero

Abre la web de STON.fi: [https://app.ston.fi/pools](https://app.ston.fi/pools) y pulsa `Connect Wallet` arriba a la derecha.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

Aparece una lista de monederos; elige Tonkeeper y confirma en la extensión.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. Genera liquidez

Pulsa `Add liquidity` y elige el token al que vas a aportar.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

Indica el contrato del token y la cantidad que vas a añadir.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. Confirma la transacción

Revisa y pulsa `Confirm`; se abre el monedero y confirmas.

## Resultado y avisos

* Si tras confirmar ves los LP tokens en la página del pool, la liquidez se ha añadido.
* Crear el pool con gas suele costar unos 1,7 TON adicionales; hacen falta al menos 2,7 TON para enviar.
* El valor de los LP cambia con la proporción del pool; es normal en un AMM e incluye pérdida impermanente. Las comisiones se reflejan en el valor del LP y STON.fi no las muestra por separado.
* Si prefieres no operar en STON.fi, el sitio TON de GTokenTool también ofrece herramientas de liquidez con 2 TON de comisión por operación, más gas: [Crear liquidez](https://ton.gtokentool.com/fluidity/create) · [Añadir liquidez](https://ton.gtokentool.com/fluidity/add) · [Retirar liquidez](https://ton.gtokentool.com/fluidity/remove) · [Quemar liquidez](https://ton.gtokentool.com/fluidity/burn)

## Preguntas frecuentes

### P: No aparece el logo del token en STON.

**R:** Hay que solicitarlo en STON y tener más de 10.000 USD de liquidez en el pool para entrar en la lista por defecto y obtener logo. Formulario: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### P: Al crear liquidez me dice que el saldo no basta.

**R:** Crear el pool en STON, con gas, cuesta unos 1,7 TON adicionales; hacen falta al menos 2,7 TON para enviar.

### P: ¿Se paga comisión al operar en STON?

**R:** Cada operación cuesta un 0,3 %: 0,2 % va al pool y a los proveedores de liquidez y 0,1 % al protocolo STON.fi.

### P: ¿Por qué cambia el valor de mis LP?

**R:** Es normal en un AMM: el valor cambia con la proporción del pool e incluye pérdida impermanente.

### P: ¿Por qué no veo ingresos tras añadir liquidez?

**R:** Los ingresos se reflejan en el valor del LP; STON.fi no muestra las comisiones por separado.

### P: ¿Cuál es la liquidez mínima?

**R:** En teoría no hay mínimo, pero con gas alto no es rentable; se recomienda al menos 10 TON de valor.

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
