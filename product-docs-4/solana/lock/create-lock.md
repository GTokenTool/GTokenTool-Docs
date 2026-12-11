---
description: "Bloquea SPL / Token-2022 o LP en Solana hasta una fecha; crear cuesta 0,02 SOL y reclamar al vencer 0,0001 SOL."
---

# Crear un bloqueo

La herramienta de **crear bloqueo** de GTokenTool pasa una cantidad de tokens SPL o Token-2022 (incluidos LP) a una cuenta de bloqueo dedicada hasta la fecha que fijes. Durante el bloqueo no se puede reclamar antes; es un **bloqueo temporal**, no una protección de precio.

Comisión: **0,02 SOL por creación** (página: `coste: 0,02 SOL`), más red y alquiler de la cuenta de bloqueo. Al reclamar al vencer en **gestión de bloqueos** se cobran **0,0001 SOL** más red.

{% hint style="info" %}
La documentación solo tiene esta página. Aquí se explican los dos pasos: **crear** y **gestionar** el bloqueo. Gestión: https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), en **Solana Mainnet**.
2. Los tokens o LP a bloquear y **0,02 SOL** más alquiler y red.
3. Un nombre para el bloqueo (se escribe en los metadatos) y una fecha de desbloqueo **futura** (según la hora local del navegador).
4. Asume que antes de vencer **no** se puede cancelar, acortar ni reclamar; el desbloqueo es **de golpe**, no diario.

## Pasos

### A. Crear el bloqueo

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

Confirma el idioma y **Solana Mainnet** y pulsa «Connect».

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Crear"><figcaption><p>Crear bloqueo (sin conectar / coste 0,02 SOL)</p></figcaption></figure>

### 2. Elige el token o LP

En «Token o LP» elige de la lista o pega el mint. Comprueba el saldo disponible antes de la cantidad.

### 3. Rellena nombre, cantidad y fecha

* **Nombre del bloqueo**: para reconocerlo en la gestión y en la cadena.
* **Cantidad**: en tokens; atajos **25 % / 50 % / 75 % / 100 %**, sin superar el saldo.
* **Fecha de desbloqueo**: una fecha y hora futuras; antes no se puede reclamar.

{% hint style="warning" %}
Revisa la hora en tu zona. El bloqueo no se puede acortar ni cancelar; confirma la cantidad y el tipo de activo (token o LP).
{% endhint %}

### 4. Firma

Confirma **coste: 0,02 SOL** y envía; paga comisión, red y alquiler. Los tokens/LP pasan a la cuenta de bloqueo. Guarda la firma.

### B. Gestión (reclamar al vencer)

### 5. Abre la gestión con el **mismo** monedero creador

Abre [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Gestión"><figcaption><p>Gestión de bloqueos (conecta el monedero / gratis)</p></figcaption></figure>

Con otro monedero no ves los mismos registros. Ver y filtrar es **gratis**; los estados suelen ser bloqueado / reclamable / reclamado.

### 6. Busca el bloqueo

Puedes buscar por token o dirección de LP y filtrar por bloqueo de token, de LP y estado. Revisa cantidad y fecha; solo se puede reclamar cuando aparece «reclamable»: al vencer no se devuelve solo.

### 7. Reclama al vencer

Pulsa reclamar y confirma. La transferencia cuesta **0,0001 SOL** más red. Los activos vuelven al monedero de cobro del bloqueo; guarda la firma y refresca para ver «reclamado».

## Resultado y avisos

* Se puede bloquear cualquier SPL / Token-2022 del monedero, **incluidos LP** (bloquear LP demuestra que no se puede retirar el pool antes de vencer).
* El desbloqueo es de golpe, no un vesting lineal.
* Si la transacción falla, no se cobra la comisión de creación (según la página y la cadena).
* Si el objetivo es renunciar para siempre a retirar, usa [quemar liquidez](../liquidity-management/burn-liquidity.md).

## Preguntas frecuentes

### P: ¿Se puede reclamar antes?

**R:** No; tampoco se puede cancelar ni acortar.

### P: ¿Se libera por partes?

**R:** No; al vencer se abre el total de una vez.

### P: ¿Se puede bloquear LP?

**R:** Sí; el LP se bloquea como un SPL normal.

### P: ¿Cuánto cuesta?

**R:** Crear **0,02 SOL** más alquiler y red; reclamar **0,0001 SOL** más red.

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
