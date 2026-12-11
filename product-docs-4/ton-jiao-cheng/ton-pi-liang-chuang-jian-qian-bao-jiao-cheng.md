---
description: Genera en el navegador direcciones y claves privadas de monederos TON V4R2 en lote y exporta a Excel.
---

# Crear monederos en lote en TON

La herramienta de creación en lote sirve para generar a la vez varias direcciones y claves privadas de TON: indicas la cantidad, pulsas «Generar monederos», el par de claves se crea en el navegador, el proceso muestra progreso en tiempo real y se puede detener, y el resultado se exporta entero a Excel. Sirve para preparar monederos secundarios antes de un envío o una recolección en lote.

No hay límite de 500; volver a generar sustituye la tabla actual, no acumula. Los monederos nuevos empiezan con 0 TON y hay que transferirles TON antes de operar.

## Antes de empezar

1. Conviene desconectar la red antes de generar, para reducir la exposición de las claves.
2. Decide la cantidad; no hay tope fijo, pero mejor probar con pocos y generar miles en varias rondas exportando cada una.
3. Prepara un lugar sin conexión (USB, ordenador offline); el Excel exportado es texto plano.
4. Ten claro que el archivo exportado equivale al control de los monederos: quien lo tenga puede usar los fondos de esas direcciones.

## Pasos

### 1. Abre la página de generación

Abre [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2).

No hace falta conectar monedero; basta con indicar la cantidad.

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="Generador de monederos"><figcaption><p>Entrada al generador de monederos</p></figcaption></figure>

### 2. Indica la cantidad

En «Cantidad» escribe cuántos monederos quieres. No hay límite de 500; cuanto mayor, más tarda.

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="Indicar la cantidad"><figcaption><p>Escribe la cantidad en el campo (recuadro)</p></figcaption></figure>

### 3. Pulsa generar

Al pulsar «Generar monederos» aparece «Generando x / total» y una barra de progreso; la tabla se actualiza cada 25. Puedes pulsar «Detener» en cualquier momento y los ya generados se conservan.

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="Progreso"><figcaption><p>Recuadro: progreso y botón «Detener»; abajo, los monederos generados</p></figcaption></figure>

Al terminar, la tabla lista la dirección y la clave privada (frase semilla) de cada monedero; el siguiente paso es exportar a Excel.

### 4. Exporta a Excel y guarda sin conexión

Pulsa «Exportar Excel» para exportar todos los monederos generados. El archivo contiene direcciones y claves privadas en texto plano: guárdalo sin conexión, no en la nube, en chats ni en repositorios públicos.

Si vas a generar otra tanda, exporta antes esta; la nueva sustituye la tabla, no acumula.

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="Exportar Excel"><figcaption><p>Recuadro: al terminar, pulsa «Exportar Excel»</p></figcaption></figure>

## Resultado y avisos

* Si la tabla muestra direcciones y claves y se puede exportar a Excel, la generación ha terminado.
* No hay tope fijo; volver a generar sustituye la tabla. Si son muchos, hazlo en rondas y exporta cada una.
* Las claves solo se generan y guardan en local; la página no las sube. Aun así, genera sin conexión y guarda el archivo en un dispositivo offline.
* Los monederos nuevos no tienen TON ni cuenta en la cadena; hay que transferirles TON para enviar o recolectar.

## Preguntas frecuentes

### P: ¿Los monederos son realmente míos?

**R:** Sí. Las claves se generan en el navegador y quien las tenga controla el monedero; la plataforma no las guarda.

### P: ¿Se puede recuperar el archivo si lo pierdo?

**R:** No. Es la única prueba para recuperar estos monederos; guárdalo sin conexión.

### P: ¿Cuántos puedo generar de una vez?

**R:** No hay límite de 500; depende del navegador y del equipo. Prueba con pocos y genera miles en varias rondas exportando cada Excel.

### P: ¿Tienen saldo los monederos nuevos?

**R:** No. Empiezan con 0 TON; hay que transferirles TON desde otro monedero antes de operar.

### P: ¿Se suben las claves al servidor?

**R:** No. La generación es local; el archivo exportado es texto plano y debes guardarlo tú.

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
