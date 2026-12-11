---
description: "Crea una ronda de IDO: fechas, límites, tipo de cambio y hasta 8 niveles de recompensas por referidos, con plantilla de web del proyecto."
---

# Crear un IDO

Un IDO es la forma en que un proyecto ofrece tokens al público en la cadena: los usuarios cambian la moneda indicada por los tokens del proyecto a un tipo de cambio fijo, lo recaudado entra en tiempo real en la dirección de cobro que indiques y, tras suscribirse, los usuarios reclaman sus tokens en la página del IDO.

Al crear el IDO se configuran las bases: fechas, límites, tipo de cambio y recompensas por referidos. El nombre del proyecto, el logo, el banner, las redes sociales y el token se completan después en la consola. La plataforma cobra un 2 % sobre lo recaudado.

## Antes de empezar

1. Un monedero EVM ([cómo instalar MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) con moneda nativa para la comisión de despliegue y el gas.
2. Decide con qué moneda participan los usuarios (BNB o un ERC-20).
3. Si activas recompensas por referidos y eliges pagarlas con el token del proyecto, prepara el token y deposítalo por adelantado en la consola.
4. Datos del proyecto: nombre, logo, banner, web y redes sociales. Se pueden completar después en la consola.
5. Opcional: un dominio propio, solo si quieres mostrar la web con tu dominio; no afecta a la creación del IDO.

## Pasos

### 1. Conecta el monedero y elige la red

Abre [https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56), conecta el monedero y elige la red. La comisión de despliegue y la de plataforma se muestran según la red actual.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Rellena los parámetros del IDO</p></figcaption></figure>

### 2. Configura las fechas

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Configura el inicio y el fin de la suscripción</p></figcaption></figure>

* **Inicio**: los usuarios solo pueden suscribirse a partir de esta fecha.
* **Fin**: debe ser posterior al inicio.

Ambas fechas se pueden cambiar después en la consola.

### 3. Elige con qué pagan los usuarios y el tipo de cambio

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Elige la moneda de pago y el tipo de cambio</p></figcaption></figure>

* **Moneda que pagan los usuarios (moneda de recaudación)**: con qué compran, BNB o cualquier dirección ERC-20. No es el token que reciben al final.
* **Compra mínima / máxima**: inversión mínima y máxima por dirección; vacío significa sin límite.
* **Tipo de cambio**: cuántos tokens del proyecto da 1 moneda de participación; por ejemplo `10000` significa 1 BNB = 10.000 tokens. No se puede cambiar tras crear.
* **Dirección de cobro**: lo que aportan los usuarios entra en tiempo real aquí.

### 4. Configura las recompensas por referidos (opcional)

Al activar «Recompensas por referidos» puedes definir hasta **8 niveles**; cada uno paga al referidor de ese nivel un porcentaje de la suscripción del usuario, con un máximo del 100 % por nivel.

Hay dos monedas de pago:

* **Pagar al momento con la moneda de pago**: la recompensa se envía al referidor en la moneda de participación al suscribirse el usuario.
* **Pagar con el token del proyecto**: la recompensa se convierte en tokens y se reclama junto con la suscripción del usuario. Para esta opción hay que vincular antes el token del proyecto en la consola y depositar saldo.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Configura los niveles de recompensa por referidos</p></figcaption></figure>

### 5. Dirección vanity (opcional)

En «Dirección vanity» indica un sufijo hexadecimal y pulsa «Empezar a escanear»; la página busca en segundo plano una dirección de contrato que termine con esos caracteres. También puedes crear sin escanear y se usará una dirección generada a partir de la marca de tiempo.

### 6. Elige la plantilla de web del proyecto

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Elige la plantilla de web del proyecto</p></figcaption></figure>

Al crear puedes elegir una plantilla para esta ronda de IDO; la consola la mantiene por defecto:

* **#1 Columna clásica**: negro minimalista.
* **#2 Consola del espacio profundo**: negro y oro, póster a la izquierda y consola de compra a la derecha.
* **#3 Aurora**: degradados espaciales y glassmorphism.
* **#4 Zen secuencial**: papel marfil, póster a sangre con tarjeta de suscripción a la derecha.
* **#5 Horizonte**: papel cremoso, escenas que se despliegan al hacer scroll con panel de suscripción a la derecha.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Elige la plantilla de web del proyecto</p></figcaption></figure>

### 7. Revisa las comisiones y crea

Al pie aparecen la comisión de despliegue y «2 % de comisión de plataforma sobre lo recaudado». Revisa los parámetros y pulsa «Confirmar creación del IDO»; paga la comisión y el gas en el monedero.

Si todo va bien, la página asigna a esta ronda un dominio temporal que puedes abrir para ver la web del proyecto.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Revisa las comisiones y crea el IDO</p></figcaption></figure>

## Resultado y avisos

Entra en [Mis IDO](https://www.gtokentool.com/idov2/list?chainId=56), selecciona esta ronda y abre la consola para seguir con:

* **Completar los datos del proyecto**: nombre, descripción, logo, banner, web, Telegram, Twitter, etc.; se muestran en la web del proyecto.
* **Cambiar fechas y límites**: inicio/fin, compra mínima/máxima por dirección y dirección de cobro se pueden ajustar.
* **Vincular el token del proyecto y depositar**: indica el token que recibirán los usuarios y deposítalo en el fondo de recompensas; también puedes decidir si pueden reclamar de inmediato.
* **Activar interruptores**: permitir compras repetidas, modo «aire» (recibir recompensas por referidos sin participar en el IDO), mostrar el total recaudado, importe privado virtual, etc.
* **Cambiar las recompensas por referidos**: los niveles se pueden seguir ajustando.
* **Vincular tu dominio**: compra un dominio y configúralo según la consola; una vez vinculado, la web del proyecto se abre con tu dominio. Si no sabes configurarlo, puedes pedir ayuda al administrador.

## Preguntas frecuentes

### P: ¿El dinero de los usuarios pasa primero por la plataforma?

**R:** No. Al pagar, los fondos entran en tiempo real en tu dirección de cobro; la plataforma cobra un 2 % sobre lo recaudado en el momento del pago.

### P: ¿Se puede cambiar el tipo de cambio tras crear?

**R:** No. El tipo de cambio se fija al crear; para cambiarlo hay que crear otra ronda de IDO. Las fechas, los límites y la dirección de cobro sí se pueden ajustar en la consola.

### P: ¿Cuándo reciben los usuarios sus tokens?

**R:** Hay que vincular antes el token del proyecto en la consola y depositarlo en el fondo de recompensas; luego se entrega según el ajuste «reclamar de inmediato». Si no está vinculado o el fondo no tiene saldo, no pueden reclamar.

### P: ¿Cuántos niveles de referidos hay y con qué se pagan?

**R:** Hasta 8 niveles. Se puede pagar al momento con la moneda de pago o convertir a tokens del proyecto y entregarlos al reclamar el usuario.

### P: ¿Se puede cambiar el dominio del IDO?

**R:** Sí. Al crear se asigna un dominio temporal; al vincular el tuyo, la web del proyecto se abre con tu dominio. El dominio se compra y se configura en tu proveedor.

### P: ¿Por qué falla la creación del IDO?

**R:** Lo habitual es que la fecha de fin sea anterior a la de inicio, que no se lea la moneda de participación, que el tipo de cambio o los límites tengan un formato incorrecto, que la dirección de cobro no sea válida o que al monedero le falte moneda nativa para las comisiones. La página indica el motivo antes de enviar.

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
