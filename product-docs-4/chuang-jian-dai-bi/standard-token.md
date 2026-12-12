---
description: "Flujo de creación de un token estándar: elegir red, conectar el monedero, rellenar nombre y suministro, desplegar; contrato sin impuesto de transacción"
---

# Token estándar

El token estándar es el tipo más usado: contrato limpio, sin impuesto de transacción ni mecanismos extra, y tras desplegarlo funciona directamente en monederos, DEX y exploradores. Admite 14 redes EVM; el formulario y los pasos son idénticos en todas y solo cambian el estándar del token y la tarifa de despliegue.

## Videotutorial

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

Si necesitas impuesto de transacción o dividendos, consulta primero [Comparativa de tipos de token](dai-bi-lei-xing.md); la lista de redes y tarifas está en [Compatibilidad multicadena](../evm/start/duo-lian-zhi-chi.md).

## Tutorial en vídeo

## Preparación

1. Un monedero EVM: MetaMask o cualquier monedero de extensión compatible con la red de destino. Los pasos de instalación están en [Cómo instalar el monedero MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Moneda nativa de la red de destino: para pagar la tarifa de despliegue y el gas on-chain. BSC usa BNB; Ethereum / Base / Arbitrum usan ETH; el resto, su moneda nativa.
3. Datos del token: nombre, símbolo, decimales (0–18, por defecto 18) y suministro total. Decimales y suministro no se pueden cambiar una vez on-chain.
4. Dirección del propietario: por defecto el monedero conectado, pero puedes cambiarla. Esa dirección será la propietaria del token.
5. Dirección del contrato: antes de desplegar, la página ya muestra la dirección por defecto; si quieres una más fácil de recordar, cámbiala por una dirección vanity antes de desplegar.

## Pasos

### 1. Elige la red y conecta el monedero

Abre la [página de creación de tokens](https://www.gtokentool.com/tokenfactory?chainId=56), elige la red en el menú superior o añade `?chainId=` a la URL para abrirla directamente.

Pulsa «Conectar monedero» arriba a la derecha, elige **Injected** (monedero de extensión como MetaMask) en la ventana y comprueba que la red del monedero coincide con la página.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Elige la red en el menú superior</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Elige Injected al conectar el monedero</p></figcaption></figure>

### 2. Elige token estándar y rellena los datos

En «Seleccionar tipo de token» pulsa **Token estándar** y rellena:

* **Nombre del token**: nombre completo que se muestra en monederos y webs de precios, por ejemplo `Ejemplo GToken`.
* **Símbolo del token**: abreviatura, por ejemplo `GTD`, normalmente 3–5 letras mayúsculas.
* **Decimales**: número de decimales, por defecto 18; 18 es lo más compatible.
* **Suministro total**: cantidad que se acuña de una vez a la dirección del propietario al desplegar.
* **Dirección del propietario**: por defecto el monedero conectado; puedes indicar otra.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Rellena los datos del token</p></figcaption></figure>

### 3. Revisa las tarifas y despliega

Baja hasta la zona «Desplegar»:

* **Dirección del contrato**: ya está generada por defecto y puedes usarla tal cual; si quieres una más fácil de recordar, pulsa «¿Quieres una dirección vanity?» y cámbiala.
* Comprueba que «Tarifa de servicio de despliegue de esta operación» coincide con la red elegida. La comisión de red del monedero se calcula aparte y depende del momento de la firma.

Pulsa «Crear token», revisa en el monedero la red, la tarifa de plataforma y el gas, confirma la transacción y espera a que se registre on-chain. Si aún no has conectado el monedero, el botón avisará de que hay que conectarlo primero.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Revisa la tarifa de plataforma y pulsa «Crear token»</p></figcaption></figure>

### 4. Después del despliegue

Cuando la transacción se confirma, la página muestra la dirección del contrato del nuevo token y el acceso a «Gestión de tokens»; allí se hacen los cambios de nombre, emisiones adicionales y demás gestiones.

Copia la dirección del contrato y búscala en el explorador de la red para ver el token y la transacción de despliegue. El token nuevo no aparece automáticamente en la lista de activos del monedero: en el monedero pulsa «Añadir token / Importar token» y pega la dirección.

## Resultado y avisos

* El despliegue está completo cuando la página muestra la dirección del contrato y esta se puede consultar en el explorador de la red.
* La tarifa de despliegue se cobra según red y tipo de token; el gas on-chain se paga aparte. El importe exacto es el de la pantalla de confirmación del monedero.
* Nombre, símbolo, decimales, suministro y dirección del contrato no se pueden cambiar una vez on-chain; revísalos antes de rellenar.
* Si el despliegue falla, no se cobra la tarifa de plataforma: los parámetros incorrectos se avisan antes de firmar y no se genera la transacción.
* Emitir el token es solo el primer paso. Para que se pueda operar, tienes que crear el pool y añadir liquidez.

## Preguntas frecuentes

### P: ¿Cuánto cuesta emitir un token estándar en BSC?

**R:** La tarifa de despliegue es 0,05 BNB, más el gas on-chain aparte; el total es el de la pantalla de confirmación del monedero. Las tarifas de otras redes están en [Compatibilidad multicadena](../evm/start/duo-lian-zhi-chi.md).

### P: ¿Cómo relleno decimales y suministro total?

**R:** En casi todos los tokens usa 18 decimales para ser compatible con monederos, DEX y exchanges; el suministro, según tu plan. Ninguno de los dos se puede cambiar tras el despliegue.

### P: ¿Se cobra la tarifa si el despliegue falla?

**R:** No. Los parámetros incorrectos se avisan antes de firmar y no se genera la transacción.

### P: ¿Se puede operar justo después de crearlo?

**R:** No. El token estándar solo queda desplegado; para operar hay que crear un pool de liquidez en un DEX.

### P: ¿Cómo subo el logo o hago open source?

**R:** Para el logo, consulta [Cómo añadir un logo a tu token](../dai-bi-zen-me-shang-tou-xiang-logo.md); para la verificación, [Open source del contrato](open-source.md).

## Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [síguenos para las últimas novedades](https://x.com/gtokentool)
* **Documentación oficial**: [consulta la documentación de GitBook](https://docs.gtokentool.com/)
* **Código abierto**: [visita el repositorio de GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriales en vídeo**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> Aviso de riesgo y exención de responsabilidad
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. El precio de los activos virtuales es muy volátil y operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**

