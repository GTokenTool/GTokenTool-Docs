---
description: "Crear tokens en cualquier cadena EVM: el monedero despliega el bytecode directamente; ideal para cadenas nuevas o poco conocidas que no están integradas en el sitio principal"
---

# Crear token en cualquier cadena

La página de creación del sitio principal solo tiene las redes más habituales. Si tu cadena no está en la lista, usa [token.gtokentool.com](https://token.gtokentool.com/): no pasa por un contrato de la plataforma, el bytecode lo despliega directamente tu monedero y sirve cualquier cadena EVM a la que puedas cambiar.

## Diferencias con la página del sitio principal

| | Crear token en cualquier cadena | Página del sitio principal |
| --- | --- | --- |
| Redes compatibles | Cualquier cadena EVM a la que llegue el monedero | Cadenas habituales ya integradas |
| Modo de token | Token estándar, token solo con impuesto | 7 tipos de token |
| Despliegue | Bytecode desplegado por el monedero | Despliegue desde la página de la plataforma |
| Ideal para | Cadenas nuevas, poco conocidas o redes de prueba | Proyectos normales en cadenas habituales |

## Preparación

1. Un monedero EVM con el RPC y el chainId de la red de destino añadidos.
2. Moneda nativa de la red de destino para pagar el despliegue y el gas. La FEE de la parte superior muestra el coste de este despliegue al conectar el monedero.
3. Datos del token: nombre, símbolo, decimales (18 por defecto), suministro total y dirección del administrador.

## Pasos

### 1. Abre la página y conecta el monedero

Abre [token.gtokentool.com](https://token.gtokentool.com/), pulsa «Conectar monedero» arriba a la derecha y cambia en el monedero a la red de destino. «Red actual» en la parte superior muestra la red del monedero.
<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>Tras conectar, la dirección aparece arriba; FEE y red actual están sobre el área de creación</p></figcaption></figure>


### 2. Elige el modo de token

- **Token estándar**: solo nombre, símbolo, decimales, suministro y propietario; contrato limpio.
- **Token solo con impuesto**: añade impuesto de marketing, impuesto de quema y monedero de marketing al token estándar.
<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>Al elegir «Token solo con impuesto» aparecen impuesto de marketing, impuesto de quema y monedero de marketing</p></figcaption></figure>


### 3. Rellena los datos del token

Rellena el nombre, símbolo, decimales, suministro total y dirección del administrador. Si eliges token solo con impuesto, rellena también el impuesto de marketing, el impuesto de quema y el monedero de marketing que recibe los impuestos.

«Parámetros open source» está plegado por defecto; ábrelo y rellénalo si quieres configurarlos a la vez.
<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Rellena nombre, símbolo, decimales, suministro y dirección del administrador</p></figcaption></figure>


### 4. Revisa las tarifas y despliega

La página muestra el coste del despliegue en el área FEE; el gas on-chain se paga aparte. Cuando todo esté revisado, pulsa «Crear token», comprueba la red y el importe en la ventana del monedero y confirma.
<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>Tras desplegar, puedes renunciar a la propiedad del contrato en «Herramientas de token»</p></figcaption></figure>


## Después del despliegue

1. Copia la dirección del contrato y revisa el nombre y el suministro en el explorador de la red de destino.
2. En el monedero pulsa «Importar token» y pega la dirección para ver el saldo.
3. Si quieres que aparezca el icono en las webs de precios, envía los datos según [Cómo añadir un logo a tu token](../dai-bi-zen-me-shang-tou-xiang-logo.md).
4. Introduce la dirección del token en «Herramientas de token» (parte inferior) para renunciar a la propiedad del contrato.
5. Para operar, crea primero liquidez; consulta [Liquidez y creación de pools](../evm/liquidity/README.md).

## Resultado y avisos

* El despliegue está completo cuando la página genera la transacción y la dirección del contrato se puede consultar en el explorador.
* La FEE es la tarifa de despliegue de la plataforma; el gas on-chain lo cobra la red aparte. La FEE de cada cadena es la que muestra la página.
* Nombre, símbolo, decimales y suministro no se pueden modificar una vez escritos en el contrato.
* Renunciar a la propiedad es irreversible; hazlo cuando estés seguro de que no cambiarás nada más.
* Emitir el token es solo el primer paso; antes de operar, crea el pool y añade liquidez.

## Preguntas frecuentes

### P: ¿Qué cadenas se pueden usar?

Cualquier red EVM que el monedero pueda añadir y seleccionar, incluidas cadenas nuevas y poco conocidas que no están en el sitio principal. Las cadenas no EVM (Solana, TON, Sui, Tron) no están en esta página; usa sus sitios correspondientes.

### P: ¿En qué se diferencia de la página del sitio principal?

El sitio principal se organiza por redes integradas y 7 tipos de token, y el despliegue lo hace la página de la plataforma. La página de cualquier cadena solo tiene dos modos (estándar y solo con impuesto) y el bytecode lo despliega el monedero, lo que encaja mejor con cadenas nuevas.

### P: ¿Cuánto cuesta?

El área FEE muestra el coste del despliegue al conectar el monedero; el gas on-chain lo cobra la red y se calcula aparte.

### P: ¿Puedo cambiar el nombre o el suministro después de desplegar?

No. Nombre, símbolo, decimales y suministro no se pueden modificar una vez escritos en el contrato; asegúrate antes de enviar.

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
