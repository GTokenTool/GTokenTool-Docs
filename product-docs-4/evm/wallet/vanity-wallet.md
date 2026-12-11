---
description: Genera en tu navegador un monedero EVM normal con un sufijo fácil de recordar, como 8888.
---

# Monederos vanity

El monedero vanity genera claves privadas sin parar, deriva las direcciones y las compara hasta que una acaba con el prefijo o el sufijo elegido (el sufijo 8888 es el más habitual). El resultado es un monedero EVM normal, sin permisos adicionales, que puedes importar directamente en MetaMask.

## Antes de empezar

1. La página de herramientas de monedero: [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. El prefijo o sufijo que quieres. En hexadecimal solo hay `0-9` y `a-f`, por ejemplo `8888`, `6666` o `abcd`.
3. Cuantos más caracteres, más lento: 3 caracteres tardan segundos, 4 alrededor de medio minuto y 5 pueden tardar más de diez minutos.

## Pasos

### 1. Indica el prefijo o el sufijo

Abre la página y escribe los caracteres en «Sufijo»; si quieres prefijo, rellena «Prefijo (opcional)», sin `0x`.

<figure><img src="../../.gitbook/assets/wallet-vanity-form.png" alt=""><figcaption><p>Indica el prefijo o el sufijo y empieza a escanear</p></figcaption></figure>

### 2. Empieza a escanear

Pulsa «Empezar a escanear» y el navegador generará claves y comparará direcciones en local. Puedes dejarlo funcionando; no cierres la página.

### 3. Guarda la dirección y la clave

Cuando encuentra una dirección con el prefijo o el sufijo, se detiene y muestra la dirección y la clave privada. Pulsa «Copiar clave privada» o «Descargar copia de seguridad» y guárdala sin conexión al momento.

<figure><img src="../../.gitbook/assets/wallet-vanity-result.png" alt=""><figcaption><p>Al encontrar coincidencia, muestra la dirección y la clave privada</p></figcaption></figure>

## Resultado y avisos

* El monedero vanity es un monedero EVM normal, sin permisos extra; solo tiene una dirección fácil de recordar y reconocer.
* La clave se genera solo en local y no se sube al servidor; aun así, existe en este equipo.
* No envíes claves privadas por mensajería; en un ordenador compartido, borra los datos del navegador al terminar.
* Los vanity se suelen usar como monederos de bots o de quema; para fondos a largo plazo, usa un monedero hardware.

## Preguntas frecuentes

### P: ¿Es seguro un monedero vanity?

**R:** La clave se genera en tu equipo, igual que cualquier monedero propio; guárdala sin conexión y úsalo como hot wallet.

### P: ¿Cuánto tarda un sufijo de 4 caracteres?

**R:** Depende de la combinación, desde segundos hasta decenas de minutos. Déjalo escaneando sin refrescar la página.

### P: ¿Se puede usar como monedero principal?

**R:** Sí, pero los vanity se suelen usar como monederos de bots o de importes pequeños; para fondos a largo plazo se recomienda un monedero hardware.

### P: ¿Se pueden generar varios a la vez?

**R:** Sí; usa «Generar monederos en lote» para crear un grupo de direcciones y claves.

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
