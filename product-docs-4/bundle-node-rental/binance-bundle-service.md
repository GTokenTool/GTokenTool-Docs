---
description: Llama al endpoint de bundle de Binance de GTokenTool con txs y maxBlockNumber.
icon: book
---

# Guía de integración del Bundle Binance

GTokenTool ofrece un servicio de bundle similar a Jito en Solana. Añade un tip, envía varias transacciones en el mismo bundle y reduce el riesgo de sandwich bots. Cada hash cuesta 0.001 BNB.

## Antes de empezar

1. Cartera que pueda firmar raw transactions en BNB Chain.
2. BNB suficiente para el tip (0.001 BNB por transacción del bundle) más el gas.
3. Dirección de comisión: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## Parámetros

Endpoint: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parámetro      | Obligatorio | Tipo      | Notas                                                         |
| -------------- | ----------- | --------- | ------------------------------------------------------------- |
| txs            | Sí          | \[]string | Raw tx firmadas; la primera paga la comisión (0.001 BNB / tx) |
| maxBlockNumber | Sí          | uint64    | Como máximo 100 bloques por delante                           |

## Pasos

1. Firma primero el tip.
2. Añade el resto de raw transactions (máx. 50).
3. Define maxBlockNumber.
4. Haz POST.

Página de API; sin capturas de UI del producto.

## Conecta con GTokenTool

* **Comunidad de Telegram**: [Únete al grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [Síguenos](https://x.com/gtokentool)
* **Documentación**: [Ver en GitBook](https://docs.gtokentool.com/es)
* **Código abierto**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriales en video**: [Canal de YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de riesgo y descargo de responsabilidad**
>
> GTokenTool puede modificar, cambiar o retirar este aviso en cualquier momento, a su sola discreción y por cualquier motivo, sin previo aviso.
>
> La información anterior es solo de referencia. GTokenTool no recomienda ni garantiza ningún activo virtual, producto o promoción de esta plataforma. Los precios de los activos virtuales son muy volátiles y operar con ellos implica un riesgo significativo. **Invierte con cuidado.**
