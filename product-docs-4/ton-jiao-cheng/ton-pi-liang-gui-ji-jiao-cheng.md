---
description: Reúne en una sola dirección el TON o los Jetton de varios monederos de TON.
---

# Recolección en lote en TON

La herramienta de recolección en lote reúne el TON o los Jetton de varios monederos en una sola dirección: pegas la frase semilla o la clave privada de los monederos de origen, fijas el destino y el importe, y la herramienta firma y envía uno a uno en local. Sirve para recuperar el saldo de monederos secundarios en el principal.

Cada página procesa hasta **200** monederos; cada monedero recolectado con éxito cuesta **0,02 TON** de comisión de plataforma, y el presupuesto de red es de unos **0,001 TON por monedero**. Las claves privadas solo se usan en la memoria de la página para firmar en local y no se suben.

## Antes de empezar

1. Una dirección TON que reciba los activos.
2. Las frases semilla o claves privadas de origen, una por línea; usa solo monederos temporales, no la clave de tu monedero principal.
3. Deja algo de TON en cada monedero de origen para la red; al recolectar TON la herramienta reserva algo de gas.
4. Si recolectas Jetton, el contrato principal del token; si recolectas TON, déjalo vacío.

## Pasos

### 1. Abre la página de recolección

Abre [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection).

La recolección no requiere conectar el monedero principal: los activos vienen de las claves que pegas y el destino se indica aparte.

<figure><img src="../.gitbook/assets/ton-batch-collect-open-2026-12.png" alt="Configuración de recolección"><figcaption><p>Entrada a la configuración de recolección</p></figcaption></figure>

### 2. Configura el destino

* **Dirección del contrato del token**: vacío para TON; con un Jetton, ese token.
* **Recolectar en**: la dirección que recibe; todos los monederos de origen envían ahí.
* **Cuánto enviar por monedero**: vacío significa **todo el saldo**; también puede ser una cantidad fija.
* **Activo a recolectar**: la página indica si es TON o un Jetton y la comisión estimada.

Al recolectar TON, la comisión de plataforma y el gas se descuentan del monedero de origen; con recolección total, la última transacción se lleva el resto y el saldo final queda en 0.

<figure><img src="../.gitbook/assets/ton-batch-collect-target-2026-12.png" alt="Configurar el destino"><figcaption><p>Recuadro: indica la dirección de recolección</p></figcaption></figure>

### 3. Importa los monederos de origen

En «Importar monederos de origen» pega frases semilla o claves privadas, una por línea. Las claves solo viven en la memoria de la página para firmar en local; no se suben, no se guardan y no se envían a ningún servidor.

Tras importar, la página muestra «N monederos reconocidos» y «N ejecutables», y lista dirección, versión de monedero y saldo uno a uno. La captura solo muestra el resultado y la lista, sin frases semilla.

Los monederos nuevos pueden aparecer como «no activados»: la primera recolección los despliega y activa, y necesitan TON para el despliegue y el gas; la página indica el saldo mínimo.

<figure><img src="../.gitbook/assets/ton-batch-collect-wallets-2026-12.png" alt="Importar monederos"><figcaption><p>Recuadro: reconocidos/ejecutables; abajo, la lista</p></figcaption></figure>

### 4. Revisa las comisiones e inicia

* **Comisión**: 0,02 TON por monedero recolectado con éxito;
* **Presupuesto de red**: unos 0,001 TON por monedero;
* Solo los monederos recolectados con éxito pagan comisión; las direcciones anómalas no se cobran.

Revisa la dirección de destino, el número de monederos ejecutables y el total de comisiones, y pulsa «Iniciar recolección». La herramienta firma y envía uno a uno y al terminar muestra el resultado de cada monedero.

<figure><img src="../.gitbook/assets/ton-batch-collect-ready-2026-12.png" alt="Iniciar recolección"><figcaption><p>Recuadro: revisa las comisiones y pulsa «Iniciar recolección»</p></figcaption></figure>

## Resultado y avisos

* Si la página muestra éxito y el saldo del destino aumenta, ese monedero se ha recolectado.
* Cada página procesa hasta 200 monederos; si hay más, hazlo por tandas.
* Cada monedero recolectado con éxito cuesta 0,02 TON de comisión; el gas va aparte y los fallidos no se cobran.
* Tras una recolección total de TON el monedero de origen queda en 0; si quieres conservar gas, indica una cantidad fija en «Cuánto enviar por monedero».
* Las claves solo se usan en local, pero conviene operar con monederos temporales y probar primero con unos pocos.

## Preguntas frecuentes

### P: ¿Se suben las claves privadas?

**R:** No. Solo están en la memoria de la página para firmar en local; no se suben, no se guardan y no se envían a ningún servidor.

### P: ¿Por qué fallan algunos monederos?

**R:** Lo habitual es que no haya saldo para la comisión y el gas, que la dirección o la clave tengan un formato incorrecto o que la red esté congestionada. Corrige las direcciones anómalas y reintenta.

### P: ¿Para qué son los 0,02 TON?

**R:** Es la comisión por cada monedero recolectado con éxito; el gas va aparte y los fallidos no se cobran.

### P: ¿Se puede dejar algo de saldo en el origen?

**R:** Sí. Indica una cantidad fija en «Cuánto enviar por monedero» y la herramienta solo envía esa cantidad; el resto se queda.

### P: ¿Recolectar Jetton se lleva también el TON?

**R:** No se lleva el TON como activo, pero cada monedero de origen necesita TON para pagar el gas.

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
