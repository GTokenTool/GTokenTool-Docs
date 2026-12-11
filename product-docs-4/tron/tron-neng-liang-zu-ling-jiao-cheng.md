---
description: "Alquila energía de Tron por horas; suele salir más barato que quemar TRX."
---

# Alquilar energía en Tron

La herramienta de alquiler de energía de GTokenTool compra energía de Tron por horas: eliges cantidad y duración, pagas con el monedero y la energía se delega a la dirección que paga en unos **6 segundos**. Una transferencia TRC-20 consume unos 32.000 de energía y alquilarla suele salir más barato que quemar TRX.

El mínimo por pedido es de **65.000** y el máximo de **2.000.000.000** de energía; las duraciones son 15 minutos, 1 hora, 3 horas y 1 día. El precio es de mercado, con un tope de **100 sun por unidad**; si el mercado lo supera, el pedido se detiene.

## Antes de empezar

1. TronLink o cualquier monedero de navegador que inyecte el objeto de Tron.
2. TRX suficiente para el alquiler y la red; la energía se delega a la dirección que paga.
3. Calcula la energía necesaria: una transferencia TRC-20 normal ronda 32.000 y el pedido mínimo es 65.000.
4. Elige «Red principal».

## Pasos

### 1. Abre la página de alquiler

Abre [https://tron.gtokentool.com/energy](https://tron.gtokentool.com/energy).

La página muestra el precio actual de la energía, el pedido mínimo y máximo y las duraciones admitidas.

<figure><img src="../.gitbook/assets/en-tron2-energy-form.png" alt="Pedido de energía"><figcaption><p>Indica la cantidad y la duración</p></figcaption></figure>

### 2. Conecta el monedero

Pulsa «Conectar monedero» arriba a la derecha y autoriza TronLink. La energía se delega a la dirección con la que pagas; «Destino del pago» muestra la dirección de cobro del mercado y no hay que rellenarla.

### 3. Indica la cantidad

En «Cantidad a alquilar» escribe cuánta energía necesitas, entre 65.000 y 2.000.000.000 por pedido. También puedes usar los botones rápidos para sumar 65.000, 100.000 o 1.000.000.

### 4. Elige la duración

Las opciones son 15 minutos, 1 hora, 3 horas y 1 día. Alargar el plazo solo sube un poco el precio; elige según el uso real.

### 5. Revisa la cotización

Al terminar, a la derecha aparecen los datos del pedido, el importe a pagar y las «transferencias estimadas». La cotización se calcula a precio fijo; el precio de ejecución es el de mercado al hacer el pedido y está protegido por el tope de 100 sun por unidad.

Por ejemplo: 100.000 de energía durante 1 hora cuestan unos **8,75 TRX** y permiten unas 3 transferencias TRC-20 normales.

<figure><img src="../.gitbook/assets/en-tron2-energy-quote.png" alt="Cotización de energía"><figcaption><p>Datos del pedido, importe y transferencias estimadas</p></figcaption></figure>

### 6. Paga y confirma la llegada

Pulsa «Pagar ahora» y confirma la transacción en el monedero. La energía suele llegar en unos 6 segundos, y la página consulta hasta 90; en cuanto llega ya se pueden enviar transacciones.

{% hint style="info" %}
La energía es un derecho de uso comprado por un plazo fijo: caduca al vencer, no requiere staking de TRX y no tiene periodo de desbloqueo.
{% endhint %}

## Resultado y avisos

* La energía se compra a precio de mercado, con un mínimo de 65.000 por pedido y un tope de 100 sun por unidad.
* El pedido solo se crea si se puede ejecutar a la cotización; no se aceptan ejecuciones parciales y un alquiler fallido no cobra.
* La energía se delega a la dirección que paga y suele llegar en unos 6 segundos.
* Las transferencias TRC-20 consumen energía; el ancho de banda solo cubre el tamaño de la transacción, así que conviene dejar algo de TRX en el monedero.
* La energía caduca al vencer; para seguir usándola hay que hacer otro pedido.

## Preguntas frecuentes

### P: ¿Se cobra si el alquiler falla?

**R:** No. El pedido solo se crea cuando se puede ejecutar; no se aceptan ejecuciones parciales y un alquiler sin ejecución no genera coste.

### P: ¿Hay que hacer staking de TRX para alquilar energía?

**R:** No. Compras energía por un plazo fijo que caduca al vencer; no hay staking ni desbloqueo.

### P: ¿Por qué el mínimo es 65.000?

**R:** El mercado rechaza pedidos de 64.000 o menos, así que la herramienta fija el mínimo en 65.000 para no lanzar un pedido condenado a fallar.

### P: ¿Cuánto tarda en llegar?

**R:** Normalmente unos 6 segundos. La página consulta hasta 90 y avisa cuando ya se puede continuar.

### P: ¿Energía o ancho de banda?

**R:** Las transferencias TRC-20 consumen energía; el ancho de banda solo cubre el tamaño de la transacción. Si falta cualquiera de los dos, la transacción falla, así que conviene dejar algo de TRX.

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
