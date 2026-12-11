---
description: "Crear un NFT en Solana: elige el modo NFT, sube la imagen, rellena nombre y descripción y configura permisos."
---

# Crear un NFT en Solana

La función de NFT de GTokenTool sirve para acuñar NFT en Solana: subes la imagen, rellenas nombre, símbolo y descripción y, al confirmar, se genera una pieza digital única en la cadena. La herramienta sigue el estándar oficial de Metaplex, sin conocer el protocolo ni escribir código.

Sirve para que artistas publiquen obras, proyectos creen entradas o tarjetas de socio y cualquier usuario acuñe su recuerdo en cadena. Para la versión con capturas paso a paso, consulta [Cómo crear un NFT en Solana](solana-mint-nft.md).

## Videotutorial

{% embed url="https://youtu.be/6ZC8B5t1Qb8?si=qwP-sdUb3izH-Psy" %}

## Antes de empezar

1. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. La comisión es de 0,05 SOL; con el resto de gastos, el monedero necesita algo más, quizá unos 0,07 SOL; manda la página antes de enviar.
3. Un software de VPN/acelerador para buena conexión.
4. La imagen del NFT (se sube como logo) y los datos.
5. En el móvil usa Phantom o el monedero Web3 de OKX, no TP: TP no sube logo.

## Pasos

### 1. Conecta Phantom

Abre [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Pulsa «Conectar monedero», confirma y elige el nodo **Main**. La imagen usa la red de prueba; para crear de verdad, elige Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Conectar el monedero y elegir Main</p></figcaption></figure>

### 2. Elige el modo NFT y rellena los datos

En «Modo de token» elige «NFT»; la página cambia los campos. Sube la imagen y rellena:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>Elegir el modo NFT</p></figcaption></figure>

**Nombre completo**: máximo 32 caracteres.

**Símbolo**: máximo 10 caracteres.

**Descripción**: presentación del NFT.

### 3. Añade contacto (opcional)

Activa «`Añadir contacto`» y rellena lo necesario.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>Añadir contacto</p></figcaption></figure>

**Web**, **Telegram**, **Twitter (X)** y **Discord**.

### 4. Opciones avanzadas (opcional)

Al activarlas decides si renuncias a:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Permisos</p></figcaption></figure>

* **Actualización**: no se podrán cambiar los metadatos (nombre, símbolo, imagen, etc.).
* **Congelación**: no se podrán congelar tokens de los tenedores.
* **Acuñación**: no se podrá acuñar más suministro.

### 5. Pulsa «Confirm» y crea

Revisa y pulsa «`Confirm`»; confirma y paga en el monedero.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Confirmar en el monedero</p></figcaption></figure>

### 6. Consulta el NFT

Si sale bien, la página muestra la dirección del contrato, que puedes copiar.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Dirección del contrato</p></figcaption></figure>

Después entra en «`Gestionar tokens`» y busca el NFT en la lista, o por la dirección en el buscador. También puedes buscarlo en [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>Datos en el explorador</p></figcaption></figure>

## Resultado y avisos

* Si la página muestra la dirección y el NFT aparece en «Gestionar tokens» o en Solscan, la creación ha terminado.
* Renunciar a permisos no se puede deshacer; piénsalo antes.

## Preguntas frecuentes

### P: ¿Hay que abrir el contrato al crear un NFT en Solana?

**R:** No. Los tokens son cuentas creadas por el contrato oficial; todos los SPL usan el mismo.

### P: ¿Por qué el monedero muestra un token desconocido o sin imagen?

**R:** Phantom a veces tarda; busca la dirección en el explorador de Solana.

### P: ¿Subir la imagen cuesta algo?

**R:** No. Se usa IPFS y es gratis.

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
