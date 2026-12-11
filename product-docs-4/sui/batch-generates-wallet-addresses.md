---
description: "Crear monederos en lote en Sui: genera direcciones y claves en local y exporta a Excel."
---

# Crear monederos en lote en Sui

Generar a mano varios monederos de Sui, y sobre todo hacer copia de seguridad de las frases semilla, lleva mucho tiempo. La herramienta de creación en lote de GTokenTool solo pide la cantidad: genera direcciones y claves en el navegador y exporta un Excel, listo para importar en las herramientas de transferencia en lote o de mercado.

La generación es completamente local, no pasa por el servidor y es gratuita.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Un ordenador de confianza; conviene desconectar la red antes de generar.
2. Un navegador habitual (Chrome, Edge, etc.) para abrir [https://sui.gtokentool.com](https://sui.gtokentool.com/).
3. La herramienta no requiere conectar monedero ni consume SUI.
4. Exporta el Excel y guarda las claves sin conexión justo después; si refrescas, los monederos no exportados se pierden.

## Pasos

### 1. Abre la página de creación

Abre [https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-form.png" alt="Crear monederos"><figcaption><p>Página de creación: indica la cantidad</p></figcaption></figure>

### 2. Indica la cantidad y genera

Escribe cuántos monederos quieres y pulsa «Generar monederos»; el navegador genera las direcciones y claves en local y las muestra en la tabla.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-generated.png" alt="Resultado"><figcaption><p>Generación: lista de direcciones y claves</p></figcaption></figure>

### 3. Exporta a Excel y haz copia

Pulsa «Exportar Excel» para guardar direcciones y claves en local. Guárdalo sin conexión; no lo subas a la nube ni a chats.

## Resultado y avisos

* La generación en lote es una función gratuita: **no cobra**.
* Las claves solo sirven para generar y luego importar; el proceso es local y la plataforma no las guarda.
* Los monederos generados se usan como temporales; no guardes en ellos activos principales.
* Si refrescas o cierras sin exportar, no se pueden recuperar; exporta antes.
* Al importarlos en transferencias en lote o en el bot, prueba primero con importes pequeños.

## Preguntas frecuentes

### P: ¿Los monederos se generan en local?

**R:** Sí. Direcciones y claves se generan en el navegador, sin pasar por el servidor. Aun así, opera sin conexión y en un dispositivo de confianza.

### P: ¿Qué formato tiene la clave exportada?

**R:** La tabla tiene dos columnas: dirección y clave privada en Base64, que se puede importar directamente en las herramientas de lote de la plataforma.

### P: ¿Es seguro generar monederos en lote?

**R:** El proceso es local y la plataforma no guarda las claves; el riesgo está en el entorno del equipo y en cómo guardas las claves. Usa un dispositivo dedicado, exporta a tiempo y guarda sin conexión; no hagas capturas ni reenvíes claves.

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
