---
description: Los problemas más comunes y cómo resolverlos
---

# Solución de errores frecuentes

Aquí se agrupan los problemas habituales por situación, con pasos rápidos de diagnóstico y soluciones. Si no se resuelve, pide ayuda en el [Telegram oficial](https://t.me/gtokentool).

{% hint style="warning" %}
Antes de hacer cualquier «Reset» o «Remove», asegúrate de tener bien la frase semilla o la clave privada. Un error puede dejar los activos irrecuperables.
{% endhint %}

### 1. Problemas de conexión del monedero

**Síntoma:** la DApp no conecta o no aparece la ventana de autorización.

**Pasos:** 1. Confirma que el monedero está desbloqueado y en el navegador o app correctos. 2. Comprueba la red (mira el selector de red de MetaMask). 3. Cierra y abre la extensión o app; si sigue, cambia de RPC. 4. Si usas extensión, limpia la caché de la página o prueba en incógnito u otro navegador. 5. Desactiva bloqueadores de anuncios o extensiones de privacidad que bloqueen ventanas.

### 2. Transacción fallida / revert

**Síntoma:** la transacción se incluye pero falla, con un error de revert.

**Pasos:** 1. Mira el motivo exacto en el explorador. 2. Revisa los parámetros: dirección, cantidad, método. 3. En ERC-20, confirma que hay approve suficiente. 4. Si es una llamada a contrato, revisa la lógica (lista blanca, mínimo de tenencia, pausa). 5. En despliegues, revisa el constructor y los parámetros.

**Consejo:** reproduce en testnet; si es allowance, haz approve antes; si es lógica del contrato, el desarrollador debe corregirlo o seguir sus reglas.

### 3. Gas insuficiente / fallo de estimación

**Síntoma:** insufficient funds, no se estima el gas o la transacción queda pendiente.

**Pasos:** 1. Confirma que tienes la moneda nativa de la cadena (ETH/BNB/OKB/XPL), no solo tokens. 2. En cadenas con pago alternativo, comprueba si hace falta gas nativo mínimo. 3. Si está pendiente mucho, usa «Speed up» o «Cancel» en el monedero. 4. Si no estima, cambia de RPC y reintenta. 5. Si falla a menudo, puede ser el nodo o un contrato muy pesado; usa un nodo de pago o divide la llamada.

### 4. Transacción atascada en pendiente

**Síntoma:** la transacción no falla ni confirma.

**Pasos:** 1. Compara el gas price con la media de la cadena. 2. Si es bajo, usa «Speed up» o reemplaza con el mismo nonce y más gas. 3. Para cancelar, envía con el mismo nonce y más gas una transacción vacía (haz copia de la frase semilla antes). 4. Si el nodo no está sincronizado, cambia de nodo.

### 5. El token no aparece o el contrato no está verificado

**Síntoma:** la transacción salió bien pero el monedero no muestra el token, o el contrato no está verificado.

**Pasos:** 1. Confirma que estás en la red correcta. 2. Añade el token a mano con su contrato y estándar. 3. Si no está verificado, búscalo en el explorador y sigue sus instrucciones de verificación. 4. Si la dirección empieza por 0x y hay un evento Transfer, el token está en cadena y solo falta el metadato en el monedero.

**Consejo:** añade el token con decimales correctos; conviene verificar el código para dar confianza.

### 6. Approve y riesgo de robo

**Síntoma:** tras aprobar un contrato no puedes revocar o temes un robo.

**Pasos y consejos:** 1. Usa Revoke.cash o las aprobaciones del explorador para revisar y revocar. 2. No des approve infinito a contratos desconocidos; usa el mínimo o uno puntual. 3. Revisa periódicamente las aprobaciones y revoca las de riesgo.

### 7. «Red incorrecta» o parámetros de cadena erróneos

**Síntoma:** MetaMask avisa de red incorrecta o la transacción falla por chain ID.

**Pasos:** 1. Comprueba RPC URL y Chain ID en los ajustes del monedero. 2. Si usas RPC propio, confirma que RPC, Chain ID y símbolo coinciden. 3. En cadenas nuevas (Plasma, X Layer), comprueba si hace falta la moneda de gas (OKB, XPL, etc.).

### 8. Monederos hardware (Ledger/Trezor)

**Síntoma:** la firma se queda esperando o el dispositivo no detecta la petición.

**Pasos:** 1. Actualiza el firmware y la app de gestión (Ledger Live). 2. Usa el puente oficial al conectar. 3. Si rechazas la firma, comprueba que el dispositivo muestra bien el importe, el destino y la cadena. 4. Algunas llamadas complejas requieren confirmar datos extra; léelos con calma.

### 9. Comandos rápidos de autodiagnóstico (avanzado)

* Cambiar de RPC: añade o cambia a un nodo estable (Infura/Alchemy/QuickNode).
* Reiniciar la cuenta de MetaMask (solo borra el historial local, no los activos): «Settings → Advanced → Reset Account». Haz copia de la frase semilla antes.
* Ver nonce y reemplazar: consulta el último nonce en el explorador y envía con el mismo nonce.

**Nota:** con GTokenTool, el 90 % de los problemas son de **configuración del monedero** o de **red**.

{% hint style="success" %}
1. Refresca la página y cambia de red.
2. Limpia la caché del monedero (MetaMask: Settings > Advanced > Reset).
3. Comprueba el estado del Tx Hash en el explorador.
{% endhint %}

### Errores y soluciones de un vistazo

| Mensaje | Causa | Solución |
| :--- | :--- | :--- |
| **Out of Gas** | Gas Limit bajo | Sube el Gas Limit a 500k+. GTokenTool usa valores seguros por defecto. |
| **Nonce Too Low/High** | Conflicto de nonce | El monedero espera la anterior; espera o pon el siguiente nonce a mano. |
| **Insufficient Funds** | Saldo insuficiente | Confirma la moneda de gas (BNB/ETH/OKB) y reserva 0,1. |
| **Replacement Transaction** | Firma duplicada | Cancela la anterior o acelera con más priority fee. |
| **RPC Error / Network Not Found** | RPC caído | Cambia a otro RPC. |
| **User Rejected** | Firma rechazada | Revisa la ventana y reconecta. |
| **Contract Deployment Failed** | Código o parámetros | Revisa que el suministro sea >0 y sin caracteres raros; prueba en testnet. |
| **Low Gas Price** | Propina baja | Sube el priority fee a 1 Gwei o más. |
| **Execution Reverted** | Lógica del contrato | Mira el Tx; suele ser un pool o LP inexistente. |
| **MetaMask Stuck** | Bug de estimación | Activa «Advanced Gas» y pon valores manuales. |

**¿Sigue sin resolverse?** Pide ayuda con capturas en el [Telegram oficial](https://t.me/gtokentool).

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
