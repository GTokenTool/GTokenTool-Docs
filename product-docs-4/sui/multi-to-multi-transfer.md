---
description: "Transferencia de muchos a muchos en Sui: combina libremente monederos emisores y direcciones de destino."
---

# Transferencia de muchos a muchos en Sui

El modo «muchos a muchos» de la distribución de GTokenTool permite **combinar libremente varios monederos emisores y varias direcciones de destino**: importe único, importe personalizado por dirección o enviar todo el saldo disponible de cada monedero. Sirve para que un proyecto gestione a la vez varios lotes de monederos y direcciones.

La comisión de plataforma manda según la página, más gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Las claves privadas de los monederos emisores (una por línea; solo Sui Ed25519).
3. La lista de direcciones de destino (una por línea; se eliminan duplicados).
4. Algo de SUI en cada emisor para el gas.

## Pasos

### 1. Abre la página de muchos a muchos

Muchos a muchos: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

Confirma que la red es «Mainnet»; también puedes cambiar desde «Este módulo». La página va en tres pasos: «preparar → confirmar → enviar en lote».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Elige el token y el modo de importe

* **Token**: SUI o el token concreto;
* **Modo de importe**:
  * **Importe fijo**: la misma cantidad a cada destino;
  * **Importe personalizado**: una cantidad por destino;
  * **Todo el saldo**: envía el saldo disponible de cada emisor.

### 3. Rellena emisores y destinos

* **Monederos emisores (claves privadas)**: una por línea o sube un archivo; solo Sui Ed25519;
* **Direcciones de destino**: una por línea o sube un archivo; se eliminan duplicados.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Ajustes"><figcaption><p>Modo de importe, emisores y destinos</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Cantidades"><figcaption><p>Cantidad por destino, consulta de saldos y mapa de envíos</p></figcaption></figure>

### 4. Indica la cantidad por destino

En «Cantidad por dirección de destino» escribe cuánto envía el monedero emisor a cada destino (modo importe fijo).

### 5. Consulta saldos y envía

Pulsa «Consultar saldos» para revisar saldos y el detalle de envíos; después «Confirmar → Enviar en lote» y confirma una a una en el monedero.

## Resultado y avisos

* Al terminar puedes comprobar cada transacción en Suiscan; la página muestra el mapa de envíos y el resultado.
* Las claves solo se usan en este navegador para firmar en local y no se suben; expórtalas y haz copia antes de empezar.
* Si al emisor le falta SUI para el gas, su transacción puede fallar; recarga y reintenta.
* Comisión y forma de agrupar mandan según la página; el gas va aparte.

## Preguntas frecuentes

### P: ¿Debe haber el mismo número de emisores y destinos?

**R:** No. Se combinan libremente; la relación la determinan el modo de importe y la «cantidad por destino».

### P: ¿Qué formatos de clave admite?

**R:** Solo claves Sui Ed25519 (una por línea); expórtalas del monedero y pégalas o sube un archivo.

### P: ¿Se repiten direcciones?

**R:** Las direcciones de destino se deduplican automáticamente; no hay que hacerlo a mano.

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
