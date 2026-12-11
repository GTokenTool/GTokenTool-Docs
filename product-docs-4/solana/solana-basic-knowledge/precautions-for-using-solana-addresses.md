---
description: "Las direcciones de Solana casi no tienen suma de verificación; hay que revisarlas completas antes de transferir."
---

# Uso de direcciones de Solana

Las direcciones de Solana usan codificación Base58 y suelen tener 43 o 44 caracteres; ambas longitudes pueden ser válidas.

A diferencia de cadenas con suma de verificación fuerte, en Solana **es difícil detectar por formato que falta un carácter**: la cadena modificada suele seguir siendo «legal» pero no corresponde a la clave original, y lo enviado allí normalmente **no se recupera** (agujero negro).

## Consejos

1. Compara los primeros y últimos 4–6 caracteres, o usa la libreta de direcciones del monedero.
2. Prueba primero con poco y luego con el importe grande.
3. Al retirar de un exchange, elige bien la red **Solana** y la dirección.
4. No añadas ni quites caracteres a mano para «corregir» la longitud.

## Preguntas frecuentes

### P: ¿43 o 44 caracteres?

**R:** Ambas pueden ser correctas según el resultado de la codificación; usa la dirección completa que muestre el monedero, sin añadir ni quitar.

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
