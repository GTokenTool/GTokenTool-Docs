---
description: "Envía SOL por varias direcciones intermediarias generadas en local; 0,0001 SOL por intermediario."
---

# Transferencia con intermediarios de SOL

La **transferencia con intermediarios** de GTokenTool (en el módulo de herramientas de lote) usa varias direcciones intermedias generadas en local para llevar el SOL del monedero pagador al destino final en varios saltos. Sirve cuando quieres reducir la relación directa.

La comisión es de **0,0001 SOL por intermediario**. Además, cada salto tiene una red base de unos **0,000005 SOL** y una propina de Jito opcional (0,0001 por defecto; 0,0003 rápida, 0,0008 máxima o personalizada). Lo que llega es aproximadamente: importe − comisión × intermediarios − red por salto − propina por salto.

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) o la clave del pagador.
2. La dirección final (revísala; no la copies de «transferencias recientes» desconocidas).
3. SOL suficiente en el pagador: principal, comisión, red y propina.
4. Elige **Solana Mainnet**. La captura puede no estar conectada; elige la principal.

## Pasos

### 1. Abre la página y elige el origen

Abre [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

El pagador puede ser «monedero» o «clave privada». Conecta o importa y pulsa «Refrescar».

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Origen"><figcaption><p>Origen: monedero o clave; a la derecha, la ruta</p></figcaption></figure>

### 2. Indica importe, saltos y destino

* **Importe**: por ejemplo 0,1 SOL.
* **Monedero de destino final**: la dirección final.
* **Número de saltos**: 10 / 50 / 100 / 200 / 500 o personalizado (número de intermediarios).

Abajo se muestra el gas estimado, la comisión y lo que llegará. Asegúrate de que lo que llega es suficiente (un importe muy pequeño puede fallar).

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Parámetros"><figcaption><p>Importe, destino y saltos</p></figcaption></figure>

### 3. Propina de Jito y reversión (opcional)

Propina: 0,0001 por defecto, 0,0003 rápida, 0,0008 máxima o personalizada. «Reversión de transacción» está cerrada; si se abre, un fallo no cobra gas pero exige una propina de Jito mayor (la página menciona más de 0,0008 SOL); normalmente no conviene abrirla.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Avanzado"><figcaption><p>Reversión y propina</p></figcaption></figure>

### 4. Genera los intermediarios y guarda la frase semilla

Pulsa «Generar monederos intermediarios»; la ruta se genera en **local**.

{% hint style="danger" %}
Guarda al momento la frase semilla de los intermediarios, offline. Equivale a la clave. Si no la guardas y sigues, una interrupción puede dejar fondos atrapados en los intermediarios y difíciles de recuperar. También puedes usar «¿Ya tienes frase semilla? Restaurar tarea» para continuar tras una interrupción.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Generar"><figcaption><p>Genera intermediarios; o restaura una tarea interrumpida</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Restaurar"><figcaption><p>Restaurar: pega 12/24 palabras</p></figcaption></figure>

### 5. Confirma la ruta y empieza

Ruta: inicio → N intermediarios → destino. Confirma que guardaste la semilla y que el destino es correcto, lanza y firma. Coste: **0,0001 SOL por dirección**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Ruta"><figcaption><p>Ruta y estimación de costes</p></figcaption></figure>

{% hint style="info" %}
La herramienta se ejecuta en local. Guarda la semilla offline; la plataforma no la custodia.
{% endhint %}

## Resultado y avisos

* Si el destino recibe un importe cercano al estimado y puedes seguir la ruta en [Solscan](https://solscan.io), ha terminado.
* La red real puede variar un poco.
* Si pierdes la semilla y la tarea se interrumpe, puede que no puedas continuar o recuperar los fondos atrapados.

## Preguntas frecuentes

### P: ¿Diferencia con una transferencia normal?

**R:** La normal va de A a B; la de intermediarios pasa por varias direcciones generadas en local antes del destino.

### P: ¿Hay que enviar SOL a cada intermediario antes?

**R:** No; la herramienta ejecuta la ruta. Asegúrate de que el pagador cubre todos los costes y el principal.

### P: ¿Y si falla a mitad?

**R:** Si guardaste la semilla, usa «¿Ya tienes frase semilla? Restaurar tarea». Sin ella, el riesgo es muy alto.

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
