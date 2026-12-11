---
description: Vende posiciones de pump.fun desde varios monederos en el mismo bloque.
---

# Venta en un clic en Pump

La «venta en lote con varios monederos» mete la venta de hasta unos 34 direcciones en una sola ejecución en bundle, para concentrar la salida en un bloque. La página muestra **0,005 SOL por monedero** (0,001 con membresía). Sobre quién paga Jito/propina, la caja de comisiones y la introducción/guía no coinciden del todo; manda la página antes de enviar (ver pasos y FAQ).

## Videotutorial

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. El contrato del token a vender y los monederos que lo tienen.
3. Cada monedero debe reservar algo de SOL para la red; la comisión, según la página, se descuenta una vez del primer monedero.
4. **Comisiones (manda la página)**: **0,005 SOL por monedero** (0,001 con membresía); propina por defecto **0,0001** / rápida **0,0003** / máxima **0,0008** SOL, o personalizada. La guía dice máximo **34** direcciones.

## Pasos

### 1. Abre la página

Abre [https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

El título es «Venta en lote con varios monederos». Pulsa **Connect** y confirma **Solana Mainnet**. No hay desplegable de DEX/pool; PUMP / SEL arriba son etiquetas estáticas.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Página"><figcaption><p>Sin conectar: contrato, monederos y propina; el botón es Connect</p></figcaption></figure>

### 2. Indica el token

En «01 Contrato del token», con el marcador «Elige o introduce la dirección del token», indica el token a vender.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Token"><figcaption><p>Elige o introduce el token a vender</p></figcaption></figure>

### 3. Importa los monederos

En «02 Lista de monederos» pulsa «Importar monedero». También hay «Refrescar monederos», «Eliminar todos», «Transferir» y «Recolectar». Vacío avisa; la tabla muestra #, dirección, saldo SOL y acciones.

{% hint style="warning" %}
Importa solo en la página oficial; no envíes claves a nadie ni las pegues en chats. Después de importar, refresca para comprobar saldos.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Monederos"><figcaption><p>Lista vacía; pulsa «Importar monedero»</p></figcaption></figure>

### 4. Revisa comisiones y elige la propina

La caja de comisiones indica:

* Comisión: 0,005 SOL por monedero (0,001 con membresía); se descuenta de una vez del **primer monedero**.
* Propina: se cobra una vez por envío, independientemente del número de monederos; según la caja, también del primer monedero.
* Red: cada transacción la paga quien la envía.

En «03 Propina de aceleración» elige **por defecto 0,0001** / **rápida 0,0003** / **máxima 0,0008** o una personalizada. Sin conectar, el botón es **Connect**; al conectar y marcar monederos, ejecuta y confirma.

La introducción y la guía dicen además que el primer monedero paga la comisión y el **último** paga la propina de Jito; no coincide con la caja. Lee ambas y manda la página antes de enviar.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Comisiones y propina"><figcaption><p>Revisa comisión, propina y red, y elige el nivel de propina</p></figcaption></figure>

## Resultado y avisos

* La venta en bundle busca que varias ventas compartan el mismo precio previo; sigue siendo real; prueba primero con poco.
* Asegura que el primer monedero tiene SOL para la comisión (y la propina si se cobra según la caja).
* Cada monedero reserva SOL para su red.
* No hay desplegable de DEX; si el token ya no está en la curva de pump.fun, comprueba si la herramienta aplica.

## Preguntas frecuentes

### P: ¿Por qué vender en bundle y no una a una?

**R:** En la curva cada venta baja el precio; vender en orden empeora. El bundle busca concentrar la ejecución.

### P: ¿Quién paga comisión y propina?

**R:** La caja dice que ambas salen del primer monedero; la red la paga quien envía. La introducción/guía dice que el último paga Jito. Si no coinciden, manda la página y deja SOL en los implicados.

### P: ¿Cuántas direcciones caben?

**R:** La guía dice hasta 34 en bundle.

### P: ¿Todos los monederos necesitan SOL?

**R:** Sí; cada uno paga su red aunque la comisión la asuma el primero.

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
