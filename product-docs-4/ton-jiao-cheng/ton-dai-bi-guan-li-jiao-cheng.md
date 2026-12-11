---
description: "Ver información, transferir, acuñar, quemar, actualizar metadatos y renunciar a la propiedad del token."
---

# Gestionar tokens TON (ver, transferir, acuñar, quemar, renunciar)

La página de gestión lista los Jetton que el monedero tiene o administra; al entrar en el detalle ves saldo, suministro total, administrador y metadatos. El detalle también permite transferir, acuñar, quemar, actualizar metadatos y renunciar a la propiedad; acuñar y renunciar cuestan 2 TON de comisión de plataforma cada una, más gas.

## Antes de empezar

1. Monedero Tonkeeper ([tutorial de Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. El monedero que tiene o administra el token; para solo consultar, no hace falta conectar.
3. El nombre, el símbolo o el contrato principal del Jetton.
4. Acuñar y renunciar cuestan 2 TON cada una; transferir, quemar y actualizar metadatos solo pagan gas; manda la confirmación del monedero.

## Pasos

### 1. Abre la gestión y conecta el monedero

Abre [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management).

Pulsa «Conectar monedero» arriba a la derecha, elige Tonkeeper y confirma. Al conectar, la página lista los Jetton que el monedero tiene o administra.

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="Lista de tokens"><figcaption><p>Gestión: lista, búsqueda y apertura del token</p></figcaption></figure>

### 2. Encuentra el token

* **Desde la lista:** conecta el monedero y busca por nombre, símbolo o saldo en «Lista de tokens»; pulsa para abrir el detalle.
* **Por dirección:** pega el contrato principal del Jetton en el buscador y pulsa «Abrir»; también se puede ver sin conectar el monedero.

### 3. Consulta la información

El detalle muestra nombre, símbolo, suministro total, número de tenedores, decimales, dirección del administrador y estado de los metadatos. El administrador ve «Acuñar», «Editar token» y «Renunciar»; a la derecha, «Mi monedero» permite transferir.

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="Detalle del token"><figcaption><p>Recuadro: acuñar, editar token y renunciar</p></figcaption></figure>

### 4. Transferir

En la tarjeta «Mi monedero» de la derecha rellena:

* **Dirección del destinatario**: las direcciones TON tienen varias versiones; comprueba la completa;
* **Importe**: según los decimales; la página muestra el saldo disponible.

Pulsa «Transferir» y confirma en Tonkeeper. Transferir solo cuesta gas; la plataforma no cobra.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Transferencia"><figcaption><p>Recuadro: dirección e importe; confirma y pulsa «Transferir»</p></figcaption></figure>

### 5. Operaciones de administrador

El detalle muestra las operaciones según los permisos del monedero. Si no eres administrador, acuñar, editar y renunciar no aparecen.

#### Acuñar

Pulsa «Acuñar» arriba, indica la cantidad y la página avisa de la comisión de 2 TON más gas. Pulsa «Enviar» y confirma en el monedero; el suministro total aumenta.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Acuñar"><figcaption><p>Acuñar: cantidad y comisión de 2 TON</p></figcaption></figure>

#### Actualizar metadatos

Pulsa «Editar token» para sustituir el logo y cambiar nombre, símbolo y descripción. Revisa y pulsa «Guardar»; confirma en el monedero.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Editar token"><figcaption><p>Editar: logo, nombre, símbolo y descripción</p></figcaption></figure>

#### Renunciar a la propiedad

Pulsa «Renunciar» junto a la dirección del administrador; la ventana lista lo que ya no se podrá hacer: cambiar el logo, acuñar, cambiar nombre y descripción. Confirma y pulsa «Renunciar»; 2 TON de comisión más gas, irreversible.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Renunciar"><figcaption><p>Renunciar: no se puede deshacer</p></figcaption></figure>

#### Quemar

Quemar reduce el suministro y solo cuesta gas; comprueba la cantidad y el contrato antes de firmar.

## Resultado y avisos

* Si la operación sale bien, el saldo, el suministro y el estado del administrador se actualizan en el detalle, y puedes comprobarlo en el explorador de TON.
* Acuñar y renunciar cuestan 2 TON cada una; el resto solo gas; manda la confirmación del monedero.
* Tras renunciar, el administrador muestra «Propiedad renunciada» y ya no se puede acuñar, cambiar datos ni recuperar los permisos.
* Transferir, quemar y renunciar son irreversibles; revisa dirección, cantidad y contrato antes de firmar.

## Preguntas frecuentes

### P: No veo mi token en la gestión.

**R:** Confirma que conectaste el monedero que creó o tiene el token; también puedes pegar el contrato principal del Jetton y pulsar «Abrir».

### P: ¿Cuánto cuestan acuñar y renunciar?

**R:** 2 TON de comisión de plataforma cada una, más gas; manda la confirmación del monedero.

### P: ¿Se pueden cambiar los datos tras renunciar?

**R:** No. Renunciar es irreversible; después no se puede acuñar ni cambiar nombre, símbolo, descripción o logo.

### P: ¿Transferir tiene comisión de plataforma?

**R:** No; solo se paga gas. Revisa la dirección y la cantidad y confirma en el monedero.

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
