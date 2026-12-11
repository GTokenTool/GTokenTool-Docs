---
description: "Cómo el Jito Bundle hace que varias transacciones se ejecuten de forma atómica y para qué se usa en GTokenTool."
---

# Jito Bundle

## ¿Qué es un Jito Bundle?

Jito Bundle agrupa varias transacciones para que se ejecuten en orden y de forma **atómica**: o entran juntas como está diseñado, o en caso de fallo se evita que «solo la mitad» quede expuesta (manda el resultado del validador/constructor).

Ejemplo sencillo: si «crear liquidez + comprar» va en un bundle, se reduce el riesgo de sándwich o de colarse entre las dos al ir por separado.

## Relación con GTokenTool

1. **Propina al validador/constructor**: sube la prioridad de empaquetado.
2. **Estrategias de varios pasos**: en herramientas de pool, compra o transferencia con intermediarios, si la página ofrece opción de Jito, se activa según las indicaciones.
3. **No es mágico**: con parámetros mal, saldo insuficiente o permisos incorrectos, el bundle también falla; al fallar normalmente no se cobra la comisión de éxito, pero puede haber coste de red.

## Preguntas frecuentes

### P: ¿Todas las operaciones de GTokenTool usan Jito?

**R:** No. Solo algunas herramientas o modos; mira si la página muestra propina de bundle o un interruptor de Jito.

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
