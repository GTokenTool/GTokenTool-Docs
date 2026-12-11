# ⏰ Crear una preventa en Solana

## 📌 Resumen

* **Qué hace**: herramienta para configurar una **emisión justa / preventa** de un token en Solana. Define las reglas de venta y la distribución se ejecuta sola.
* **Parámetros clave**:
  * **Precio**: «precio por unidad (SOL)» y «cantidad por unidad (tokens)».
  * **Total**: «número total de unidades»; el monedero debe tener saldo ≥ total × cantidad por unidad.
  * **Límite**: «límite por dirección» para que un solo tenedor no acapare.
  * **Modo**: interruptor. **Activado** = venta al contado (el pago se entrega al momento); **desactivado** = preventa (entrega manual o posterior).
* **Requisitos**: el contrato del token, saldo suficiente de tokens para repartir y SOL para el gas.

## Videotutorial

{% embed url="https://youtu.be/yozU3RQlW3I" %}

## Pasos para crear la preventa

### 1. Conecta el monedero

Enlace: [https://sol.gtokentool.com/zh-CN/presale](https://sol.gtokentool.com/zh-CN/presale)

Entra en la página, pulsa «`Connect`» arriba a la derecha, conecta el monedero y elige el nodo Main. La demostración usa la red de prueba.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-04-35.png" alt=""><figcaption><p>Conecta el monedero y elige la red</p></figcaption></figure>

### 2. Rellena los parámetros

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-10-27.png" alt=""><figcaption><p>Rellena los parámetros</p></figcaption></figure>

**Nombre:** el nombre del tema que vas a crear.

**Dirección del token:** la del token de la preventa; no admite tokens con impuesto.

**Precio por unidad (SOL):** el precio de cada unidad; admite múltiplos.

**Cantidad por unidad:** cuántos tokens incluye cada unidad.

**Total de unidades:** el total de la preventa; asegúrate de tener saldo suficiente (total × cantidad por unidad) o fallará, con pérdida a tu cargo.

**Límite por dirección:** cuántas unidades puede comprar cada dirección como máximo.

**Entrega inmediata de tokens:** activado es rune (venta al contado); desactivado es preventa.

### 3. Pulsa «Confirmar» y crea

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-13-17.png" alt=""><figcaption><p>Primera confirmación en el monedero</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-14-53.png" alt=""><figcaption><p>Segunda confirmación</p></figcaption></figure>

Si sale bien, aparece «Creado con éxito» y puedes ver la preventa en «`Gestionar runes`».

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-15-08.png" alt=""><figcaption><p>Aviso de creación</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-16-41.png" alt=""><figcaption><p>Lista de runes</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-17-20.png" alt=""><figcaption><p>Ver el rune</p></figcaption></figure>

## Preguntas frecuentes

### P: ¿Dónde veo los runes creados?

**R:** En [Gestionar runes](https://sol.gtokentool.com/zh-CN/presale/managementPresale); conecta el monedero correspondiente.

### P: ¿Se pueden cambiar nombre o suministro tras crear?

**R:** Una vez en la cadena no se pueden cambiar.

### P: ¿Cuánto cuesta crear un rune?

**R:** Unos 0,5 SOL por la ejecución en Solana, más un 2 % de los ingresos de cada venta.

### 🤝 Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Comunidad de Telegram**: [únete al grupo oficial](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [síguenos para ver las novedades](https://x.com/gtokentool)
* **📚 Documentación oficial**: [consulta la documentación en GitBook](https://docs.gtokentool.com/)
* **💻 Código abierto**: [visita el repositorio de GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **📺 Videotutoriales**: [suscríbete al canal de YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Aviso de riesgo y exención de responsabilidad
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este anuncio en cualquier momento y por cualquier motivo, sin previo aviso.
>
> La información anterior es solo orientativa; GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. Los activos virtuales son muy volátiles e invertir o operar con ellos conlleva un riesgo elevado. **Invierte con prudencia.**
