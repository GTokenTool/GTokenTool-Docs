---
description: Mueve de una vez la moneda nativa y los tokens de varios monederos antiguos a una dirección nueva; primero los tokens y al final la moneda nativa.
---

# Migrar activos de monedero

La migración mueve los tokens y la moneda nativa de los monederos antiguos a una dirección nueva: primero escanea los activos, revisa la lista y luego confirma la transferencia. La moneda nativa se mueve al final y se deja gas suficiente.

## Antes de empezar

1. La página de herramientas de monedero: [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. Las claves privadas de los monederos de origen, una por línea; puedes migrar varios monederos de una vez.
3. La dirección de destino: todos los activos de los monederos de origen van ahí.
4. Si los monederos de origen solo tienen tokens y no moneda nativa, prepara un monedero que adelante el gas.
5. Comisión: 0,0001 BNB por token, más el gas de la cadena.

## Pasos

### 1. Indica las claves de origen y la dirección de destino

En «Claves privadas de los monederos de origen» escribe una por línea; en «Dirección de destino», la del monedero nuevo. Las direcciones copiadas de la página de retirada de Binance, sin `0x`, también se pueden pegar.

<figure><img src="../../.gitbook/assets/wallet-migrate-form.png" alt=""><figcaption><p>Indica las claves de origen y la dirección de destino</p></figcaption></figure>

### 2. Activa el adelanto de gas si hace falta

Si los monederos de origen solo tienen tokens y no moneda nativa para el gas, activa «Un monedero adelanta el gas». Ese monedero solo envía a cada origen la moneda nativa justa; el monedero de origen firma sus propias transacciones y nunca entrega su clave privada.

### 3. Configura el escaneo y escanea

* **Mover solo valor ≥ (U)**: 0 mueve todo; los tokens sin cotización no entran en el filtro.
* **Cuánto BNB dejar en el monedero de origen**: 0 no deja nada; si quieres dejar cambio, indícalo.
* **Añadir contratos de tokens**: los tokens que el escaneo no detecte se pueden añadir pegando su contrato.
* **Incluir tokens de alto riesgo**: por defecto no se mueven los tokens basura de airdrops ni las trampas; al activarlo se mueve todo.

Pulsa «Escanear activos» y la página lista los tokens, saldos, decimales y comisión.

<figure><img src="../../.gitbook/assets/wallet-migrate-scan.png" alt=""><figcaption><p>Revisa la lista de activos tras el escaneo</p></figcaption></figure>

### 4. Revisa la lista y migra

Confirma cada activo que quieras mover; los de alto riesgo quedan excluidos por defecto, vuelve a marcarlos si los has comprobado. Después firma según lo que pida la página: primero se mueven los tokens y al final la moneda nativa.

## Resultado y avisos

* Una transacción por activo, con comisión por número de tokens; la moneda nativa se envía al final para que las anteriores puedan pagar el gas.
* El escaneo lista los tokens con los que ha tenido contacto la dirección y la lista se verifica uno a uno en la cadena; los que falten se pueden añadir con su contrato.
* Las claves privadas solo se firman en el navegador local y no se suben; usa monederos dedicados a la migración y cámbialos al terminar.
* Los tokens de alto riesgo no se mueven por defecto; si dudas de un token, prueba primero con una cantidad pequeña.

## Preguntas frecuentes

### P: ¿Cómo se descubren los activos?

**R:** Un servicio de indexación devuelve los tokens con los que ha tenido contacto la dirección y la lista se verifica uno a uno en la cadena; los que falten se pueden añadir pegando su contrato.

### P: ¿Puedo elegir qué tokens migrar?

**R:** Sí, cada fila se puede marcar; los de alto riesgo quedan excluidos por defecto hasta que los compruebes.

### P: ¿Es una transacción o varias?

**R:** Una por activo, con comisión por número de tokens; la moneda nativa se envía al final.

### P: El monedero de origen no tiene BNB para el gas.

**R:** Activa «Un monedero adelanta el gas» y usa un monedero con fondos para enviar a cada origen la moneda nativa justa.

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
