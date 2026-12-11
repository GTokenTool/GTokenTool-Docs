---
description: "Exporta gratis las direcciones y posiciones de los tenedores de un token de Solana; filtra por ranking o tenencia mínima, sin conectar monedero."
---

# Instantánea de tokens en Solana

La herramienta de instantánea de GTokenTool lee el reparto de tenencias de un token en un momento dado, filtra las direcciones según tus condiciones y exporta un xlsx. Es gratuita y no requiere conectar monedero.

Se usa para airdrops, para fijar derechos de voto o listas de recompensas, y también para ver la concentración de tenencias e identificar grandes tenedores.

## Videotutorial

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## Antes de empezar

1. La dirección del contrato del token (Mint Address).
2. No hay que conectar monedero ni pagar.

## Pasos

### 1. Abre la página y elige Main

Abre [Instantánea de tokens](https://sol.gtokentool.com/zh-CN/Token/Snapshot) y elige el nodo **Main**. No requiere conectar monedero.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-page.png" alt=""><figcaption><p>Abrir la instantánea y elegir Main</p></figcaption></figure>

### 2. Indica el token

Pega la dirección en «Dirección del token». Si se reconoce, debajo aparecen el nombre y el icono; confirma que es el token que buscas.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-token.png" alt=""><figcaption><p>Dirección y datos del token</p></figcaption></figure>

### 3. Filtra y pulsa «Instantánea ahora»

En «Filtro de datos»:

* **Ranking de tenencias**: TOP100, TOP500, TOP1000, TOP2000, etc., o el número de direcciones en «Cantidad».
* **Tenencia mínima**: opcional; solo se mantienen las direcciones con al menos ese saldo.

Pulsa «Instantánea ahora».

### 4. Consulta y descarga

Al terminar puedes ver el resultado y descargar los datos (xlsx, por defecto `wallets.xlsx`) para el airdrop o el análisis.

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>Descargar la instantánea</p></figcaption></figure>

## Resultado y avisos

* Si la página indica que la descarga se ha hecho y tienes el xlsx, la instantánea ha terminado.
* Los datos corresponden a la altura de bloque o momento de generación; los cambios posteriores no aparecen en el archivo. Para datos nuevos, repite la instantánea.

## Preguntas frecuentes

### P: ¿Qué tokens admite?

**R:** Todos los que cumplen SPL, incluidos estándar, Token-2022 y tokens con dividendos.

### P: ¿Qué direcciones se pueden filtrar?

**R:** Las Top 100–10000 o por tenencia mínima, para definir el público objetivo.

### P: ¿Se puede exportar?

**R:** Sí, a xlsx, para airdrops o análisis de mercado.

### P: ¿Son exactos los datos?

**R:** Corresponden a una altura de bloque o momento; después las tenencias pueden cambiar.

### P: ¿Cuesta algo?

**R:** No, es gratuita.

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
