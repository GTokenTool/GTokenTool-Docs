---
description: "Borra los datos de un sitio concreto en Chrome para diagnosticar cachés de GTokenTool o de la extensión del monedero."
---

# Limpiar la caché de Chrome

Si la página está en blanco, muestra una UI antigua o el monedero no conecta, borra los datos del sitio **sol.gtokentool.com** (o el correspondiente) y fuerza la recarga. No hace falta borrar todo el historial.

## Antes de empezar

1. Google Chrome (en Edge es parecido).
2. El dominio a limpiar (por ejemplo `sol.gtokentool.com`).
3. Si hay formularios sin guardar, cópialos antes; los datos de la extensión del monedero normalmente no se ven afectados por borrar «datos de un sitio», pero confirma que tienes copia.

## Pasos

### 1. Ajustes → Privacidad y seguridad

Menú de Chrome → **Ajustes** → **Privacidad y seguridad**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. Entra en ajustes del sitio / cookies

Abre **Ajustes del sitio** (o «Cookies y datos de sitios»).

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. Consulta permisos y datos de cada sitio

Entra en «Ver permisos y datos guardados en el dispositivo».

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption></figcaption></figure>

### 4. Busca y elimina el sitio

Busca `gtokentool` o el dominio → abre el sitio → **Eliminar datos**.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption></figcaption></figure>

### 5. Vuelve y fuerza la recarga

Abre GTokenTool y pulsa `Ctrl+Shift+R` (macOS: `Cmd+Shift+R`) para recargar en duro; vuelve a conectar el monedero.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption></figcaption></figure>

## Resultado y avisos

* También puedes usar el candado de la barra de direcciones → ajustes del sitio → borrar datos; la ruta cambia según la versión.
* Si el problema es la extensión del monedero, mira en `chrome://extensions` que Phantom esté activada y sea la oficial; si hace falta, restablece solo la autorización del sitio, no «restablezcas el monedero» a la ligera.

## Preguntas frecuentes

### P: ¿Borrar la caché pierde la frase semilla?

**R:** Borrar cookies/almacenamiento del sitio normalmente no elimina el monedero de la extensión Phantom; la frase semilla sigue dependiendo de tu copia offline. Si usaste sincronización del navegador, valora ese riesgo aparte.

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
