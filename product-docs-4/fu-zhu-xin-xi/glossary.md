---
---

# Glosario de términos

{% hint style="success" %}
**Nota:** los ejemplos de esta documentación usan BNB Chain, pero sirven igual para todas las cadenas EVM, incluidas Base, la red principal de ETH, X Layer, Polygon y otras L2.

La lógica y la interacción son básicamente las mismas; solo hay que cambiar la configuración de red y la moneda nativa según la cadena que uses.
{% endhint %}

### Conceptos básicos

| Término | Descripción |
| --- | --- |
| Transacción (Tx) | Operación que cambia el estado en cadena (transferir o llamar a un contrato). |
| **Hash de transacción (Tx Hash)** | **Identificador único de la transacción; sirve para consultar su estado.** |
| Nonce | Contador de transacciones enviadas por la cuenta; se puede reemplazar una no confirmada con el mismo nonce y más gas. |
| Gas / Gas Price / Gas Limit | Coste de ejecución / precio máximo por unidad; la unidad habitual es Gwei. |
| Unidades de BNB | 1 BNB = 10^9 Gwei = 10^18 Wei. |
| Nodo RPC | Punto de entrada para interactuar con la cadena (HTTP/WS). |
| Confirmaciones | Bloques añadidos después; cuantas más, más seguro. |
| EOA / cuenta de contrato | La cuenta externa la controla una clave privada; la del contrato, el código. |

### Tokens y estándares

| Término | Descripción |
| --- | --- |
| **BEP-20** | **Estándar de token fungible de BSC (similar a ERC-20).** |
| **BEP-721 / 1155** | **Estándar de NFT y mixto (similar a ERC-721/1155).** |
| BEP-2 (Beacon Chain) | Estándar de BNB Beacon Chain (no EVM), incompatible con BEP-20; requiere puente. |
| WBNB (Wrapped BNB) | BNB nativo envuelto como BEP-20 para interactuar con contratos. |
| Decimales | Precisión del token; habitualmente 18. |
| Mint / Burn | Acuñar / destruir tokens. |
| BEP-95 (quema de comisiones) | La red quema parte del gas en tiempo real, lo que da a BNB un mecanismo deflacionario (no depende del contrato del token). |
| Tokenomics | Diseño económico del token: impuestos, reparto, desbloqueos, etc. |

### Transacciones y aprobaciones

| Término | Descripción |
| --- | --- |
| Approve / Allowance | Permitir que un contrato gaste tus tokens; se puede revocar con Revoke. |
| Permit (EIP-2612) | Aprobación por firma, sin un approve en cadena. |
| Slippage | Variación de precio tolerada. |
| Reemplazar transacción (Speed Up/Cancel) | Sustituir una no confirmada con más gas y el mismo nonce. |
| Revert | Ejecución fallida que aun así consume gas. |
| Batch/Multicall | Ejecutar varios pasos en una sola operación. |

### DEX y liquidez (AMM)

| Término | Descripción |
| --- | --- |
| AMM | Modelo de market maker automático (producto constante, etc.), sin libro de órdenes. |
| Pool de liquidez (LP Pool) | Dos activos aportados en proporción para el trading. |
| LP token | Representa tu parte del pool y tu derecho a comisiones. |
| Router/Factory | Entrada de swaps y contrato que crea pares. |
| Multi-Hop | Pasar por varios pools para mejor precio. |
| Price impact | Impacto inmediato de tu orden en el precio del pool; cuanto mayor, más se aleja del esperado. |
| Pérdida impermanente (IL) | Pérdida potencial del market making frente a mantener. |

### Seguridad obligatoria

| Término | Descripción |
| --- | --- |
| **Frase semilla/clave privada** | **Credencial raíz de los activos; nunca hagas capturas, ni pegues ni subas.** |
| **Riesgo de aprobación infinita** | **Una aprobación máxima puede ser explotada; aprueba importes concretos y revoca periódicamente.** |
| Límite máximo de transacción/tenencia (MaxTx / MaxWallet) | Algunos tokens limitan el tamaño por operación y por dirección; si te pasas, falla o no vende. Revisa los valores actuales y los límites. |
| Rug Pull | Retirada de LP o acuñación masiva que hunde el token. |
| Lista negra/impuesto/interruptor de trading | El administrador puede cambiarlos; revisa los permisos del contrato. |
| Proxy actualizable | Cambia el contrato de lógica; requiere multifirma + timelock. |
| Contrato falso | Usa solo fuentes autorizadas y anuncios oficiales. |
| MEV/sándwich | Te rodean antes y después por un slippage excesivo. |
| Airdrop/Dusting | Tokens desconocidos que llegan para que interactúes o apruebes; no operes ni apruebes tokens de origen desconocido. |

{% hint style="info" %}
**Lista mínima de comprobación:**
* ¿Está verificado el contrato?
* ¿Los permisos permiten cambiar impuestos/lista negra/pausa/acuñación?
* ¿Está bloqueada la liquidez (LP)?
* ¿Hay multifirma + timelock?
{% endhint %}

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
