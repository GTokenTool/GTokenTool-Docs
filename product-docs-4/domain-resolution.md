---
description: Compra un dominio en GoDaddy y apunta un CNAME a GTokenTool.
icon: globe
---

# Tutorial de resolución de dominio

## Comprar un dominio en GoDaddy

### 1. Abre GoDaddy y crea una cuenta

[Ir a GoDaddy](https://www.godaddy.com/es)

![Página de inicio de GoDaddy en español y búsqueda de dominio](.gitbook/assets/domain-godaddy-home-es.png)

Inicio de GoDaddy（Estados Unidos - Español）. Navegación: Dominios, Sitios web, Correo electrónico, Hosting. Marcador de posición: “Escribe el dominio que deseas”. Botón: **Buscar dominios**. Arriba a la derecha: **Inicio de sesión**.

### 2. Revisa el pie de página（idioma y enlaces legales）

El pie público actual muestra el selector de idioma/moneda y enlaces legales. **No hay logotipos de métodos de pago** en el pie público（ni en el carrito sin cuenta）. No busques iconos de pago que ya no están.

![Pie de página de GoDaddy（español）](.gitbook/assets/domain-godaddy-footer-es.png)

Pie（español）: “Estados Unidos - Español”, USD $, Legal, Política de privacidad, Cookies, “No venda mi información personal.” Sin logotipos de pago.

### 3. Busca el dominio que quieres

Escribe el nombre en el buscador. El ejemplo de abajo usa un nombre ficticio solo para el tutorial.

![Resultados de búsqueda de dominio GoDaddy（español）](.gitbook/assets/domain-godaddy-search-es.png)

Búsqueda de nombres de dominio（español）. Pestañas: RESULTADOS, HISTORIAL, FAVORITOS, DOMINIOS PREMIUM. “EXCELENTE NOMBRE”, **Cómpralo ya**. Los precios en pantalla son las ofertas vigentes de GoDaddy.

### 4. Abre el carrito

Tras elegir un dominio, abre el carrito. El carrito público se puede ver sin iniciar sesión. **Detente antes del pago.**

![Carrito de GoDaddy（UI en inglés）](.gitbook/assets/domain-godaddy-cart-en.png)

La captura del carrito público está en inglés（Your Cart, Ready for Checkout）. No se abrió el formulario de pago ni campos de tarjeta. Tampoco hay logotipos de métodos de pago en el carrito.

### 5. Completa el pago en GoDaddy

Cuando estés listo, continúa el checkout en GoDaddy y paga allí. Este tutorial no describe la entrada de tarjeta ni una compra finalizada.

## Apuntar el dominio a GTokenTool

### 1. Mis productos y DNS requieren inicio de sesión

Abrir [Mis productos](https://account.godaddy.com/products?go_redirect=disabled) sin cuenta lleva a la página de inicio de sesión. **Mis productos, el editor DNS, añadir CNAME y guardar el registro no se pueden mostrar sin una cuenta de GoDaddy.** No inventamos esas pantallas.

![Muro de inicio de sesión de GoDaddy（Mis productos）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（inglés）. Solo confirma el muro de acceso — no se abrió la UI de DNS.

Tras iniciar sesión con tu cuenta: **My Products** → elige el dominio → **DNS** → **Add New Record**.

### 2. Añadir el CNAME（tras iniciar sesión）

En la página DNS（hace falta iniciar sesión）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* Guarda el registro.

### 3. Consola GTokenTool — ajustes de dominio

En la consola de GTokenTool, abre ajustes de dominio, introduce `ido.tu-dominio` y confirma. **Ese paso de consola también necesita sesión / monedero en el sitio del producto**, así que no hay captura pública.

### 4. Resolución lista

Un dominio recién comprado puede tardar alrededor de una hora en propagarse（a menudo \~10 minutos）. Luego abre `ido.tu-dominio` para el sitio IDO. Si tras una hora sigue fallando, contacta con soporte.

### Conectar con GTokenTool

* **💬 Comunidad de Telegram**: [Únete al grupo oficial](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [Síguenos](https://x.com/gtokentool)
* **📚 Documentación**: [Leer docs](https://docs.gtokentool.com/es)
* **💻 Código abierto**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutoriales en vídeo**: [YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Divulgación de riesgos
>
> GTokenTool puede modificar, cambiar o retirar este aviso en cualquier momento, a su sola discreción y por cualquier motivo, sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción en esta plataforma. Los precios de los activos virtuales son muy volátiles y operar con ellos implica un riesgo significativo. **Invierte con cuidado.**
