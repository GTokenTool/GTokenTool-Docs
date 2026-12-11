---
description: "Migra los tokens de un monedero actual o importado al destino; unos 0,001 SOL por monedero."
---

# Migrar activos en Solana

La herramienta de **migración de activos** de GTokenTool pasa los tokens de los monederos de origen a una dirección de destino. Admite **un monedero** (el conectado) y **varios** (importados y en lote). Sirve para cambiar de monedero, recolectar o separar riesgos.

La página muestra una comisión temporal de **unos 0,001 SOL por monedero** (la ayuda dice 0,001 SOL por cuenta de token migrada; la página estima 0,001 por monedero). Si el destino no tiene la cuenta del token, el emisor paga unos **0,00204 SOL** de alquiler por cuenta. La herramienta **no cierra** cuentas vacías ni **devuelve** el alquiler.

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL suficiente en el origen para comisión, red y el alquiler de las cuentas nuevas del destino.
3. La dirección de destino exacta (revísala; la cadena es irreversible).
4. Elige **Solana Mainnet**. La captura puede mostrar «Connect» sin conexión; conecta y elige la principal.

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

Elige **Solana Mainnet** y pulsa «Connect».

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Migración"><figcaption><p>Origen: un monedero / varios</p></figcaption></figure>

### 2. Un monedero: marca activos e indica destino

El modo «un monedero» escanea el conectado. Pulsa «Refrescar lista», «Seleccionar todo» o marca uno a uno; puedes activar «Incluir transferir SOL».

En «Introduce la dirección de destino» indica el destino. Abajo se resumen monederos seleccionados, tokens y coste estimado.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Lista"><figcaption><p>Refrescar, marcar activos e «Incluir SOL»</p></figcaption></figure>

### 3. Varios monederos: importa y migra (opcional)

Cambia a «varios monederos» y pulsa «Importar monedero»:

* **Asistente local**
* **Importación manual**

En manual, pega claves por línea o sube un archivo; se deduplican. Puedes marcar «guardar también en el asistente local».

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Varios"><figcaption><p>Modo varios: importa y migra en lote</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Importar"><figcaption><p>Menú: asistente local / manual</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Importar"><figcaption><p>Manual: una clave por línea o archivo</p></figcaption></figure>

{% hint style="warning" %}
La clave solo se usa para firmar en local. Tras operar con claves, cambia de monedero; no pegues claves en entornos no confiables.
{% endhint %}

### 4. Revisa comisiones y confirma

Confirma el destino y los activos marcados, pulsa el botón de migración y firma. La red puede variar un poco; manda el resultado en cadena.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Destino y coste"><figcaption><p>Destino, resumen y coste; firma tras conectar</p></figcaption></figure>

## Resultado y avisos

* Si el destino ve el activo en [Solscan](https://solscan.io), la migración ha ido bien.
* Coste según el pie (unos 0,001 SOL por monedero; ATA nueva del destino unos 0,00204 SOL, pagada por el emisor).
* La migración solo mueve activos; no cambia permisos del token ni cierra cuentas vacías ni devuelve alquiler. Para recuperar alquiler, usa [recuperación de alquiler](rent-withdrawal.md).

## Preguntas frecuentes

### P: ¿Afecta a permisos o a derechos de airdrop?

**R:** Normalmente no; solo pasa la tenencia a la dirección nueva. El contrato y los permisos no cambian. Si no se quema ni se vende, los derechos ligados a la tenencia siguen a la dirección.

### P: ¿Por qué el coste estimado no coincide?

**R:** Si el destino no tiene la cuenta del token, se paga alquiler extra; la red también varía. Manda el resultado.

### P: ¿Se pueden cerrar cuentas vacías y recuperar el alquiler?

**R:** Esta herramienta no las cierra; usa la página de recuperación de alquiler.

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
