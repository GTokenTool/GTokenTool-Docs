---
description: "En el modo «importar varios monederos» de la recuperación de alquiler, cierra cuentas en lote; 5 % de comisión."
---

# Recuperar alquiler en lote en Solana

La recuperación en lote y la de «monedero actual» son **la misma herramienta** en pestañas distintas. La entrada en lote redirige a:

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery` también redirige ahí.)

En este modo puedes importar varias claves, escanear y cerrar cuentas inactivas de una vez. La comisión sigue siendo el **5 %** de lo recuperado. La página indica: cada dirección necesita unos **0,00001 GAS** y más de **0,001 SOL** para recuperar; **se recomienda un monedero pagador**. **USDC no se recupera.**

## Videotutorial

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) para conectar y, opcionalmente, pagar el gas.
2. Las claves de los monederos a recuperar (una por línea) o un archivo.
3. Un monedero pagador o SOL suficiente en cada monedero (mejor pagador).
4. Elige **Solana Mainnet**. La captura puede no estar conectada; elige la principal.

## Pasos

### 1. Abre el modo lote

Abre [https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

Confirma que estás en la pestaña «importar varios monederos»; el título sigue siendo «Cerrar cuentas - recuperar Solana» y el subtítulo habla de cerrar cuentas inactivas y recuperar alquiler.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Lote"><figcaption><p>Importar varios: comisión, importar y cerrar cuentas</p></figcaption></figure>

También puedes cambiar de pestaña desde [Recuperar alquiler](rent-withdrawal.md).

### 2. Importa los monederos

Pulsa «Importar monedero» y elige «Asistente local» o «Importación manual». En manual, pega claves por línea o sube un archivo; se deduplican; puedes marcar «guardar también en el asistente local».

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Importar"><figcaption><p>Importar monederos (una clave por línea)</p></figcaption></figure>

{% hint style="warning" %}
La clave solo se firma en local. Tras usar funciones con claves, cambia de monedero; no descuides la seguridad.
{% endhint %}

Después puedes ver dirección, cuentas totales, cuentas vacías, SOL a cobrar, estado y saldo. «Refrescar monederos» vuelve a escanear.

### 3. Elige el alcance

Por defecto se procesan las cuentas vacías. «Cerrar todas las cuentas» cierra todas las encontradas: **las no vacías queman antes sus tokens**, no solo las vacías. Confirma que no valen nada antes de activarlo.

### 4. Gas pagado y destino (recomendado)

Activa «Pagar gas (recomendado)» para que un monedero con saldo pague el gas de cada dirección.

En «Dirección de destino» puedes mandar el SOL recuperado a una dirección; si queda vacío, vuelve a cada cuenta. También puedes elegir «monedero actual».

### 5. Confirma la recuperación

Revisa el resumen (cuentas totales, SOL a cobrar, seleccionadas) y pulsa «Recuperar»; firma. Al terminar, «Refrescar monederos» para ver el estado.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Lista"><figcaption><p>Lista: dirección, cuentas, SOL a cobrar y estado</p></figcaption></figure>

{% hint style="danger" %}
1. Cerrar cuentas no vacías quema tokens/NFT y es irreversible.
2. El importe recuperado depende del alquiler de la cuenta, no de cuántos tokens tenga.
3. La estimación puede diferir del resultado.
4. Cada dirección necesita unos 0,00001 GAS y más de 0,001 SOL; se recomienda pagador.
5. USDC no se recupera.
{% endhint %}

## Resultado y avisos

* Si el estado se actualiza y llega el SOL (a la dirección original o al destino), compruébalo en [Solscan](https://solscan.io).
* Comisión del 5 %; manda la línea «coste» de la página.
* Comparte la misma lógica de cierre que «monedero actual», pero admite varias claves.

## Preguntas frecuentes

### P: ¿Se puede cobrar todo en una dirección?

**R:** Sí; rellena «Dirección de destino». Si no, vuelve a cada cuenta.

### P: ¿Se puede recuperar si el monedero importado no tiene SOL?

**R:** Sí, con «Pagar gas» y un pagador con saldo suficiente.

### P: ¿Diferencia con «monedero actual»?

**R:** Son dos pestañas de la misma página; la actual procesa el conectado y el lote importa varias claves.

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
