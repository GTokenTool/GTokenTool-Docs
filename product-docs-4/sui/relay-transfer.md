---
description: "Transferencia con intermediarios en Sui: varios monederos nuevos ocultan la ruta del dinero en la cadena."
---

# Transferencia con intermediarios en Sui

El modo «con intermediarios» de la distribución de GTokenTool pasa el SUI desde el monedero de origen por varios monederos nuevos hasta el destino final, evitando que la dirección final se relacione directamente con el origen. Solo admite SUI y el salto se puede configurar de 1 a 500.

La comisión se calcula por dirección intermediaria y saltos (ejemplo de la página: unos 10 SUI por cada 100 direcciones), y cada salto necesita gas; el importe final será menor que el indicado; manda la estimación de la página.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de empezar

1. Instala Sui Wallet (ahora Slush): [instalar y usar Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. El monedero de origen (conectado) o su clave privada.
3. SUI suficiente: importe + comisión + gas por salto.
4. La dirección de destino final.

## Pasos

### 1. Abre la página de intermediarios

Intermediarios: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

Confirma que la red es «Mainnet»; también puedes cambiar desde «Este módulo». La página va en tres pasos: «generar → revisar → transferir».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar el monedero"><figcaption><p>Confirma Mainnet y pulsa «Conectar monedero»</p></figcaption></figure>

### 2. Elige el origen y el token

* **Origen**: «monedero» (conectado) o «clave privada»;
* **Token**: solo se admite SUI.

### 3. Indica el importe y los saltos

* **Importe**: la cantidad que entra en el primer monedero intermediario;
* **Saltos**: 10 / 50 / 100 / 200 / 500 o personalizado (1–500). Cuantos más, más tiempo y gas.

### 4. Indica el destino final y revisa la estimación

Escribe la dirección final (la que recibe el SUI restante); la página muestra:

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Ajustes"><figcaption><p>Ajustes: origen, importe, saltos, destino y estimación</p></figcaption></figure>

* **Comisión**: según direcciones intermediarias y saltos;
* **Gas descontado**: el gas real en cadena;
* **Importe máximo recibido**: lo que llega tras descontar el gas de cada salto.

### 5. Genera los intermediarios y transfiere

Pulsa «Generar direcciones intermediarias»; el navegador genera los monederos en local. Antes de empezar, exporta y guarda bien sus claves privadas; después firma paso a paso según indique la página.

## Resultado y avisos

* Cada salto descuenta el gas real y el importe final es menor que el de entrada; cuantos más saltos, más gas.
* Los intermediarios se generan en local; exporta y guarda sus claves antes de empezar o no se podrán recuperar.
* La comisión se calcula por direcciones y saltos (ejemplo: unos 10 SUI por 100 direcciones); manda la estimación.
* Solo SUI; si al origen le falta saldo, puede fallar a mitad.

## Preguntas frecuentes

### P: ¿Cómo se cobra la transferencia con intermediarios?

**R:** Por direcciones y saltos (unos 10 SUI por cada 100 direcciones), más el gas de cada salto; lo recibido será menor que lo enviado.

### P: ¿Hay que guardar las claves de los intermediarios?

**R:** Sí. Se generan en el navegador; expórtalas y guárdalas antes de empezar.

### P: ¿Se pueden cambiar los saltos?

**R:** Sí, de 1 a 500; cuantos más, más tiempo y gas.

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
