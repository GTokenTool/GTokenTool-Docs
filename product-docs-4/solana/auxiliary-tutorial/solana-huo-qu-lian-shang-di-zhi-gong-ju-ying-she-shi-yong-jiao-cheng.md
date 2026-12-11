---
description: "Entiende los tipos de dirección de Solana y comprueba mint, ATA, pools y firmas en el explorador."
hidden: true
---

# Direcciones en cadena de Solana: guía de referencia

Al emitir, crear pools o bloquear en Solana aparecen varios «tipos de dirección»: dirección de monedero, mint del token, cuenta asociada de token (ATA), pool de liquidez, Market ID y firma de transacción. Entender la relación evita enviar a la cuenta equivocada o buscar el pool incorrecto.

## Videotutorial

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Antes de empezar

1. Abre [Solscan](https://solscan.io) o [Solana Explorer](https://explorer.solana.com).
2. Ten a mano la cadena a comprobar (copiada del aviso de éxito de GTokenTool o de la actividad del monedero).
3. Elige **Mainnet**.

## Pasos

### 1. Distingue los tipos de dirección

| Tipo | Qué es | Uso típico |
| --- | --- | --- |
| Dirección de monedero | Cuenta de usuario | Cobrar, conectar DApps |
| Mint | Identificador del «contrato» del token | Resultado de emisión, elegir token al crear pool |
| ATA | Cuenta de token de un mint bajo un monedero | Tenencia, recuperar alquiler |
| Pool / AMM ID | Cuenta del pool de liquidez | Operar, retirar, quemar |
| OpenBook Market ID | Mercado de libro de órdenes (si aún aparece) | AMM oficial antiguo; GTokenTool AMM V4 lo crea solo |
| Firma (signature) | ID de una transacción | Ver detalle en el explorador |

### 2. Pega la dirección en el explorador

Pega la dirección o firma en el buscador de Solscan:

* La página del mint muestra suministro, permisos y tenedores.
* La de la transacción muestra instrucciones y cuentas internas (a menudo el mercado o pool nuevo).
* La de la cuenta muestra el saldo del token y el owner.

### 3. Compáralo con la página de GTokenTool

* Emisión correcta → guarda el **mint**.
* CreatePool correcto → guarda la **dirección del pool / LP** (si la transacción muestra una cuenta de mercado, guárdala también).
* Bloqueo → revisa la cuenta de bloqueo en la gestión y en el detalle.
* Recuperar alquiler y migrar operan sobre **ATA / cuentas de token**, no sobre el mint.

### 4. Asistente local (opcional)

Si usas el [asistente local](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant), guarda las claves cifradas solo en un dispositivo de confianza para usarlas en varias herramientas; haz copia tú mismo.

## Resultado y avisos

* Las direcciones de Solana son Base58, de unos 32–44 caracteres; **cambiar un carácter puede seguir «pareciendo» válido pero no se recupera**. Revisa completa antes de transferir. Ver [uso de direcciones](../solana-basic-knowledge/precautions-for-using-solana-addresses.md).
* No envíes tokens «a la dirección del pool» para recargar; añadir liquidez debe hacerse con la instrucción de la herramienta o del DEX.

## Preguntas frecuentes

### P: ¿Por qué la entrada del vídeo es distinta?

**R:** Tras el rediseño algunas herramientas se unificaron (por ejemplo, crear pool en CreatePool). Usa la URL actual y la tabla de esta página; el vídeo sirve como concepto.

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
