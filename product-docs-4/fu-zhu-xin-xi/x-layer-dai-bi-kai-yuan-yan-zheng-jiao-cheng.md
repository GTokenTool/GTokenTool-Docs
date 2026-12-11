---
description: Verificar el código de un token de X Layer en OKLink
---

# Verificar el código de un token de X Layer

Mucha gente crea un token con GTokenTool y no sabe cómo abrirlo. Este tutorial explica cómo verificar el código de un token de X Layer (cadena OK).

## ¿Qué es abrir el código?

Abrir el código es mostrar el código del contrato completo para que cualquiera pueda verlo en el explorador de bloques; así se comprueba de un vistazo si hay puertas traseras. El objetivo es dar confianza a los usuarios.

## Pasos para abrir un token de X Layer

### 1. Entra en la gestión de tokens

Primero entra en la gestión de tokens: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Elige la cadena X Layer y conecta el monedero.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Conectar el monedero y elegir X Layer</p></figcaption></figure>

### 2. Elige el token y entra en la consola

### 3. Pulsa «Ir al explorador de bloques»

### 4. Pulsa «Contrato»

### 5. Pulsa «Verificar contrato»

### 6. Rellena los parámetros

**Dirección del contrato:** la del token.

**Tipo de compilador:** Solidity (SingleFile)

**Versión del compilador:** v0.8.6+commit.11564f7e

Rellena y pulsa «Siguiente».

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Rellenar los parámetros</p></figcaption></figure>

### 7. Elige las opciones

**Optimización:** Sí

**Runs:** 200

**Basado en IR:** No

**Licencia:** MIT License (MIT)

**Versión de la máquina virtual:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Elegir las opciones</p></figcaption></figure>

### 8. Copia el código fuente

Vuelve a la consola y pulsa «Copiar código fuente».

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Copiar el código fuente</p></figcaption></figure>

Pégalo en la página de verificación.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Pegar el código del contrato</p></figcaption></figure>

### 9. Pulsa «Enviar»

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Pulsar «Enviar»</p></figcaption></figure>

Espera un poco y la verificación estará lista.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Verificación completada</p></figcaption></figure>

Pulsa la dirección del contrato y luego «Contrato» para ver que ya está abierto.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Código del contrato verificado</p></figcaption></figure>

### Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
