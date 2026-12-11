---
description: "Recolección en lote en Sui: reúne los activos de varios monederos en una sola dirección."
---

# Recolección en lote en Sui

El modo «muchos a uno» de la distribución de GTokenTool sirve para reunir los activos de **varios monederos** en **una dirección de destino**. Importas las claves de origen, indicas la dirección de recolección y se ejecuta en lote; sirve para recuperar SUI o tokens dispersos en varios monederos.

La comisión de plataforma es de **0,1 SUI por monedero de origen**, más gas. Cada monedero de origen necesita al menos 0,102 SUI (0,1 de comisión + 0,002 de gas reservado); los que tengan menos se omiten.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Las claves privadas de los monederos a recolectar (una por línea).
3. La dirección de destino (todos los monederos envían ahí).
4. Algo de SUI en cada origen para el gas y la comisión.

## Pasos

### 1. Abre la página de muchos a uno

Recolección en lote: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

Confirma que la red es «Mainnet»; también puedes cambiar desde «Este módulo».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Elige el token e indica la dirección de recolección

* **Token**: SUI o el token concreto a recolectar;
* **Dirección de recolección**: todos los monederos envían aquí;
* **Cantidad por monedero**: vacío significa todo; con SUI nativo se descuenta antes el gas.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Ajustes"><figcaption><p>Ajustes: token, dirección de destino y cantidad por monedero</p></figcaption></figure>

### 3. Confirma las comisiones

La comisión se cobra por monedero de origen (0,1 SUI cada uno) y se paga con la transacción de ese monedero. La página muestra el total estimado; los monederos sin saldo, omitidos o fallidos no se cobran.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Comisión"><figcaption><p>Comisión: 0,1 SUI por monedero de origen</p></figcaption></figure>

### 4. Importa los monederos de origen

En «Importar monederos de origen» pega una clave por línea o sube un archivo; admite `suiprivkey…`, Base64 o Hex. Las claves solo se usan en la memoria local para firmar; no se suben ni se guardan en el navegador.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Importar"><figcaption><p>Importar: las claves solo se firman en local</p></figcaption></figure>

### 5. Empieza la recolección

Pulsa «Iniciar recolección»; se firma y envía por lotes en local y la página muestra el número de monederos reconocidos y el resultado.

## Resultado y avisos

* Si sale bien, el saldo del destino aumenta y la transacción aparece en Suiscan.
* Comisión de **0,1 SUI por monedero de origen**; cada uno necesita al menos 0,102 SUI o se omite.
* El SUI nativo simula el gas real y lo descuenta con precisión para dejar el origen en 0.
* Solo se cobra a los monederos que inician la transacción; los sin saldo, omitidos o fallidos no se cobran.
* Las claves solo se usan en local; aun así, usa monederos temporales y prueba primero con pocos.

## Preguntas frecuentes

### P: ¿El origen queda en 0 tras recolectar?

**R:** Al recolectar SUI nativo se simula el gas y se descuenta con precisión para dejar el saldo del origen en 0.

### P: ¿Por qué se omiten algunos monederos?

**R:** Los que tienen menos de 0,102 SUI (comisión + gas reservado) se omiten; recarga y reintenta.

### P: ¿Se suben las claves privadas?

**R:** No. Solo se usan en la memoria de la página para firmar; no se suben ni se guardan en el navegador.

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
