---
description: "Recolección en lote en Solana: reúne el SOL o los tokens de varios monederos en una dirección."
---

# Recolección en lote en Solana

La herramienta de GTokenTool reúne el SOL o los tokens SPL de **varios monederos** en **una dirección**. Importas los monederos, eliges «enviar todo / cantidad / conservar saldo» y ejecutas en lote, sin transferir uno a uno.

La comisión es de **0,0005 SOL por dirección** (por dirección recolectada). La página indica que cada transacción puede empaquetar unos **8** monederos de SOL o unos **5** de tokens; manda la página antes de enviar.

## Videotutorial

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) para conectar y comprobar.
2. Las claves de los monederos a recolectar (o los guardados en el asistente local) y la dirección final.
3. Algo de SOL en cada emisor para la red; la comisión se cobra por dirección recolectada.
4. Elige **Mainnet (Main)**. La captura puede mostrar «Connect»; conecta y elige la principal.
5. Antes de importar, usa monederos pequeños dedicados; la clave solo se firma en el frontend, pero cuida el equipo y el entorno.

## Pasos

### 1. Abre la página

Abre [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

Elige **Solana Mainnet** y pulsa «Connect» si hace falta.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="Recolección"><figcaption><p>Recolección: destino y lista de monederos</p></figcaption></figure>

### 2. Indica el destino y el token

* **Dirección de destino**: donde entran los activos; revísala.
* **Mint del token**: el token a recolectar; **vacío = SOL**. Admite Token-2022 (con comisión); manda la página.

### 3. Importa los monederos

En la lista pulsa «Importar monedero». Opciones:

* **Asistente local**: usa monederos guardados en el equipo.
* **Importación manual**: pega o sube claves (una por línea).

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="Importar"><figcaption><p>Entrada de importación</p></figcaption></figure>

La primera importación manual muestra un aviso: la clave solo se usa en local y la plataforma no la guarda; el entorno Web3 tiene riesgos, usa monederos pequeños y confirma el sitio oficial.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="Aviso"><figcaption><p>Aviso antes de importar</p></figcaption></figure>

Pega o sube, elige si guardar en el asistente local y confirma.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="Importar"><figcaption><p>Importación manual</p></figcaption></figure>

Después la lista muestra dirección y saldo SOL; refresca o elimina los que no necesites.

### 4. Elige el modo

En «Modo de recolección» elige uno (no mezcles):

* **Enviar todo / recolectar todo**: el saldo disponible del token (o SOL).
* **Cantidad**: una cantidad fija por monedero.
* **Conservar saldo**: deja una cantidad y envía el resto.

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="Enviar todo"><figcaption><p>Modo: enviar todo</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="Cantidad"><figcaption><p>Modo: cantidad o conservar saldo (0,0005 SOL por dirección)</p></figcaption></figure>

### 5. Marca y ejecuta

Marca los monederos y pulsa «Recolectar». El sistema vuelve a pedir confirmar el destino: **la cadena es irreversible, revísalo**. Espera a terminar y refresca para ver si el saldo llegó.

{% hint style="warning" %}
Confirma el destino antes de ejecutar. La clave solo se usa en el frontend; si te preocupa, usa monederos nuevos y prueba con poco.
{% endhint %}

## Resultado y avisos

* Si baja el saldo de la lista, sube el del destino y aparece en Solscan, la recolección ha ido bien.
* **0,0005 SOL por dirección**; empaquetado de unos 8 monederos SOL o 5 de tokens, según la página.
* Si a un emisor le falta SOL para la red, puede fallar; recarga y reintenta ese.

## Preguntas frecuentes

### P: ¿Por qué fallan algunos?

**R:** Suele ser falta de SOL para la red o congestión. Añade algo de SOL y reintenta.

### P: ¿La plataforma guarda las claves?

**R:** No. La firma es en el frontend y no se almacenan. Usa monederos pequeños dedicados y confirma el sitio.

### P: ¿Se puede recolectar Token-2022?

**R:** Sí, admite Token-2022 (con comisión); manda la ayuda del formulario.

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
