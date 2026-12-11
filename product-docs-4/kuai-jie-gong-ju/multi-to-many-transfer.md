---
description: "Transferencia EVM de muchos a muchos: cada monedero emisor se empareja con un destinatario, con firma local y envío transacción a transacción."
---

# Transferencia de muchos a muchos

La transferencia de muchos a muchos no hace que un monedero envíe a toda la lista, sino que empareja «el primer monedero emisor con la primera dirección, el segundo con la segunda», fila a fila. Cada pareja la firma y la envía su propio monedero de origen, con un importe común o importes y ritmo por pareja. Sirve para repartir el saldo de varios monederos según una lista.

## Antes de empezar

1. La página de muchos a muchos: [https://www.gtokentool.com/sendertoken/many-to?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56).
2. Las claves privadas de los monederos emisores, una por línea, con saldo para «importe + comisión + gas» en cada uno.
3. Las direcciones de destino, una por línea, con el mismo número de filas que de claves: la primera clave corresponde a la primera dirección.
4. Si envías un token, su contrato ERC-20 / BEP-20; si dejas la dirección vacía, se envía la moneda nativa de la cadena actual.
5. Esta herramienta no requiere conectar un monedero del navegador: firma con las claves privadas que pegas.
6. La comisión se cobra por pareja de monederos; en BNB Chain la página muestra 0,0005 BNB por pareja. Al cambiar de cadena se cobra en su moneda nativa; manda la línea de comisión del pie de página.

## Pasos

### 1. Rellena las claves emisoras y las direcciones de destino

Abre la página y confirma que la red de arriba a la derecha es BNB Chain (también puedes entrar con `?chainId=56`). Si dejas vacía la dirección del token, se envía BNB; si indicas un contrato, se envía ese token.

A la izquierda, «Direcciones emisoras (claves privadas)»: una clave por línea. A la derecha, «Direcciones de destino»: una dirección por línea; ambas se emparejan por fila. Si hay muchos monederos, pulsa «Subir archivo de parejas»; el CSV lleva una pareja «clave, dirección» por línea y el importe es opcional. Si no sabes el formato, pulsa «Descargar plantilla».

Al salir del campo se eliminan los duplicados y debajo aparece «Monederos emisores: N / Direcciones: N»; los dos números deben coincidir para pasar al siguiente paso.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Rellena las claves y las direcciones por fila y pulsa «Siguiente» (las claves están ocultas)</p></figcaption></figure>

### 2. Elige el modo de importe y el intervalo

Pulsa «Siguiente» para ir a la página de confirmación. Los cuatro números de arriba te dan el total: activo, parejas, total a transferir y gas estimado.

* **Importe**: fijo, todo el saldo, saldo restante fijo, aleatorio por rango o personalizado por fila. Con «todo el saldo», la moneda nativa descuenta antes la comisión y el gas; con «personalizado por fila», se rellena en la columna «Cantidad» de la tabla.
* **Intervalo entre envíos**: sin intervalo, fijo o aleatorio. Sin intervalo, se lanzan hasta 5 monederos emisores a la vez por lote; con intervalo, se espera a confirmar una transacción antes de enviar la siguiente.

La tabla detalla «monedero emisor / saldo / destino / cantidad» por pareja; si el saldo no cubre importe, comisión y gas, la cantidad se marca en rojo y debajo se indica el motivo. El icono de refresco junto a «Saldo» vuelve a leerlo.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>Confirmación: modo de importe, intervalo y tabla por pareja</p></figcaption></figure>

### 3. Revisa la comisión y envía

Abajo aparece la comisión de la cadena actual; por ejemplo, en BNB Chain «Comisión: 0,0005 BNB por pareja», así que 3 parejas son 0,0015 BNB. Revísala y pulsa «Enviar transacciones».

Al enviar, la clave del monedero de origen firma en local y difunde directamente, sin confirmar una a una en el monedero del navegador. Puedes pulsar «Detener» a mitad: solo se detienen las parejas pendientes, y las fallidas se pueden reintentar por separado; el resultado se puede exportar a CSV para conciliar.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>La comisión por pareja aparece al pie de la página; revísala antes de enviar</p></figcaption></figure>

## Resultado y avisos

* Cada pareja transfiere primero el activo al destinatario y luego paga la comisión en una transacción aparte (si la comisión de la cadena es 0, solo hay transferencia); el gas de ambas lo paga el monedero de origen.
* Si la comisión no se paga pero el activo ya salió, la tabla de resultados marca «comisión no enviada»; paga solo esa transacción y no repitas la pareja completa.
* Un mismo monedero emisor no puede repetirse: al ir en paralelo chocarían los nonces. Si un monedero debe enviar a varias direcciones, usa la transferencia en lote normal.
* Para enviar ERC-20 no hace falta aprobar (approve): el token va del monedero de origen directamente al destinatario.
* Las claves privadas solo viven en la memoria de esta pestaña para firmar en local; no se suben ni se guardan en el borrador del formulario.
* Con «todo el saldo» en la moneda nativa se reserva espacio para la comisión y el gas, así que el monedero no se queda sin poder enviar.

## Preguntas frecuentes

### P: ¿En qué se diferencia del envío en lote normal?

**R:** El envío en lote normal es un monedero a muchas direcciones; en muchos a muchos, cada monedero emisor corresponde solo a su destinatario, y cada envío sale de una dirección distinta.

### P: ¿Se suben o se guardan las claves privadas?

**R:** No. Solo están en la memoria de la pestaña actual para firmar en local; no se suben al servidor ni se guardan en el borrador del formulario.

### P: ¿Hay que aprobar antes para enviar USDT u otros tokens?

**R:** No. El token va del monedero de origen directamente al destinatario, sin aprobación; basta con que cada monedero de origen tenga la moneda nativa para la comisión y el gas.

### P: Si falla una pareja, ¿afecta a los demás monederos?

**R:** No. Las demás parejas siguen enviándose y la tabla muestra éxito, fallo y pendiente por separado; «Reintentar» solo reenvía las incompletas y no repite las que ya salieron.

### P: ¿Cómo se calcula la comisión?

**R:** Por pareja, sin descuento por volumen: en BNB Chain, 0,0005 BNB por pareja; además, cada pareja paga el gas de sus dos transacciones desde el monedero de origen.

### P: ¿Qué cadenas admite?

**R:** Todas las EVM del menú de red de arriba a la derecha: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer, etc. La comisión se cobra en la moneda nativa de cada cadena; al cambiar de red, manda la línea del pie de página.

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
