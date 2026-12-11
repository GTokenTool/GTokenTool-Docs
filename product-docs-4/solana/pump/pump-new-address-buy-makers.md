---
description: "Crea direcciones nuevas con un monedero de fondos y compra en orden; «devolver al monedero principal» activado por defecto."
---

# Compra con direcciones nuevas en Pump (↑Makers)

La «compra con direcciones nuevas» crea varias direcciones de Solana y un mismo monedero de fondos las financia y compra el token por cada una. Las compras se ejecutan en orden, monedero a monedero. Con «devolver al monedero principal tras la compra» activado (por defecto), los tokens vuelven automáticamente al monedero principal: solo aumenta la actividad y el número de direcciones distintas que compran, no el número de tenedores. El pie muestra **0,001 SOL**; la guía añade **0,001 SOL por monedero nuevo**.

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. La clave privada del monedero de fondos (solo en «02 Monedero» de la página oficial; no la envíes a nadie ni la pegues en chats).
3. El contrato del token a comprar.
4. El monedero de fondos debe cubrir: reserva para financiar cada dirección, importe de compra, propina, comisión y red; con recolección activada, también el alquiler de la ATA.
5. **Comisiones**: el pie dice «0,001 SOL»; la guía «0,001 SOL por monedero nuevo». Propina **por defecto 0,0001** / **rápida 0,0003** / **máxima 0,0008** SOL, o personalizada.

## Pasos

### 1. Abre la página

Abre [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

El título es «Compra con direcciones nuevas». Confirma **Solana Mainnet**; sin conectar se ve **Connect**. «Devolver al monedero principal tras la compra» está activado por defecto.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="Página"><figcaption><p>Sin conectar: token, fondos, parámetros y ejecución; devolución activada</p></figcaption></figure>

### 2. Elige el token y el DEX

En «01 Token a comprar» indica la dirección. El DEX por defecto es **Pump** (no se cambia en este tutorial).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Token y DEX"><figcaption><p>Indica el token; el DEX muestra Pump</p></figcaption></figure>

### 3. Indica la clave del monedero de fondos

En «02 Monedero», en «Clave privada», con el marcador «Introduce la clave privada». Puedes pulsar «Refrescar saldo» para ver dirección, saldo SOL y saldo TOKEN (vacío muestra --).

{% hint style="warning" %}
Escribe la clave solo en la página oficial; no la envíes a nadie ni la pegues en chats. Tras escribirla, refresca el saldo antes de seguir.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Fondos"><figcaption><p>Rellena la clave; sin ella, dirección y saldo son --</p></figcaption></figure>

### 4. Ajusta la compra y la propina

En «03 Parámetros de compra»:

* Número de direcciones: presets **4 / 40 / 100 / 500 / 1000**, o personalizado.
* «Importe de compra · aleatorio»: cerrado = «Importe de compra» único (ejemplo 0,00001 SOL).
* «Devolver al monedero principal tras la compra»: este tutorial lo deja **activado**. La ayuda dice que los tokens vuelven al principal y solo aumenta la actividad y las direcciones distintas que compran, no los tenedores. Para dejar los tokens en las direcciones nuevas, consulta el tutorial ↑Holders (misma herramienta, interruptor cerrado).
* Propina: **por defecto 0,0001** / **rápida 0,0003** / **máxima 0,0008**, o personalizada.

### 5. Revisa y empieza

En «04 Parámetros de ejecución», sin pulsar, el botón es «Iniciar». La nota indica: la primera pulsación genera monederos nuevos y descarga una tabla; la segunda, tras confirmar, empieza a operar. El pie muestra **0,001 SOL**. No hay un botón «Generar monederos» aparte: el equivalente es «Iniciar».

La guía añade: servicio 0,001 SOL por monedero nuevo; comprobación de saldo = cantidad × (0,009 o 0,006 de reserva + importe + propina + comisión + 0,000005), más alquiler de ATA si la recolección está activa.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Parámetros"><figcaption><p>Direcciones, importe, devolución y propina; revisa la nota de «Iniciar» y 0,001 SOL</p></figcaption></figure>

## Resultado y avisos

* Las compras se ejecutan en **orden**, no en el mismo bloque.
* Con la devolución activada, los tokens vuelven al principal y la herramienta no aumenta los tenedores.
* «Iniciar» la primera vez genera monederos y descarga la tabla; la segunda confirma y opera. Guarda lo descargado.
* La FAQ dice que no se exporta archivo de claves, mientras la nota del botón dice que la primera pulsación descarga una tabla. Guarda tú los archivos locales.

## Preguntas frecuentes

### P: ¿Diferencia con la devolución activada o cerrada?

**R:** Activada (por defecto): los tokens vuelven al principal y aumentan actividad y compras desde direcciones distintas. Cerrada: se quedan en las nuevas y aumentan los tenedores; el sistema reserva algo de SOL. Consulta el tutorial Holders.

### P: ¿Cuánto cuesta?

**R:** El pie dice 0,001 SOL; la guía, 0,001 SOL por monedero nuevo. Asegúrate de pasar la comprobación de saldo de la página.

### P: ¿Por qué no hay botón «Generar monederos»?

**R:** No existe; «Iniciar» hace esa función: la primera pulsación genera y descarga, la segunda confirma y opera.

### P: ¿Se exportan las claves de los monederos nuevos?

**R:** La FAQ dice que no: se generan en la página y el registro solo muestra direcciones y hashes. La nota del botón dice que la primera pulsación descarga una tabla. Guarda cualquier archivo descargado.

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
