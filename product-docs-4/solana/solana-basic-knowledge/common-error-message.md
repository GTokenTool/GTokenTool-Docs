---
description: "Errores de programa habituales en Solana / GTokenTool y cómo enfocarlos."
---

# Errores habituales en Solana

Los errores en cadena suelen venir de una instrucción concreta. `Instruction #N Failed` significa que falló la instrucción N; abajo se agrupan varios significados frecuentes.

## Antes de empezar

1. Copia el error completo (con el número de instrucción).
2. Abre la firma en [Solscan](https://solscan.io) y mira los logs.
3. Confirma que estás en Mainnet y que el monedero tiene saldo.

## Errores comunes

### Account is frozen

**Qué es:** la cuenta de token está congelada. Si no se renunció al permiso de congelación, quien lo tiene puede congelar la ATA e impedir transferencias u operaciones.

**Qué hacer:** si eres el emisor, comprueba si la congelaste por error; si la cuenta de la contraparte está congelada, no habrá operación. Para listar en un DEX suele haber que renunciar a la congelación.

### Instruction #N Failed - InvalidInput / null

**Qué es:** el parámetro de la instrucción N no es válido o está vacío.

**Qué hacer:** revisa token, cantidad, tipo de pool, slippage y hora de apertura; refresca y reintenta; no envíes direcciones de la red de prueba a Mainnet.

### insufficient funds

**Qué es:** saldo insuficiente (SOL o un SPL).

**Qué hacer:** añade SOL (comisión, alquiler y prioridad) o los tokens correspondientes.

### Otros pasos

1. Cambia a un RPC oficial o reintenta más tarde (la congestión provoca timeouts).
2. Limpia la caché del sitio (ver [limpiar caché](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Comprueba el tipo de pool (con el DEX equivocado dirá que no hay posición).
4. Al preguntar en Telegram, adjunta la **firma** y una captura.

## Preguntas frecuentes

### P: ¿Los números #3 o #5 tienen un significado fijo?

**R:** El número solo indica el orden de la instrucción; el motivo hay que mirarlo en los logs de esa instrucción, no se deduce del número.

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
