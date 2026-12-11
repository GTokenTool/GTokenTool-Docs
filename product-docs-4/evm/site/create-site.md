---
description: "Crea la web del proyecto: rellena los datos, elige plantilla, genera los textos y publica tras superar la revisión."
---

# Crear una web del proyecto

En la página [Crear web](https://www.gtokentool.com/site/new?chainId=56) rellenas los datos del proyecto a la izquierda y ves la vista previa en tiempo real a la derecha. Si indicas el contrato, se leen el nombre, el símbolo y los decimales del token; los textos se generan automáticamente, y cuando estén a tu gusto y la revisión esté en verde, publicas y obtienes una web propia en `{prefijo}.gtokensite.com`.

Ahora la publicación es gratuita; el dominio propio se compra y se configura por tu cuenta.

## Antes de empezar

1. Un monedero de navegador: MetaMask o cualquier monedero EVM. La web pertenece a la dirección del monedero; guardar el borrador, publicar y eliminar requieren firma, y un monedero de solo observación no puede firmar.
2. Datos del proyecto: nombre (máximo 6 caracteres) y una frase de presentación; si la dejas vacía, se añade un párrafo a partir de los datos en cadena.
3. Dirección del contrato (opcional): si la indicas, se leen el nombre, el símbolo y los decimales; también puedes crear el sitio sin ella, solo que no se mostrarán datos del token.
4. Prefijo del dominio: solo letras inglesas, números y guiones; se asigna por orden de llegada. La dirección por defecto es `{prefijo}.gtokensite.com`. El dominio propio se compra aparte y se añade un CNAME en el DNS: host `www`, valor `sites.gtokentool.com`.
5. Plantilla y tema: 3 plantillas (Coral Chain, Cartoon Token, Field Journal), cada una con 3 temas; el logo es opcional y, si no se indica, se genera un bloque con la inicial del proyecto.

## Pasos

### 1. Conecta el monedero

Abre la página de publicación y conecta el monedero; cuando la dirección aparece arriba a la derecha, «Monedero propietario» la muestra y todas las operaciones de guardado y publicación se firman con ella.

<figure><img src="../../.gitbook/assets/site-form-2026-12.png" alt=""><figcaption><p>Rellena a la izquierda y revisa la vista previa a la derecha</p></figcaption></figure>

### 2. Rellena los datos del proyecto

Indica el nombre, la dirección del contrato (opcional), la red, el tipo de proyecto y la frase de presentación; luego el prefijo del dominio (o pulsa «Usar el nombre del proyecto») y sube el logo si lo necesitas.

### 3. Elige plantilla y tema

En «Plantilla» elige una y en «Tema» los colores. La lista de revisión de la derecha comprueba plantilla, textos, nombre del proyecto, cumplimiento y SEO.

<figure><img src="../../.gitbook/assets/site-templates-2026-12.png" alt=""><figcaption><p>3 plantillas y 3 temas; se cambian con un clic</p></figcaption></figure>

### 4. Ajusta textos, SEO y contacto

«Textos», «SEO» y «Contacto» se generan automáticamente y se pueden editar; el contacto puede quedar vacío y, si lo rellenas, aparece en el pie de la web. La revisión de cumplimiento bloquea términos de riesgo como prometer rendimientos.

### 5. Indica el dominio y publica

En «Publicar» confirma el subdominio; si usas un dominio propio, indícalo y añade el CNAME en tu proveedor según las instrucciones.

Pulsa «Publicar web» (o antes «Guardar borrador») y firma en el monedero. Se recomienda publicar solo con la revisión en verde; la dirección final es `{prefijo}.gtokensite.com`.

<figure><img src="../../.gitbook/assets/site-publish-2026-12.png" alt=""><figcaption><p>Subdominio, dominio propio y botón de publicar</p></figcaption></figure>

## Resultado y avisos

* La dirección por defecto es `{prefijo}.gtokensite.com`; el dominio propio debe esperar a que el DNS se propague, normalmente 10 minutos y hasta 1 hora con un dominio recién registrado.
* Si cambias el borrador y vuelves a publicar, la web en línea se actualiza desde el mismo proyecto; no hay que crear otro sitio.
* El sitio pertenece al monedero: con otro monedero no ves los sitios ajenos; eliminar también requiere firma.
* La publicación es gratuita; el dominio propio y su renovación corren por tu cuenta.
* No escribas promesas de rendimiento ni garantías de capital: la revisión de cumplimiento lo bloquea.

## Preguntas frecuentes

### P: ¿Hay que saber hacer páginas web?

**R:** No. Eliges plantilla, rellena los datos y la página se genera; los textos se pueden editar.

### P: ¿De dónde salen los datos de la página?

**R:** El nombre, el símbolo, el suministro y la dirección del contrato se leen en la cadena, así que la página no puede contradecir al contrato.

### P: ¿La indexan los buscadores?

**R:** Sí. La página emite HTML real con sus metadatos y, antes de publicar, se ejecuta una revisión de SEO.

### P: ¿Se puede cambiar después de publicar?

**R:** Sí. Cambia el borrador y vuelve a publicar; la web en línea se actualiza desde el mismo proyecto.

### P: ¿Cómo se configura un dominio propio?

**R:** Compra el dominio y añade un CNAME en el DNS: host `www`, valor `sites.gtokentool.com`; el dominio abrirá la web cuando el DNS se propague.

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
