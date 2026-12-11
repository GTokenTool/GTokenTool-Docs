---
description: "Genera muchos monederos de Tron (dirección + clave privada) en tu navegador y exporta la lista a XLSX."
---

# Generar monederos de Tron en lote

La herramienta de generación en lote de GTokenTool crea de una vez varias direcciones y claves privadas de Tron: indicas la cantidad, pulsas «Generar» y el par de claves se crea en el navegador; la tabla muestra dirección y clave, y se exporta entera a XLSX. Sirve para preparar monederos secundarios antes de un envío o una recolección en lote.

No hay límite de cantidad por generación; cuanto más grande, más tarda. Los monederos nuevos empiezan con **0 TRX y 0 de energía**, así que hay que transferirles TRX antes de operar.

## Antes de empezar

1. Conviene desconectar la red antes de generar, para reducir la exposición de las claves.
2. Decide la cantidad; no hay tope por generación, pero cuanto más grande, más tarda; si la página se atasca, genera por lotes.
3. Prepara un lugar sin conexión (USB, ordenador offline); el archivo exportado es texto plano.
4. Ten claro que el archivo exportado equivale al control de los monederos: quien lo tenga puede usar los fondos de esas direcciones.

## Pasos

### 1. Abre la página de generación

Abre [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet).

La página no requiere conectar monedero; basta con indicar la cantidad.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Generar monederos en lote"><figcaption><p>Generación de monederos en lote</p></figcaption></figure>

### 2. Indica la cantidad

En «Cantidad de monederos» escribe cuántos quieres; no hay tope por generación.

### 3. Pulsa generar

Pulsa «Generar» y el par de claves se crea en la página con números aleatorios locales, por la misma ruta secp256k1 que usa TronWeb, sin subir nada al servidor. Durante el proceso se muestra «Generando… x / total» y una barra de progreso; si son muchos, puedes pulsar «Detener» y los ya generados se conservan. Al terminar, la tabla lista la dirección y la clave de cada monedero.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Resultado"><figcaption><p>Resultado (las claves están ocultas)</p></figcaption></figure>

### 4. Exporta o copia

* **Descargar**: exporta todo el resultado a XLSX con dos columnas, dirección y clave privada.
* **Copiar una dirección**: pulsa la celda de la dirección de una fila y se copia solo esa.

### 5. Guarda sin conexión

El contenido exportado es texto plano: guárdalo como si fuera efectivo, en un dispositivo offline, y no lo envíes por mensajería ni a la nube; importa en la herramienta solo los monederos que vayas a usar ya.

{% hint style="warning" %}
El servidor no guarda nada relacionado con estos monederos. Si el archivo se pierde o se filtra, no se puede recuperar ni retirar; haz copia de seguridad antes de usarlo.
{% endhint %}

## Resultado y avisos

* Las direcciones y claves se generan en tu navegador; la plataforma no recibe las claves.
* El XLSX exportado es texto plano con dos columnas; tener el archivo equivale a controlar los activos de esas direcciones.
* Los monederos nuevos empiezan con 0 TRX y 0 de energía; hay que transferirles TRX para enviar o pagar comisiones.
* No hay tope por generación; cuanto más grande, más lento y más memoria; si la página se atasca, genera por lotes.
* El proceso muestra progreso y se puede detener; los monederos ya generados se conservan y se pueden exportar.
* Conviene desconectar la red al generar y guardar sin conexión al terminar.

## Preguntas frecuentes

### P: ¿Los monederos son realmente míos?

**R:** Sí. El par de claves se crea en tu navegador y nunca sale de él; quien tenga el archivo exportado controla los activos de esas direcciones.

### P: ¿Se puede recuperar el archivo si lo pierdo?

**R:** No. El servidor no guarda nada de estos monederos; si se pierde el archivo, se pierden los monederos.

### P: ¿Tienen saldo los monederos nuevos?

**R:** No. Empiezan con 0 TRX y 0 de energía; hay que transferirles TRX antes de enviar.

### P: ¿Cuántos puedo generar de una vez?

**R:** No hay tope por generación. Cuanto más grande, más lento y más memoria; si la página se atasca, genera por lotes.

### P: ¿Se suben las claves al servidor?

**R:** No. El par de claves se genera en la página; el servidor no participa ni guarda las claves.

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
