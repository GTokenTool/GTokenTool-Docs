---
description: Genera varios monederos EVM nuevos (dirección + clave privada) en tu navegador; cópialos o descárgalos en CSV.
---

# Generar monederos en lote

La generación en lote te da de una vez un grupo de direcciones nuevas, cada una con su clave privada y su dirección; puedes copiarlas todas o descargarlas en una tabla para usarlas después. Todo ocurre en tu navegador: no hay que conectar un monedero, no se genera ninguna transacción en cadena y no se cobra nada. A cambio, las claves privadas solo existen en este equipo, la página no tiene opción de cifrado y hay que exportarlas al momento.

## Antes de empezar

1. La página de herramientas de monedero: [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Decide cuántos generar: solo admite enteros mayores que 1 y no hay límite; si pones demasiados, la tabla se alarga mucho, así que conviene hacerlo por lotes.
3. Prepara un lugar sin conexión: una carpeta local o un gestor de contraseñas. No envíes claves privadas por herramientas de mensajería.
4. Son monederos nuevos tipo hot wallet: guárdales solo el dinero que necesites ahora; generarlos es gratis y solo pagas gas al transferirles fondos.

## Pasos

### 1. Indica la cantidad

Abre la página y escribe la «Cantidad a generar» en la tarjeta «Generar monederos en lote». El campo solo admite enteros, mínimo 1; si lo dejas vacío o pones 0, aparece un aviso en rojo y «Generar» queda bloqueado.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Indica la cantidad; antes de generar, «Copiar todo» y «Descargar tabla de claves» están en gris</p></figcaption></figure>

### 2. Pulsa generar y obtén direcciones y claves

Pulsa «Generar» y el navegador crea esa cantidad de monederos en local; cada fila muestra la dirección y la clave privada, con «Copiar clave privada» a la derecha. La clave no pasa por el servidor, así que la velocidad depende solo de este equipo.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Resultado: un monedero por fila, dirección arriba y clave abajo (las claves están ocultas)</p></figcaption></figure>

### 3. Exporta la copia de seguridad

Exporta justo después de generar. Hay dos formas:

* **Copiar todo**: copia todos los monederos al portapapeles, línea a línea, como «clave privada,dirección».
* **Descargar tabla de claves**: descarga `wallets-N.csv` con cabecera «clave privada,dirección»; al abrirlo en Excel / WPS aparecen dos columnas.

Tras pulsar, la página avisa de que se ha copiado o descargado. El resultado solo existe en la página actual: si la refrescas o la cierras, la lista se vacía, así que exporta antes de hacer otra cosa.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>Aviso tras pulsar «Copiar todo»</p></figcaption></figure>

Al pie hay un recordatorio de seguridad que dice justo esto: las claves se generan solo en local y no se suben, pero siguen existiendo en este equipo.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>Recordatorio de seguridad al pie de la página</p></figcaption></figure>

## Resultado y avisos

* Al generar obtienes las claves y la plataforma no las guarda; si refrescas o cierras, la lista se vacía y no se puede recuperar, así que exporta en el momento.
* No hay contraseña ni cifrado: el texto copiado y el CSV son texto plano; no los pongas en discos sincronizados ni los envíes por mensajería.
* No conecta monederos, no cobra y no envía transacciones; solo pagas gas cuando transfieres fondos a estas direcciones.
* Son monederos EVM normales: la misma clave sirve en BNB Chain, Ethereum, Base, Arbitrum y demás EVM, y se puede importar en MetaMask.
* La cantidad no tiene límite, pero generar demasiados alarga la tabla; por lotes es más manejable.
* Si vas a usar las direcciones nuevas para reclamar tokens o para bots, prueba primero con un importe pequeño y confirma que la importación y la copia de seguridad funcionan antes de ampliar.

## Preguntas frecuentes

### P: ¿Generar monederos cuesta algo?

**R:** No. Se generan en el navegador local, sin transacciones en cadena ni comisión de plataforma.

### P: ¿Se suben las claves privadas al servidor?

**R:** No. Solo se generan y se muestran en tu equipo; el archivo exportado lo guarda el navegador directamente en tu dispositivo.

### P: Si refresco la página, ¿siguen los monederos?

**R:** No. El resultado solo se guarda en la página actual; al refrescar o cerrar la pestaña se vacía, así que exporta con «Copiar todo» o «Descargar tabla de claves» justo después.

### P: ¿Se pueden importar en MetaMask?

**R:** Sí. Es un monedero EVM normal: se importa con su clave privada, igual que uno creado a mano.

### P: ¿Qué cadenas admite?

**R:** La misma clave sirve en todas las EVM: BNB Chain, Ethereum, Base, Arbitrum, Polygon, etc.; no hay que generarlas por cadena.

### P: ¿Cuántos puedo generar de una vez?

**R:** El campo solo exige «al menos 1» y no hay tope. En la práctica, cuanto más larga la tabla, más difícil revisarla; mejor lotes de decenas a cientos, exportar y seguir con el siguiente.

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
