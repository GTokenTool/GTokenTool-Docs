---
description: "Sin conectar monedero, analiza permisos, metadatos, concentración de tenencias y pools de un token de Solana."
---

# Analizar la seguridad de un contrato en Solana

La herramienta de análisis de seguridad lee los permisos, la concentración de tenencias, los pools de liquidez y los datos básicos de un token de Solana y marca los riesgos. Sirve como primera criba antes de comprar o colaborar; las conclusiones clave hay que verificarlas en la cadena o en fuentes oficiales.

Es gratuita y no requiere conectar monedero. El resultado es solo orientativo y no constituye asesoramiento de inversión.

## Antes de empezar

1. La dirección del contrato a analizar. Consíguela en canales oficiales y confirma que no está mal copiada.
2. No hay que conectar monedero ni pagar.

## Pasos

### 1. Abre el análisis y elige la red correcta

En las herramientas de GTokenTool Solana abre «Análisis de seguridad del contrato» («Riesgo de seguridad del contrato» en el menú de gestión de tokens). Confirma que la red de arriba a la derecha es **Solana Mainnet**. No hace falta conectar monedero.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>Elegir la red correcta</p></figcaption></figure>

### 2. Indica el token y pulsa «Analizar»

Pega la dirección en «Dirección del token» y pulsa «Analizar».

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Introducir el token y analizar</p></figcaption></figure>

### 3. Consulta los datos y el análisis de riesgo

Al terminar, la página muestra:

**Datos básicos**: nombre, símbolo, contrato, suministro total, cadena, decimales, modo (por ejemplo SPL Token 2022), creador y descripción. Confirma que nombre, símbolo, suministro, decimales y tipo de programa coinciden con la información oficial. Que el icono coincida no demuestra que sea el mismo token.

**Análisis de riesgo**: arriba se resumen cuántos puntos están «seguros» y cuántos «con riesgo»; debajo, el resultado de cada comprobación:

* **Contrato abierto**: el programa está desplegado en la cadena y no se puede modificar tras emitir.
* **Permiso de acuñación**: si sigue activo, el creador puede acuñar en cualquier momento.
* **Permiso de congelación**: si sigue activo, el creador puede congelar cualquier cuenta.
* **Metadatos modificables**: si aún se pueden cambiar, el nombre, símbolo o icono pueden cambiar después.
* **Top 10 de tenencias**: el porcentaje que suman las 10 primeras direcciones. Un valor alto indica concentración y riesgo de caída por ventas grandes.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Datos básicos y análisis</p></figcaption></figure>

### 4. Consulta pools y distribución

Sigue bajando:

**Pools de liquidez**: lista los pools del token y sus importes; si no hay, muestra «sin datos».

**Distribución**: número de tenedores, porcentaje del Top 10, y ranking, dirección, porcentaje y cantidad de las 10 primeras.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Pools y distribución</p></figcaption></figure>

## Cómo interpretar el resultado

* Si acuñación, congelación y metadatos siguen activos, el tenedor puede cambiar el suministro, congelar cuentas o modificar los metadatos. La página avisa de que los tokens con acuñación o tasa modificable son más peligrosos: por ejemplo, una tasa de venta del 99 % convierte el token en una «trampa» que no se puede vender, y la acuñación puede causar lo mismo.
* Cuanto mayor el Top 10, más concentrado el suministro y mayor el impacto de las ventas de los grandes.
* La herramienta solo hace una primera criba; el resultado es orientativo y no es asesoramiento. Verifica las conclusiones importantes en el explorador o en fuentes oficiales.

## Preguntas frecuentes

### P: ¿Hay que conectar monedero?

**R:** No. Basta con la dirección del token.

### P: ¿Cuesta algo?

**R:** No; la página muestra la comisión como «gratis».

### P: Si sale «seguro», ¿puedo comprar sin preocuparme?

**R:** No. El análisis es solo una primera criba y no es asesoramiento; verifica lo importante en la cadena o en fuentes oficiales.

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
