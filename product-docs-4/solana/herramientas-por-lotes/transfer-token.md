---
description: >-
  Transferencia por lotes en Solana: firma una vez para enviar SOL o tokens SPL
  a muchas direcciones.
icon: list
---

# Tutorial de transferencia por lotes en Solana

La herramienta de transferencia por lotes de GTokenTool envía SOL o tokens SPL desde **una cartera** a muchas direcciones: indica el token, pega o sube destinatarios y cantidades, confirma y firma por lotes. Ideal para airdrops, recompensas y fondeo multi-cartera.

La comisión de la plataforma es **0.004 SOL por transacción**. SOL admite hasta **19** direcciones por tx; SPL hasta **8**. Si hay más, se divide en varias transacciones y harán falta varias firmas.

## Video tutorial

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Preparativos

1. Una cartera Solana ([Guía de instalación de Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. El SOL o los tokens SPL a enviar y la lista de direcciones receptoras.
3. Deja suficiente SOL: además de la comisión de servicio, cubre las tasas de red; las cuentas nuevas también necesitan unos **0.001 SOL** de rent al recibir SOL.
4. Elige la red **Mainnet (Main)**. Las capturas de demo pueden mostrar 「Connect」 sin conexión real: conecta la cartera y usa mainnet.

## Pasos

### 1. Abre la transferencia por lotes y conecta la cartera

Abre: [https://sol.gtokentool.com/es/batchTool/batchTransfer](https://sol.gtokentool.com/es/batchTool/batchTransfer)

Arriba a la derecha elige **Solana Mainnet** y pulsa 「Connect」. Al conectar, el panel de confirmación muestra saldos e información.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="Formulario de transferencia por lotes (activo / destinatarios / confirmación)"><figcaption><p>Formulario de transferencia por lotes (activo / destinatarios / confirmación)</p></figcaption></figure>

### 2. Elige el activo a enviar

En 「Transferir activo」, pega la dirección Mint del token; **Dejar vacío para enviar SOL**. Tras introducir el mint verás el saldo. Compatible con tokens SPL Token-2022 con fee.

Una dirección nueva que recibe SOL por primera vez necesita unos **0.001 SOL** de rent; al enviar SOL a una dirección nueva, usa más de **0.002 SOL**.

### 3. Introduce direcciones y cantidades

En el editor 「Destinatario」, una línea por destinatario:

```
dirección,cantidad
```

También puedes pegar solo direcciones y pulsar 「Autocompletar cantidad」. Acciones:

* **Subir archivo**: importar direcciones o listas `dirección,cantidad`
* **Borrar**: vaciar el editor
* **+ Dirección aleatoria**: generar direcciones aleatorias de ejemplo (sustitúyelas por reales antes de enviar)

Se deduplican y muestra 「Billeteras en total」. El panel 「Confirmar」 resume total, saldo y número de direcciones.

### 4. Autocompletar cantidades (opcional)

Pulsa 「Autocompletar cantidad」 y elige:

* **Misma cantidad para todos**: la misma cantidad para todas
* **Aleatorio dentro del rango**: cantidad aleatoria entre mínimo y máximo por dirección

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="Autocompletar: misma cantidad"><figcaption><p>Autocompletar: misma cantidad</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="Autocompletar: aleatorio en rango"><figcaption><p>Autocompletar: aleatorio en rango</p></figcaption></figure>

### 5. Revisa y envía

Comprueba el resumen a la derecha y pulsa el botón de envío junto a 「Connect」. Aprueba cada lote en la cartera.

* SOL: hasta 19 direcciones por transacción
* SPL: hasta 8 direcciones por transacción

Si superas el límite, firma varias veces. Al terminar, la página muestra el resultado.

{% hint style="info" %}
Las claves privadas y firmas se procesan en el navegador; la plataforma no guarda tu clave privada. Si prefieres, usa una cartera nueva con poco saldo.
{% endhint %}

## Resultados y notas

* Éxito en la página y el registro en [Solscan](https://solscan.io) (hash o destinatario) confirman que el lote está on-chain.
* Comisiones y límites: los del pie de página (ahora 0.004 SOL/tx; SOL 19, SPL 8).
* Los nuevos receptores de SOL pagan rent; importes muy bajos pueden dejar la dirección casi inutilizable.

## Preguntas frecuentes

### Q: ¿Cada dirección puede recibir una cantidad distinta?

**A:** Sí. Usa `dirección,cantidad` por línea o 「Aleatorio dentro del rango」.

### Q: ¿Cómo importo destinatarios?

**A:** Pégalos o sube un archivo. Sirven listas solo de direcciones o `dirección,cantidad`.

### Q: Dirección y saldo correctos, ¿por qué falla?

**A:** Suele ser el nodo o la red. Cambia de RPC, actualiza e inténtalo de nuevo; confirma SOL para comisión y red.

## Conectar con GTokenTool

* **Telegram**: [Únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [Síguenos](https://x.com/gtokentool)
* **Docs**: [Documentación GitBook](https://docs.gtokentool.com/)
* **GitHub**: [Repositorio GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [Suscríbete en YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de riesgo y descargo**
>
> GTokenTool puede modificar, cambiar o cancelar este aviso en cualquier momento sin previo aviso.
>
> La información es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción. Los precios son muy volátiles y el riesgo es alto. **Invierte con precaución.**
