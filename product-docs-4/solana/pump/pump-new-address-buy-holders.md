---
description: "Misma «compra con direcciones nuevas»; con la devolución desactivada, los tokens quedan en las direcciones nuevas para aumentar tenedores."
---

# Compra con direcciones nuevas en Pump (↑Holders)

Esta página explica el uso con «devolver al monedero principal tras la compra» **desactivado**: los tokens se quedan en las direcciones nuevas, lo que aumenta la actividad, las direcciones distintas que compran y el número de tenedores. La versión con la devolución activada (por defecto) está en el tutorial ↑Makers. Abre [Compra con direcciones nuevas](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers). El pie muestra **0,001 SOL**; la guía, **0,001 SOL por monedero nuevo**.

## Antes de empezar

1. Un ordenador o móvil con monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. La clave del monedero de fondos (solo en la página oficial).
3. El contrato del token a comprar.
4. El monedero de fondos debe cubrir reserva, importe, propina, comisión y red; con la devolución cerrada, el sistema deja además algo de SOL en las direcciones nuevas.
5. **Comisiones**: **0,001 SOL**; la guía «0,001 SOL por monedero nuevo». Propina **0,0001 / 0,0003 / 0,0008** SOL.

## Pasos

### 1. Abre la página

Abre [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

El título es «Compra con direcciones nuevas». Desactiva «Devolver al monedero principal tras la compra» para entrar en este estado.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="Página"><figcaption><p>Con la devolución desactivada, los tokens quedan en las direcciones nuevas</p></figcaption></figure>

### 2. Elige el token y el DEX

En «01 Token a comprar» indica el token; el DEX por defecto es **Pump**. Estos controles no cambian con la devolución.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Token y DEX"><figcaption><p>Indica el token; DEX muestra Pump</p></figcaption></figure>

### 3. Indica el monedero de fondos

En «02 Monedero» rellena «Clave privada» y usa «Refrescar saldo» para comprobar.

{% hint style="warning" %}
Escribe la clave solo en la página oficial. Con la devolución cerrada, las direcciones nuevas tendrán tokens y SOL reservado; guarda bien la tabla que puede descargarse en el primer «Iniciar».
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Fondos"><figcaption><p>Zona de clave; vacío muestra -- en dirección y saldo</p></figcaption></figure>

### 4. Desactiva la devolución y ajusta

En «03 Parámetros de compra» indica direcciones e importe y pon «Devolver al monedero principal tras la compra» en **cerrado**. La ayuda dice que los tokens quedan en las direcciones nuevas y aumentan los tenedores, y que el sistema reserva algo de SOL para operar o recolectar después. Elige la propina.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Parámetros"><figcaption><p>Devolución cerrada; revisa importe y propina</p></figcaption></figure>

### 5. Usa «Iniciar» para generar y confirmar

No hay botón «Generar monederos». El equivalente es «Iniciar» sin pulsar. La nota dice: la primera pulsación genera y descarga una tabla; la segunda confirma y opera. Comisión **0,001 SOL**.

La FAQ dice: ¿se guardan las claves de los monederos nuevos? / No; se generan en la página y el registro solo muestra direcciones y hashes. La nota del botón dice que la primera pulsación descarga una tabla. Guarda los archivos locales.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="Iniciar"><figcaption><p>«Iniciar» sin pulsar y la nota de generar y descargar; no se pulsa en el tutorial</p></figcaption></figure>

## Resultado y avisos

* La diferencia con ↑Makers es el interruptor de devolución.
* Con la devolución cerrada aumentan los tenedores; las direcciones nuevas conservan algo de SOL para operar o recolectar.
* La FAQ dice que no se exporta archivo de claves y la nota del botón dice que la primera pulsación descarga una tabla; guarda lo descargado.

## Preguntas frecuentes

### P: ¿Diferencia con ↑Makers?

**R:** Solo la devolución: Makers activada (tokens al principal); aquí cerrada (tokens en las nuevas). Comisión, DEX y lógica de «Iniciar» son iguales.

### P: ¿Hay «Generar monederos»?

**R:** No. Usa «Iniciar»: la primera genera y descarga, la segunda confirma y opera.

### P: ¿Se exportan las claves?

**R:** La FAQ dice que no se exporta archivo de claves; la nota del botón dice que la primera pulsación descarga una tabla. Guarda tú los archivos locales.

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
