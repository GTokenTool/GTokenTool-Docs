---
description: "Vende los tokens seleccionados del monedero por SOL; 1 % de comisión sobre el SOL recibido."
---

# Liquidar todo en Solana

La herramienta de **liquidar todo** de GTokenTool escanea las tenencias del monedero y, tras marcarlas, vende los tokens por SOL. Admite **monedero** (conectado) y **clave privada**, y permite «marcar automáticamente ≥ $» por valor en dólares.

Comisión: **1 %** del SOL recibido en cada venta, transferido con la operación; **si el cambio falla, no se cobra**. El SOL nativo se queda en el monedero; admite SPL y Token-2022. La liquidación **no** cierra las cuentas vacías (cada una con unos 0,00204 SOL de alquiler; usa [recuperación de alquiler](rent-withdrawal.md)).

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) o la clave del monedero a liquidar.
2. SOL suficiente para la red y la comisión.
3. Confirma que los tokens a vender tienen liquidez; sin ella el cambio puede fallar.
4. Elige **Solana Mainnet**. La captura puede mostrar «Connect»; conecta y elige la principal.

## Pasos

### 1. Abre la página y elige el origen

Abre [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

Por defecto, «monedero»: conecta y pulsa «Refrescar lista».

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Origen"><figcaption><p>Origen: monedero / clave privada</p></figcaption></figure>

Si usas «clave privada», impórtala según la página (no en entornos no confiables).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Clave"><figcaption><p>Modo clave: importa y refresca</p></figcaption></figure>

### 2. Marca los tokens a vender

La lista muestra símbolo, dirección, valor y saldo. Marca a mano o pon «marcar automáticamente ≥ $» y pulsa «Marcar» (el ejemplo suele ser 1; ajústalo). La página resume seleccionados, valor y total del monedero.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Lista"><figcaption><p>Lista, umbral automático y resumen</p></figcaption></figure>

{% hint style="warning" %}
Liquidar es vender; hay slippage y posibilidad de fallo. Revisa la lista antes de enviar; con importes grandes, prueba primero con poco.
{% endhint %}

### 3. Confirma y firma

Revisa la línea de coste (**coste: 1 %**) y envía; confirma en el monedero. Un cambio fallido no cobra comisión de plataforma, pero puede haber gastado red.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Enviar"><figcaption><p>Resumen y coste: firma tras conectar</p></figcaption></figure>

## Resultado y avisos

* Si la página indica éxito y sube el SOL, compruébalo en [Solscan](https://solscan.io).
* La comisión es el 1 % del SOL recibido.
* Las cuentas vacías no se cierran solas; usa la recuperación de alquiler.

## Preguntas frecuentes

### P: ¿Vende todo obligatoriamente?

**R:** No; solo se vende lo marcado. Puedes usar el umbral de valor para marcar en lote.

### P: ¿Por qué dejar algo de SOL?

**R:** Para la red y el 1 % de comisión; un saldo muy bajo puede impedir el envío.

### P: La lista está vacía.

**R:** Pulsa «Refrescar lista». Si sigue vacía, puede que no haya tenencias, el nodo tarde o el token no se pueda operar.

### P: ¿Se cobra si falla?

**R:** Un cambio fallido no cobra comisión de plataforma; el gas de la cadena sí puede generarse.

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
