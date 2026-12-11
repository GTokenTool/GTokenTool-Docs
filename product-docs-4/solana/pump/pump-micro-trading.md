---
description: "Compra continua de importes pequeños con monederos importados en pump.fun, con control de rango, orden e intervalo."
---

# Microvolumen en Pump

El «microvolumen» usa monederos importados para hacer compras pequeñas repetidas del token elegido. Puedes definir el rango por compra, el intervalo, el orden de monederos y si limitas las rondas. Que aparezca en la portada de Pump lo decide la plataforma; la herramienta no garantiza exposición. Mantén la página abierta.

## Videotutorial

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), en **Solana Mainnet**.
2. La dirección de un token aún operable en el centro elegido (por defecto **Pump**; el desplegable incluye Raydium, PumpSwap, BonkFun, etc.).
3. Los monederos para el volumen, cada uno con su importe, red y comisión por operación.
4. **Comisión (manda la página)**: **0,001 SOL por operación**, descontada con la compra y pagada por el monedero que ejecuta.

## Pasos

### 1. Abre la página

Abre [https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

El título es «Microvolumen». Pulsa **Connect**.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Página"><figcaption><p>Sin conectar: token, monederos, ajustes y registro vacío</p></figcaption></figure>

### 2. Elige el token y la plataforma

En «01 Token» indica la dirección y confirma la plataforma (la captura usa **Pump**). El desplegable incluye Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora y Orca. Si el token ya salió de la curva, la página puede no continuar; elige la plataforma real.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="Token"><figcaption><p>Indica el token y confirma la plataforma (ejemplo, Pump)</p></figcaption></figure>

### 3. Importa los monederos

En «02 Lista de monederos» pulsa «Importar monedero». Vacío avisa. La tabla muestra #, dirección, saldo SOL, número de operaciones y acciones. El resumen da direcciones, saldo SOL y saldo GTOKENTOOL.

{% hint style="warning" %}
No pegues claves en chats. Tras importar, refresca; si el saldo es menor que el importe más la reserva, el monedero puede omitirse.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Monederos"><figcaption><p>Importa los monederos para el volumen; vacío si no hay</p></figcaption></figure>

### 4. Configura los parámetros

En «03 Ajustes» (con la tarea parada):

* **Importe por compra**: rango (ejemplo 0,01–0,02); iguales = fijo. Puedes activar «aleatorio».
* **Intervalo (s)**
* **Orden de monederos**: «secuencial» o «aleatorio»
* **Gas**: «por defecto», «rápido», etc.
* **Rondas**: cerrado = sigue hasta parar; abierto = se detiene al llegar

Sin conectar, el botón es **Connect**; al conectar y marcar monederos, empieza. La comisión es **0,001 SOL por operación**. Para cambiar parámetros, detén y vuelve a empezar.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="Ajustes"><figcaption><p>Importe, intervalo, orden, gas y rondas; 0,001 SOL por operación</p></figcaption></figure>

### 5. Consulta el registro

El registro está en 0 sin ejecutar. Vacío indica que cada ejecución aparecerá con monedero, hora y hash.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Registro"><figcaption><p>Vacío al empezar; luego muestra hora, monedero y hash</p></figcaption></figure>

## Resultado y avisos

* Cada operación es real; cerrar o refrescar la página interrumpe el bucle.
* La página indica que las órdenes desde unos 0,01 SOL tienen más probabilidad de aparecer en la portada de Pump, sin garantía.
* Si una falla, normalmente solo afecta a esa; el bucle sigue tras el intervalo. Los monederos sin saldo pueden omitirse.
* Los monederos los financias tú, pero en la cadena pueden agruparse.

## Preguntas frecuentes

### P: ¿Garantiza aparecer en la portada de Pump?

**R:** No. El orden lo controla Pump; las compras pequeñas solo aumentan la actividad pública.

### P: ¿Coste real por operación?

**R:** 0,001 SOL de comisión más red y prioridad; el SOL comprado se convierte en tokens; lo que se consume son comisiones y slippage.

### P: ¿Qué pasa si no hay saldo?

**R:** La guía dice que se omite y se sigue con el siguiente, sin interrumpir la ronda.

### P: ¿Se sube la clave?

**R:** La página indica que el monedero importado se decodifica y firma en el navegador y solo sube la transacción firmada. Haz copia y no la envíes a nadie.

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
