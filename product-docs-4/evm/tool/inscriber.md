---
description: Escribe texto o datos hexadecimales en el calldata de una transacción, con un monedero o en lote desde varios.
---

# Inscripciones EVM: escribir cadenas en los datos de la transacción

Una inscripción no llama a un contrato de acuñación: coloca un texto UTF-8 o datos hexadecimales tal cual en el calldata de una transacción enviada al propio monedero actual, con 0 de moneda nativa. Que la transacción salga bien solo significa que los datos están en la cadena; si la inscripción es válida lo decide el indexer del protocolo correspondiente.

## Antes de empezar

1. Abre la herramienta de inscripción: [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56) y cambia la barra superior a la red donde quieres dejar los datos.
2. Prepara el contenido: texto normal, un JSON estilo BSC-20 o directamente calldata hexadecimal. El límite por inscripción es de 64 KB y cuanto más largo, más gas.
3. Para una inscripción con un monedero basta con conectarlo; para el lote con varios monederos hay que importarlos o generarlos antes en la caja fuerte local. Solo se paga gas; no hay comisión de plataforma.

## Pasos

### 1. Elige una plantilla o escribe el contenido

En la esquina superior derecha de la tarjeta «Datos de la inscripción», cambia entre «Modo texto» y «Hexadecimal»; en «Plantilla» puedes elegir «Texto genérico · Raw», «Plantilla BSC-20 Mint» o «JSON personalizado»; al pulsar «Rellenar plantilla» se escribe en el cuadro y luego lo ajustas. Debajo del cuadro se muestran los bytes en tiempo real, por ejemplo «59 bytes · límite 64 KB por inscripción».

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Rellena una plantilla o escribe el contenido; debajo aparecen los bytes</p></figcaption></figure>

La página codifica en UTF-8 tal cual: no altera el orden del JSON ni añade caracteres; lo que escribes es lo que sube a la cadena.

### 2. Revisa la vista previa

A la derecha, «Vista previa» lista toda la información clave antes de firmar: monedero emisor, dirección de destino (el propio monedero), importe adjunto `0 BNB`, saldo del monedero, gas estimado y consumo, y el calldata final con el hash del contenido.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>Revisa el calldata final y el gas estimado antes de firmar</p></figcaption></figure>

Puedes pulsar «Copiar» junto a Calldata para guardar una copia; el hash del contenido debe coincidir con el que hayas comprobado en otro sitio.

### 3. Abre los ajustes avanzados si hace falta

En «Ajustes avanzados» puedes rellenar «Gas Price (Gwei)» (vacío = automático), «Gas Limit» (vacío = estimación automática), «Número de ejecuciones» (1–50 por monedero) y el retardo mínimo/máximo (segundos); en modo lote también se elige «Monederos en paralelo» (de 1 a 5; 1 es secuencial).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Ajustes avanzados: gas, ejecuciones, retardo y paralelismo</p></figcaption></figure>

### 4. Comprueba e inscribe

Pulsa «Comprobar e inscribir» y se abre la ventana «Confirmar transacción de inscripción»: monedero, cadena, destino, importe adjunto, tamaño de datos y el contenido completo que se va a escribir. Revísalo y pulsa «Firmar y enviar», confirmando en el monedero.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>La ventana de confirmación lista monedero, cadena, tamaño y contenido</p></figcaption></figure>

## Resultado y avisos

* Al confirmarse la transacción, los datos quedan en su calldata; «Registro de ejecución local» guarda el hash y el estado, y «Copiar registro» permite exportarlo para comprobarlo.
* Que la inscripción salga bien no equivale a que el Mint salga bien: si el ticker aparece por primera vez, el suministro y los saldos los calcula el indexer del protocolo; la página no simula ese estado.
* Con un mismo monedero se lee antes el nonce pendiente y se difunde de forma consecutiva con nonce + 1, esperando los recibos al final; si otra pestaña del mismo navegador está inscribiendo, la página bloquea la segunda ejecución.
* El lote con varios monederos firma uno a uno con los de la caja fuerte cifrada local; las claves no se suben. Marcar «Continuar con los demás si uno falla» permite saltar el monedero fallido.
* Una vez en la cadena, el contenido no se puede cambiar; compara el calldata y el hash antes de enviar.

## Preguntas frecuentes

### P: ¿Por qué el destino es «el propio monedero»?

**R:** Estas inscripciones no tienen contrato de acuñación: los datos son el contenido de la transacción. Enviarla a uno mismo no transfiere nada; solo escribe el calldata en la cadena.

### P: ¿Hay que indicar un contrato?

**R:** No. La herramienta construye una transacción EVM normal, así que solo hacen falta el contenido, el monedero y la red.

### P: ¿En el lote hay que confirmar monedero a monedero?

**R:** No. El modo lote firma en local con los monederos de la caja fuerte y envía uno a uno en orden (o con el paralelismo elegido); las claves solo están en local y no se suben.

### P: ¿Cuánto cabe en una inscripción?

**R:** Hasta 64 KB por inscripción. Cuanto más grande el contenido, mayor el calldata y más gas; si se pasa del límite, se avisa debajo del cuadro.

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
