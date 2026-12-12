---
description: Reúne en una sola dirección el BNB o los tokens BEP20 de varios monederos para gestionar los activos de forma centralizada.
---

# Recolección en lote

La **herramienta de recolección en lote** de **GTokenTool** integra de una vez los activos de varios monederos en una dirección central. Permite **recolectar un activo concreto, importar claves privadas de muchas direcciones y ejecutar todo de forma automática**, y reúne al momento fondos dispersos. Simplifica la gestión, acelera la consolidación y tiene un umbral de uso muy bajo. Está pensada para **inversores Web3, especialistas en airdrops y equipos de gestión de activos** con muchas cuentas secundarias.

## Videotutorial

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Antes de empezar

* Prepara las claves privadas de los monederos de origen, una por línea.
* Prepara la dirección de destino y el activo a recolectar.
* Deja una pequeña cantidad de moneda nativa en cada monedero de origen para el gas.

## Pasos

### 1. Configura la recolección

Abre [Recolección en lote](https://gtokentool.com/collection?chainId=56). Si dejas vacía la dirección del token, se recolecta la moneda nativa; indica la dirección de destino en «Recolectar en» y deja vacío «Cuánto enviar por monedero» para llevar todo dejando el gas necesario.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Dirección del token, destino y cantidad por monedero</p></figcaption></figure>

### 2. Importa los monederos de origen

Una clave privada por línea, o separadas por comas/espacios. Las claves solo están en la memoria de la página para firmar en local; no se suben ni se guardan. Al importarlas, aparecen los monederos reconocidos y sus saldos.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>Tras importar, aparecen los monederos reconocidos y sus saldos</p></figcaption></figure>

### 3. Inicia la recolección y confirma

Revisa la dirección de destino y el número de monederos y pulsa «Iniciar recolección»; cada monedero paga su gas y los que no tengan saldo suficiente se omiten con el motivo indicado.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Revisa y empieza la recolección</p></figcaption></figure>

## Resultado y avisos

* La herramienta reúne en una sola dirección los activos de varios monederos de origen.
* Las claves privadas solo se firman en local; usa cuentas secundarias dedicadas a la recolección, no monederos de fondos a largo plazo.
* Prueba primero con una cantidad pequeña y confirma el activo y las direcciones.

## Preguntas frecuentes

### P: ¿Qué activos admite la recolección en lote?

**R:** Recolecta BNB en BSC y cualquier token estándar BEP20; en cada operación solo se elige un activo.

### P: Si pongo mal la dirección, ¿se pueden recuperar los activos?

**R:** Las transacciones en cadena son irreversibles: una vez enviada la dirección no se puede retirar ni modificar, así que revisa con cuidado la dirección de destino.

### P: ¿Cuál es la comisión?

**R:** La recolección en lote de los sitios EVM (BNB Chain, Ethereum, Base, etc.) no cobra comisión de plataforma; solo pagas el gas de cada monedero, por lo que hay que dejar algo de moneda nativa en cada uno o la transacción fallará. En Solana, TON, Sui y Tron la recolección se cobra según sus tarifas; consulta [Comisiones](../fu-wu-fei-yong.md).

### Conecta con GTokenTool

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

