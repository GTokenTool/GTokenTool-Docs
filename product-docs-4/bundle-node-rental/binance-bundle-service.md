---
description: >-
  Integra la API Bundle de Binance/BSC de GTokenTool—similar a Jito en Solana,
  anti-MEV con tip, 0.001 BNB por hash.
icon: book
---

# Guía de integración Bundle de Binance

GTokenTool ofrece un servicio similar a Jito de Solana. Con solo añadir un tip puedes agrupar transacciones y ayudar a evitar bots sandwich. Cada hash cuesta solo 0.001 BNB. A continuación, el tutorial de uso.

## Parámetros de la solicitud

Simplificamos el payload. Enviar una transacción bundle solo requiere dos parámetros: simple y rápido.

`txs` puede incluir hasta 50 metadatos de transacción.

`maxBlockNumber` puede ser como máximo 100 bloques después del bloque actual y no puede ser menor que el bloque actual.

URL de la solicitud: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parámetro      | Obligatorio | Formato   | Ejemplo                   | Notas                                                                                                                                                                                       |
| -------------- | ----------- | --------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Sí          | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | Metadatos de raw tx firmadas Nota: la primera raw tx debe transferir a nuestra dirección. Precio: 0.001 BNB por transacción. Dirección de cobro: 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | Sí          | uint64    | 39177941                  | Número máximo de bloque en el que este bundle sigue siendo válido                                                                                                                           |

### Ejemplo de solicitud <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

Envía este JSON al endpoint superior con `Content-Type: application/json`.

### Ejemplo de respuesta <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Correcto**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Error**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.Preguntas frecuentes: mensaje `nonce too low`

Causa: cuando una misma dirección usa varios servicios de binding a la vez (p. ej. approve + compra), cada transacción necesita un nonce distinto.

### 🤝 Conectar con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Comunidad de Telegram**: [Únete al grupo oficial](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [Síguenos para novedades](https://x.com/gtokentool)
* **📚 Documentación oficial**: [Ver docs de GitBook](https://docs.gtokentool.com/es)
* **💻 Código abierto**: [Repositorio en GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutoriales en vídeo**: [Suscríbete en YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Aviso de riesgo y descargo de responsabilidad
>
> GTokenTool se reserva el derecho de modificar, cambiar o cancelar este aviso en cualquier momento, a su entera discreción y por cualquier motivo, sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. El precio de los activos virtuales es muy volátil y operar con ellos conlleva un riesgo elevado. **Invierte con cautela.**
