---
description: Reparte fondos de arranque a través de varios monederos intermediarios, por lotes y con intervalos aleatorios, para romper la relación con la transferencia directa.
---

# Reparto oculto

El reparto oculto envía fondos de arranque desde una dirección con fondos a un grupo de monederos nuevos, pero no hace que una misma dirección transfiera directamente a cada uno: el dinero pasa por varias direcciones intermediarias, con importes e intervalos aleatorios y una transacción independiente por dirección, de forma que no se vea la relación obvia de «todo sale de una transferencia».

Tres pasos: generar monederos intermediarios → enviar el dinero → seguir el progreso.

## Antes de empezar

1. La página de herramientas de monedero: [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. La clave privada del monedero que aporta los fondos, con BNB suficiente para el importe, la comisión y el gas de cada salto.
3. Las direcciones que recibirán los fondos de arranque.
4. Número de intermediarios: normalmente de 1 a 5; si el importe es grande y quieres más margen puedes poner más, pero cada intermediario añade gas y espera.

## Pasos

### 1. Genera los monederos intermediarios

En el PASO 01 indica el número de intermediarios y pulsa «Generar 1 intermediario» o genera según la cantidad. Los intermediarios se crean en local y no hay que preparar nada más.

<figure><img src="../../.gitbook/assets/wallet-distribute-step1.png" alt=""><figcaption><p>PASO 01: indica el número de intermediarios y genéralos</p></figcaption></figure>

Tras generarlos, la página muestra la frase semilla. Confirma que la has guardado sin conexión, marca «He guardado la frase semilla» y pasa al siguiente paso.

<figure><img src="../../.gitbook/assets/wallet-distribute-generated.png" alt=""><figcaption><p>Guarda la frase semilla al generar los intermediarios</p></figcaption></figure>

### 2. Envía el dinero

En el PASO 02 rellena:

* **Clave privada del monedero de origen**: la dirección que tiene el dinero ahora.
* **Importe a enviar**: cuánto sale de ese monedero; «Enviar todo» lo vacía.
* **Dirección de destino**: el monedero o la dirección de depósito del exchange que recibe al final.

La página muestra el gas de los intermediarios, la comisión, el gas del monedero de origen y el importe estimado que llega.

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>PASO 02: indica el monedero de origen, el importe y el destino</p></figcaption></figure>

### 3. Sigue el progreso

Pulsa «Empezar a enviar» y confirma transacción a transacción según lo que pida la página. En el PASO 03 puedes ver el progreso y el estado de cada salto.

## Resultado y avisos

* Cada intermediario añadido cuesta 0,0001 BNB, y el gas de cada salto va aparte; en otras cadenas se cobra 0,0001 de la moneda nativa.
* Cuantos más intermediarios, más difícil es relacionarlos, pero más lento y más caro; normalmente de 1 a 5 es suficiente.
* Solo reduce la relación de «transferencia directa»; en la cadena no existe anonimato absoluto y los hábitos de tiempo e importe se pueden analizar.
* La frase semilla de los intermediarios debe guardarse sin conexión; si se pierde, el proceso puede quedar interrumpido y los fondos atrapados en los intermediarios.

## Preguntas frecuentes

### P: ¿Garantiza que no se pueda rastrear?

**R:** No. Reduce la relación directa más evidente, pero el análisis en cadena todavía puede agrupar direcciones por otras características.

### P: ¿Cuántas capas de intermediarios hacen falta?

**A:** Con una capa suele bastar: el dinero entra en el intermediario y desde ahí se reparte. Más capas es más lento y más caro.

### P: ¿Cómo se calcula la comisión?

**R:** Cada intermediario añadido cuesta 0,0001 BNB y el gas de cada salto va aparte; en otras cadenas, 0,0001 de la moneda nativa.

### P: He perdido la frase semilla.

**R:** El proceso puede quedar interrumpido y los fondos atrapados en los intermediarios. Guárdala sin conexión en cuanto se genere; no la dejes solo en el navegador.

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
