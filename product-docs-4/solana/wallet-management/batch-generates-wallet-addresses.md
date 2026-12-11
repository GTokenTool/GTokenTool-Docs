---
description: "Genera direcciones y claves de Solana en lote en local, exporta a Excel y sin comisión."
---

# Crear monederos de Solana en lote

La herramienta de **generación de monederos en lote** de GTokenTool crea varias direcciones y claves de Solana en el navegador: indicas la cantidad, pulsas «Generar monederos» y puedes «Exportar Excel». Sirve para matrices de direcciones temporales y airdrops.

La comisión de plataforma es **ninguna**. Todo se genera en local; la plataforma no puede obtener la frase semilla ni la clave.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=7WbdDzfv_20" %}

## Antes de empezar

1. Un ordenador o un navegador móvil; la herramienta **no requiere conectar monedero**.
2. Exporta y haz copia justo después de generar; úsalos solo como temporales, no guardes activos principales.
3. Elige **Solana Mainnet**. La captura puede mostrar «Connect» sin conexión; la herramienta no la necesita.

## Pasos

### 1. Abre la página

Abre [https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

Confirma el idioma y **Solana Mainnet**. La página indica que la generación se hace en el equipo local.

<figure><img src="../../.gitbook/assets/01-batch-create-wallet-form.png" alt="Generar"><figcaption><p>Generar direcciones SOL en lote (cantidad / generar / exportar)</p></figcaption></figure>

### 2. Indica la cantidad y genera

En «Cantidad» escribe cuántos quieres y pulsa «Generar monederos». La página lista dirección y clave privada (base58).

{% hint style="warning" %}
El resultado contiene claves. No hagas capturas ni lo compartas, y no lo hagas en equipos no confiables. Exporta cuanto antes.
{% endhint %}

### 3. Exporta y haz copia

Pulsa «Exportar Excel» y guarda direcciones y claves en local. Comprueba que el archivo abre bien antes de cerrar.

{% hint style="info" %}
Las claves y la generación son locales; la plataforma no las guarda. Los monederos generados son para uso temporal; si los usas a largo plazo, haz copia offline.
{% endhint %}

## Resultado y avisos

* Si la página lista direcciones y claves y el Excel se abre, la generación ha terminado.
* La comisión es ninguna; las operaciones posteriores en la cadena necesitan SOL.
* No uses claves sin copia para activos grandes.

## Preguntas frecuentes

### P: ¿Los monederos llevan clave? ¿Cómo se exportan?

**R:** Sí; cada uno tiene su clave y se guarda con «Exportar Excel».

### P: ¿Se suben las claves?

**R:** No; la generación y el tratamiento son locales; la plataforma no las sube ni las guarda.

### P: ¿Sirven para activos principales?

**R:** No se recomienda; úsalos como temporales. Para largo plazo, copia la clave/frase sin conexión y verifica la copia.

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
