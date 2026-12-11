---
description: "Introduce el contrato de un token existente, lee sus datos, modifícalos y crea un token nuevo independiente con un clic."
---

# Clonar un token en Solana

La herramienta de clonación de GTokenTool lee los parámetros de un token de Solana existente (nombre, símbolo, decimales, suministro, descripción, logo, etc.) y los rellena en el formulario. Puedes modificarlos y crear con un clic un token nuevo, sin código y sin errores de copia manual.

El clon es un token totalmente nuevo e independiente, con otra dirección de contrato y sin relación en cadena con el original. Sirve para proyectos y desarrolladores que necesitan publicar rápido tokens del mismo tipo, hacer prototipos o pruebas.

## Videotutorial

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Antes de empezar

1. Un ordenador o un móvil.
2. Un monedero de Solana ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. La comisión es de 0,05 SOL; con el alquiler de cuentas y la red, el monedero necesita algo más, quizá unos 0,15 SOL; manda la página antes de enviar.
4. La dirección del token a clonar (una dirección válida de Solana).
5. Conexión estable. Si falla, prueba una red más estable o el modo global de la VPN.

## Pasos

### 1. Conecta el monedero

Abre [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

Arriba a la derecha puedes cambiar el idioma. Elige el nodo **Main**, pulsa conectar y confirma en el monedero. La imagen usa la red de prueba; para operar de verdad, elige Main.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>Conectar el monedero y elegir la red</p></figcaption></figure>

### 2. Pega el contrato del token a clonar

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>Introducir la dirección del token</p></figcaption></figure>

Si no la tienes, búscala en plataformas de mercado o en la cadena. Dónde aparece en algunas plataformas habituales:

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>Página de AVE</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Página de Dexscreener</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>Página de GMGN</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>Página de PUMP</p></figcaption></figure>

### 3. Revisa los datos leídos

Al introducir la dirección, la herramienta lee el token y rellena el formulario: nombre, símbolo, decimales, suministro, descripción y logo. Revisa que sea el token que quieres clonar.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Ver los datos del token</p></figcaption></figure>

### 4. Modifica los datos y los permisos

Cambia lo que necesites, por ejemplo el nombre o un logo nuevo (se recomienda 1000×1000; admite png, jpg y gif; si no sube, cambia de red). Lo que no cambies queda igual.

Después decide si renuncias a los permisos de actualización, congelación y acuñación. El significado es el mismo que al emitir; consulta «Opciones avanzadas» en [Crear un token en Solana](token-creation.md).

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Modificar los datos</p></figcaption></figure>

### 5. Envía y termina la clonación

Revisa y envía; cuando el monedero pida confirmar, pulsa «`Confirm`». Al terminar, la página muestra la dirección del token nuevo.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Confirmar en el monedero</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>Dirección del contrato</p></figcaption></figure>

## Resultado y avisos

* Si el aviso muestra la dirección nueva y el token aparece en «Gestionar tokens», la clonación ha terminado.
* La dirección del nuevo token es distinta y el token es totalmente independiente.
* Renunciar a permisos no se puede deshacer; confirma los permisos antes de enviar.

## Preguntas frecuentes

### P: ¿La dirección del clon será la misma?

**R:** No. En Solana cada Mint Address se genera a partir de un par de claves único. Aunque los metadatos sean iguales, el clon tiene una dirección nueva y es un proyecto independiente, sin relación de activos con el original.

### P: ¿Cuánto cuesta clonar?

**R:** Igual que crear un token normal: 0,05 SOL de comisión, más la red y el alquiler de cuentas; el total supera 0,05 SOL y manda la página antes de enviar.

### P: ¿Se puede clonar un Token-2022?

**R:** Sí. La herramienta copia sobre todo los metadatos SPL y también admite Token-2022.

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
