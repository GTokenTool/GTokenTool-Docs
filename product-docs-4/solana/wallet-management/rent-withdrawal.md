---
description: "Cierra cuentas de token del monedero para recuperar el alquiler; 5 % de lo recuperado."
---

# Recuperar alquiler en Solana

En Solana, cada cuenta de token bloquea unos **0,00204 SOL** de alquiler. La herramienta de **recuperación de alquiler** de GTokenTool escanea y cierra cuentas vacías o que ya no necesitas y devuelve el alquiler al monedero. Admite Token-2022. Tiene «monedero actual» e «importar varios»; el uso en lote está en [recuperación en lote](rent-bulk-withdrawal.md).

La comisión es el **5 %** de lo recuperado (unos **0,0001 SOL** por cuenta). El monedero debe tener más de **0,001 SOL** para recuperar (paga la red).

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Un monedero que haya recibido tokens y tenga cuentas vacías o cerrables.
3. Al menos unos **0,001 SOL** para la red.
4. Elige **Solana Mainnet**. La captura puede mostrar «Connect»; conecta y elige la principal.

## Pasos

### 1. Abre la página y conecta

Abre [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

Elige **Solana Mainnet** y pulsa «Connect». Por defecto estás en «monedero actual».

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Alquiler"><figcaption><p>Cerrar cuentas y recuperar SOL (monedero actual)</p></figcaption></figure>

### 2. Lee el aviso de seguridad y filtra

Abre «Aviso de seguridad, léelo primero»:

1. Recuperar cuentas vacías normalmente no afecta a nada; puedes cobrar el alquiler.
2. Recuperar una cuenta **no vacía** quema antes los tokens o NFT y luego la cierra; confirma que ya no valen.
3. El importe recuperado viene del cierre de la cuenta, no de la cantidad de tokens (1 o 100.000 dan el mismo alquiler).
4. El importe estimado puede diferir un poco; manda el resultado.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Aviso"><figcaption><p>Aviso de seguridad</p></figcaption></figure>

Filtra «todas / vacías» y marca «seleccionar todo» o una a una. Puedes activar «recuperar cuentas vacías» para cerrarlas también.

### 3. Confirma y firma

Revisa «recuperación estimada» y el número de cuentas y lanza la recuperación; confirma en el monedero. La línea de coste indica 5 %.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Lista"><figcaption><p>Lista y «recuperar cuentas vacías»</p></figcaption></figure>

{% hint style="danger" %}
Quemar una cuenta no vacía es irreversible. Comprueba otra vez que no hay tokens ni NFT de valor.
{% endhint %}

### 4. Varias claves

Cambia a «importar varios monederos» (la URL pasa a `rentRecovery?mode=batch`); el flujo está en el tutorial en lote. También puedes entrar por [la entrada en lote](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery), que redirige a la misma página en modo lote.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Lote"><figcaption><p>Modo «importar varios monederos» de la misma página</p></figcaption></figure>

## Resultado y avisos

* Si la página indica éxito y el SOL del monedero sube, compruébalo en [Solscan](https://solscan.io).
* Cada cuenta cerrada devuelve unos **0,00204 SOL**, de los que un 5 % es comisión.
* Reglas como USDC según la página del modo lote; en monedero actual, manda la lista de cuentas disponibles.

## Preguntas frecuentes

### P: ¿Qué es el alquiler de cuentas?

**R:** Cada cuenta de token bloquea SOL para existir; al cerrarla, ese alquiler vuelve.

### P: ¿Cuenta vacía y no vacía?

**R:** La vacía tiene saldo 0 y al cerrarla recuperas el alquiler. La no vacía destruye antes el saldo y luego se cierra; es irreversible.

### P: ¿Por qué dice saldo insuficiente?

**R:** Necesita más de unos 0,001 SOL para la red. Transfiere algo de SOL y reintenta.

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
