---
description: "Direcciones vanity de contratos: escanea el salt de CREATE2 para que la dirección tenga el prefijo o sufijo elegido y revisa el resultado antes de desplegar."
---

# Direcciones vanity de contratos

Nota: instala antes la extensión de MetaMask; tutorial: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## Antes de empezar

* El monedero que va a desplegar el contrato y los parámetros de la factory (los que muestre la página).
* El prefijo o sufijo de dirección que quieres.
* El escaneo del vanity se calcula en local y es gratuito.

## Pasos

### 1. Entra en la herramienta y conecta el monedero

Abre [Direcciones vanity de contratos](https://gtokentool.com/tool/vanity?chainId=56), conecta el monedero y confirma la red.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>Conecta el monedero y entra en la herramienta</p></figcaption></figure>

### 2. Configura el prefijo o sufijo y escanea

Indica el prefijo o sufijo que quieres y pulsa empezar a escanear; el cálculo es local y gratuito.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>Escanear prefijo o sufijo</p></figcaption></figure>

### 3. Copia el bytecode y despliega

Cuando encuentres una dirección que te guste, copia el bytecode que da la página y úsalo en la herramienta de despliegue (el despliegue sigue costando gas).

## Resultado y avisos

* La herramienta escanea salts de CREATE2 y genera direcciones de contrato con el prefijo o sufijo elegido; solo afecta a la dirección, no cambia la lógica del contrato.
* El escaneo es local y no cobra comisión de plataforma; cuanto más larga la condición, más tarda.
* Al encontrar un resultado, lleva el salt / la dirección a la página de creación del contrato y despliega.
* Si con una condición larga no aparece nada, acorta el prefijo/sufijo o prueba otra combinación.

## Preguntas frecuentes

### P: ¿Cobra algo la herramienta?

**A:** No, solo consume cálculo local.

### P: ¿Se pueden fijar prefijo y sufijo?

**R:** Según los campos que admita la página; cuanto más larga la condición, más tarda el escaneo.

### P: ¿Cómo se usa el resultado?

**R:** Lleva el salt / la dirección a la página de creación del contrato correspondiente.

### P: ¿Siempre encuentra una dirección?

**R:** Cuanto más larga la condición, más difícil; si no aparece, acorta el prefijo/sufijo o cambia la condición.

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
