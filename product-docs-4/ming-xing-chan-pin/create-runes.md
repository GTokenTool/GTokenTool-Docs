---
description: "Lanza una emisión a precio fijo con acuñación por transferencia, o reservada a monederos de Binance AI."
---

# Crear un lanzamiento (runes / inscripciones)

Un lanzamiento (también llamado runes o inscripciones) es una emisión «transferir es acuñar»: el usuario envía moneda nativa a la dirección del contrato y el contrato le entrega los tokens al momento según «precio unitario × unidades», sin aprobación ni una segunda transacción.

La herramienta de lanzamientos de GTokenTool convierte el proceso en un formulario: indicas el token, el precio unitario, las unidades por lote y la dirección de cobro, y despliegas. Admite **lanzamiento normal** y **exclusivo de Binance AI**, con límites opcionales de suministro total y por dirección.

Admite dos formas de participación: el **lanzamiento normal** está abierto a cualquier monedero; el **exclusivo de Binance AI** solo acepta monederos con un Binance Agent ID, y la web solo ofrece una instrucción para copiar a Binance AI. Por ahora solo está en la red principal y la de prueba de BNB Chain.

## Antes de empezar

1. Un monedero EVM ([cómo instalar MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) con algo de moneda nativa para la comisión de despliegue y el gas.
2. El token ERC-20 que vas a emitir, con suficiente cantidad en el monedero creador:
   * El lanzamiento entrega tokens según las unidades que acuñe cada usuario, así que el creador debe aprobar el token al contrato que se va a desplegar.
   * Se recomienda preparar «suministro total × unidades por lote»; si no fijas un total, prepara al menos lo que se vaya a vender.
3. El trading del token debe estar cerrado. Si no, un usuario puede comprar en el pool con los tokens del lanzamiento y volver a participar para arbitrar.
4. La propiedad del token no puede estar renunciada, o el contrato podría no poder entregar los tokens.

## Pasos

### 1. Conecta el monedero y elige la red

Abre [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56) y conecta el monedero arriba a la derecha. La red de la parte superior es la cadena del despliegue; al cambiarla cambian la comisión y las funciones disponibles.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Rellena los parámetros del lanzamiento</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Elige el modo exclusivo de Binance AI</p></figcaption></figure>

### 2. Rellena los parámetros

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Indica token, precio unitario, unidades por lote y dirección de cobro</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Lanzamiento normal o exclusivo de Binance AI</p></figcaption></figure>

Con BNB Chain como ejemplo, rellena:

* **Dirección del token (en BNB)**: el contrato ERC-20 que vas a emitir. Al indicarlo, la página lee nombre, símbolo y decimales.
* **Precio unitario**: cuánto BNB paga el usuario por una unidad.
* **Unidades por lote**: cuántos tokens corresponden a una unidad. Se calcula con los decimales; por ejemplo, con 18 decimales, `10000` significa 10.000 por unidad.
* **Dirección de cobro**: el BNB que pagan los usuarios al acuñar entra en tiempo real en esta dirección.

### 3. Ajustes avanzados (opcional)

Al activar «Avanzado: total y límite por dirección» puedes limitar:

* **Suministro total (unidades)**: cuántas unidades se pueden acuñar en total.
* **Límite por dirección (unidades)**: cuántas unidades puede acuñar cada dirección como máximo, para que una sola no se lleve todo.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Fija el total y el límite por dirección</p></figcaption></figure>

### 4. Revisa las comisiones y crea

Al pie de la página aparecen:

* **Comisión de despliegue**: en la moneda de la cadena actual; manda lo que muestre la página.
* **Comisión de plataforma**: un 2 % sobre las ventas del lanzamiento.
* **Tokens a preparar**: calculados según el total y las unidades por lote.

Revisa todo y pulsa «Confirmar creación»; paga la comisión de despliegue y el gas en el monedero. Cuando termine, el lanzamiento abre la acuñación de inmediato.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Revisa la comisión y envía; confirma en el monedero</p></figcaption></figure>

## Resultado y avisos

* Cada lanzamiento tiene su propia página de detalle; puedes enviar el enlace a los usuarios para que participen.
* En [Mis lanzamientos](https://www.gtokentool.com/createInscription/list?chainId=56) puedes ver el progreso de venta y «Cerrar acuñación» o «Abrir acuñación» cuando quieras. Al cerrarla no se aceptan nuevas acuñaciones; los tokens ya entregados no se ven afectados.
* Todos los proyectos aparecen en la [lista de lanzamientos](https://www.gtokentool.com/fwlist), y los usuarios pueden buscarlos por la dirección del token.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>Gestiona el estado de acuñación en «Mis lanzamientos»</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>Lista de lanzamientos</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>Página de detalle que ve el usuario</p></figcaption></figure>

## Preguntas frecuentes

### P: ¿Lanzamiento, runes e inscripción son lo mismo?

**R:** En esta plataforma son el mismo tipo de producto: precio fijo y acuñación por transferencia. La página lo llama «lanzamiento»; los usuarios veteranos también dicen «runes» o «inscripción».

### P: ¿El dinero que pagan los usuarios pasa por la plataforma?

**R:** No. La moneda nativa que pagan al acuñar entra en tiempo real en tu dirección de cobro; la plataforma solo cobra un 2 % sobre las ventas.

### P: ¿Se pueden cambiar el precio, las unidades o el total después?

**R:** No. Estos parámetros están en el contrato; después de crear solo se puede abrir o cerrar la acuñación. Para cambiarlos hay que crear otro lanzamiento.

### P: ¿Por qué hay que cerrar el trading del token?

**R:** El contrato emite a precio fijo. Si el token ya cotiza en un pool, un usuario puede comprar en el pool y luego participar, o volcar al pool los tokens del lanzamiento para arbitrar, y el precio fijo pierde sentido.

### P: ¿Qué diferencia hay entre el lanzamiento normal y el exclusivo de Binance AI?

**R:** En el normal, cualquier monedero puede participar con una transferencia; el exclusivo de Binance AI, a nivel de contrato, solo acepta monederos con Binance Agent ID, y la web solo ofrece una instrucción para copiar a Binance AI, sin botón de acuñación directa.

### P: ¿Por qué falla la creación?

**R:** Lo habitual es que falte moneda nativa para la comisión, que no haya saldo o aprobación suficiente del token, que el token siga siendo transferible o que la dirección no sea un ERC-20. La página indica el motivo antes de enviar.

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
