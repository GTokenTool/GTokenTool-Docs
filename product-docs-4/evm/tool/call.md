---
description: Pega la dirección del contrato y su ABI para leer y escribir cualquier método, una vez o repetido.
---

# Llamadas a contratos: pega el ABI y opera cualquier contrato

Pega la dirección del contrato y el ABI; la página lista automáticamente todos los métodos de lectura y escritura según el ABI. Los de lectura se ejecutan rellenando los parámetros, sin firma; los de escritura admiten número de ejecuciones e intervalo: 1 es una llamada única y N repite la llamada N veces en orden.

## Antes de empezar

1. Abre la herramienta de llamadas: [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56) y cambia la barra superior a la red del contrato.
2. Prepara la dirección del contrato y el **ABI en formato JSON**: en la pestaña Contract del explorador se puede copiar entero; no modifiques el formato a mano.
3. Los métodos de solo lectura no necesitan monedero; los de escritura requieren conectar el monedero (confirmación por transacción) o pegar una clave privada local (sin confirmar una a una), además de moneda nativa para el gas.

## Pasos

### 1. Indica dirección y ABI y pulsa analizar

En la tarjeta «Contrato y ABI», rellena la dirección, pega el ABI y pulsa «Analizar ABI». Si sale bien, debajo aparece «Métodos de lectura: X · Métodos de escritura: Y»; los contratos analizados quedan en el desplegable «Contratos guardados» del navegador local para la próxima vez.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>Pega el ABI y obtén el número de métodos de lectura y escritura</p></figcaption></figure>

### 2. Elige el método

La tarjeta «Seleccionar método» separa los de lectura y los de escritura; los botones muestran la firma completa, por ejemplo `balanceOf(address)` o `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Métodos de lectura y escritura en dos grupos</p></figcaption></figure>

### 3. Rellena los parámetros y lee

Al elegir un método de lectura, rellena los parámetros según los campos (los arrays separados por comas) y pulsa «Leer». El resultado aparece en «Resultado»: «Total 1 vez: 1 correcta · 0 fallidas», y debajo el número de ejecución, el estado y el valor devuelto.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>Tras leer balanceOf, devuelve el uint256 original</p></figcaption></figure>

El valor devuelto es el valor en cadena sin convertir por decimales: el saldo ERC-20 hay que dividirlo por `10^decimals`; el número de la imagen, dividido por 10^18, es la cantidad de tokens.

### 4. Métodos de escritura: número de veces e intervalo

Al elegir un método de escritura aparece la tarjeta «Modo de llamada»: «Número de llamadas», 1 para una sola y hasta 50; «Intervalo por ronda (ms)», 0 para empezar en cuanto termina la anterior y máximo 60000 ms. La firma se elige entre «Monedero conectado (confirmación por transacción)» o «Clave privada local (sin confirmación por transacción)».

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Los métodos de escritura admiten veces, intervalo y forma de firma</p></figcaption></figure>

Antes de escribir puedes pulsar «Llamada estática (sin gas)» para ejecutar una vez y obtener el valor devuelto o el motivo exacto del fallo; si todo está bien, pulsa «Enviar transacción» o «Repetir N veces». Pulsar «Detener» durante el bucle solo afecta a las rondas siguientes; las transacciones ya enviadas no se pueden retirar.

## Resultado y avisos

* Cada ronda espera el recibo de la anterior antes de enviar la siguiente, en el mismo orden que la cadena; si una falla, por defecto se detiene de inmediato, y se puede marcar «Continuar tras un fallo» para completar todas.
* El número de llamadas es como máximo 50 y el intervalo máximo 60000 ms; los valores fuera de rango se bloquean al pulsar el botón.
* La clave privada solo se firma en la memoria de esta página: no se sube ni se guarda en el almacenamiento local y se borra al refrescar. Para bucles, usa solo un monedero temporal dedicado a esta operación.
* Si el método es `payable`, «Moneda nativa por ronda» se envía con cada transacción; el total (veces × importe) se descuenta del saldo.
* Los métodos de lectura son siempre de una sola ejecución, sin veces ni intervalo, y no consumen gas.

## Preguntas frecuentes

### P: ¿Se puede llamar a un contrato no verificado?

**R:** Sí. La herramienta solo usa el ABI y no exige que el contrato esté verificado; si el ABI no coincide con los métodos reales, la llamada falla.

### P: ¿Por qué el resultado es una cadena larga de números?

**R:** Es el valor `uint256` original. Los saldos y suministros hay que convertirlos según los decimales del token (normalmente 18).

### P: ¿Las 50 rondas se envían a la vez?

**R:** No. Cada ronda espera el recibo de la anterior y se ejecuta según el nonce; el intervalo controla la espera entre rondas.

### P: ¿Se sube la clave privada si la pego?

**R:** No. Solo se firma en el navegador, no se sube ni se guarda, y desaparece al refrescar o cerrar la página; no uses un monedero con fondos grandes.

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
