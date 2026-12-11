---
description: "Consulta los bloqueos de tokens y de LP creados por tu monedero: desbloquear, ampliar el plazo y añadir cantidad."
---

# Mis bloqueos: desbloquear, ampliar y añadir

Los bloqueos de tokens y de LP aparecen en «Mis bloqueos» al crearse. Aquí se reúnen todos los registros de un monedero; la cantidad bloqueada, la desbloqueada, la fecha y el estado se leen directamente del contrato en la cadena.

## Antes de empezar

1. Un monedero EVM ([cómo instalar MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
2. Conecta el mismo monedero con el que creaste el bloqueo y cambia a la red correspondiente.
3. Los registros se cuentan por monedero y por cadena: con otro monedero u otra red no aparecen.

## Pasos

### 1. Abre la página y conecta el monedero

Abre [https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56), conecta el monedero con el que creaste el bloqueo y elige la red correspondiente.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Mis bloqueos: tokens y LP juntos</p></figcaption></figure>

La lista muestra tanto bloqueos de tokens como de LP, con el número de registro, el tipo, la dirección del token o LP, el nombre del bloqueo, la cantidad bloqueada, la desbloqueada, la fecha y el estado.

Si la lista está vacía, confirma que conectaste el monedero con el que creaste el bloqueo y que la red de arriba a la derecha es la correcta.

### 2. Busca un registro

Pega la dirección completa del token o del LP en el buscador y pulsa «Buscar» para ver solo los bloqueos de ese token o LP. Pulsa «Volver a todos» para recuperar la lista completa.

### 3. Desbloquear

Cuando llega la fecha, el estado del registro pasa a desbloqueable. Pulsa «Desbloquear» en esa fila y confirma en el monedero; los tokens o LP vuelven al monedero actual.

Antes del vencimiento no aparece la opción de desbloquear, y el contrato no permite hacerlo anticipadamente.

### 4. Ampliar el plazo

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>Pulsa «Ampliar el plazo» e indica una fecha posterior</p></figcaption></figure>

En el lado derecho del registro, pulsa «Ampliar el plazo» y elige una fecha posterior a la actual. Al confirmar, la cantidad no cambia; solo se retrasa el desbloqueo.

### 5. Añadir cantidad

Pulsa «Añadir cantidad» en el lado derecho del registro e indica la nueva cantidad total. La diferencia hay que aprobarla antes de bloquearla. Al confirmar, la fecha no cambia; solo aumenta la cantidad.

El contrato solo permite aumentar; si indicas menos que la cantidad actual, se rechaza.

## Resultado y avisos

* Al desbloquear un bloqueo de tokens, los tokens vuelven al monedero y ya se pueden transferir o vender.
* Al desbloquear un bloqueo de LP, recibes los LP tokens; para retirar la liquidez hay que hacerlo en el DEX correspondiente.
* Ampliar el plazo y añadir cantidad solo van hacia arriba: no se puede desbloquear antes ni reducir la cantidad.
* Cada paso cuesta gas; el estado y las cantidades se leen del contrato en la cadena.

## Preguntas frecuentes

### P: No veo mi token bloqueado en la lista.

**R:** Confirma que conectaste el monedero con el que creaste el bloqueo y que la red es la correcta. Los registros se cuentan por monedero y por cadena: con otro monedero u otra red no aparecen.

### P: ¿Se puede desbloquear antes?

**R:** No. La fecha está escrita en el contrato de lock y no se puede retirar antes.

### P: ¿Puedo vender justo después de desbloquear?

**R:** Al desbloquear un bloqueo de tokens, los tokens vuelven al monedero y puedes transferirlos o venderlos con normalidad; al desbloquear un bloqueo de LP recibes LP tokens y para retirar la liquidez hay que hacerlo en el DEX.

### P: ¿Se puede reducir la cantidad bloqueada?

**R:** No. El contrato solo admite añadir, nunca reducir; el plazo también solo se puede ampliar.

### P: ¿Cómo demuestro a la comunidad que la liquidez está bloqueada?

**R:** Comparte con la comunidad la dirección del contrato de lock o el hash de la transacción; la fecha y la cantidad se pueden comprobar públicamente en el explorador de bloques.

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
