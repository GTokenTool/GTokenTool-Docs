---
description: Comprar un dominio en GoDaddy y apuntarlo a un sitio de IDO
---

# Tutorial de resolución de dominios

Este artículo tiene dos partes: comprar un dominio en GoDaddy y apuntarlo al sitio de IDO de GTokenTool; al final, vincular el dominio en la consola del IDO.

## Antes de empezar

1. Una cuenta de GoDaddy y un método de pago válido.
2. Un proyecto IDO ya creado (con acceso a «Dominio» en la consola).
3. Un dominio pensado, por ejemplo `tumarca.com`.

## 1. Comprar un dominio en GoDaddy

### 1. Abre la web de GoDaddy y crea una cuenta

[Ir a la web de GoDaddy](https://www.godaddy.com/)

### 2. Baja hasta el final y elige el método de pago

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>Elegir el método de pago</p></figcaption></figure>

### 3. Elige el dominio y añádelo al carrito

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>Elegir el dominio</p></figcaption></figure>

### 4. Pulsa continuar para ir al carrito

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>Ir al carrito</p></figcaption></figure>

### 5. Pulsa «Estoy listo para pagar»

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>Listo para pagar</p></figcaption></figure>

### 6. Completa el pago

Sigue las indicaciones; el dominio aparecerá en «Mis productos».

## 2. Apuntar el dominio al sitio de IDO

### 1. Abre «Mis productos»

[Ir a Mis productos](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>Mis productos</p></figcaption></figure>

### 2. Elige el dominio y pulsa DNS

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>Entrar en DNS</p></figcaption></figure>

### 3. Pulsa «Añadir registro»

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>Añadir registro</p></figcaption></figure>

### 4. Rellena como en la imagen y guarda

* Tipo: `CNAME`
* Nombre: `ido`
* Valor: `dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>Rellenar el registro CNAME</p></figcaption></figure>

### 5. Vincula el dominio en la consola del IDO

Abre «Dominio» en la consola del IDO, escribe `ido.tudominio.com` (por ejemplo `ido.example.com`) y confirma.

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>Vincular el dominio en la consola</p></figcaption></figure>

### 6. Espera a que se propague

Un dominio nuevo puede tardar unas 1 hora, normalmente 10 minutos. Cuando se propague, `ido.tudominio.com` abrirá el sitio.

## Resultado y avisos

* El registro es `CNAME`, no A; el valor fijo es `dns.gtokentool.com`.
* El nombre del registro es solo `ido`, sin el dominio; en la consola se vincula la dirección completa `ido.tudominio.com`.
* El DNS nuevo tarda entre 10 minutos y 1 hora; no cambies el registro cada poco mientras esperas.
* Si tras 1 hora no abre, comprueba que el CNAME se guardó y avisa en el Telegram oficial.

## Preguntas frecuentes

### P: ¿Cuánto tarda el DNS?

**R:** Normalmente unos 10 minutos; un dominio nuevo puede tardar hasta 1 hora.

### P: ¿Qué valor lleva el CNAME?

**R:** Siempre `dns.gtokentool.com`; el nombre del registro es `ido`.

### P: ¿Por qué no abre tras vincular?

**R:** Espera a que se propague el DNS, confirma que la consola tiene `ido.tudominio.com` y que el CNAME no lo pisa otro registro.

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
