---
description: "Qué es el alquiler de cuentas en Solana, por qué se devuelve y cómo se relaciona con ATA y comisiones."
---

# Alquiler en Solana

Solana guarda datos en cuentas. Ocupar almacenamiento requiere depositar **alquiler (rent)** en SOL; el importe depende del tamaño de los datos de la cuenta.

## Puntos clave

* Al recibir por primera vez un mint nuevo suele crearse una **ATA (cuenta asociada de token)** y se bloquean unos **0,00204 SOL** de alquiler (según red y tipo de cuenta).
* En la mayoría de los casos, **al cerrar la cuenta el alquiler vuelve** al propietario.
* Herramientas como [recuperar alquiler](../wallet-management/rent-withdrawal.md) de GTokenTool escanean y cierran cuentas de token que ya no necesitas para recuperarlo (con comisión de plataforma aparte).

## Diferencia con la comisión de plataforma

* **Alquiler**: depósito de almacenamiento en cadena, recuperable al cerrar.
* **Comisión de plataforma**: precio del servicio, según cada página.
* **Red**: coste que se paga a la red por cada transacción.

## Preguntas frecuentes

### P: ¿Por qué crear un pool o un mercado pide tanto SOL de golpe?

**R:** Además de la comisión de plataforma hay que crear varias cuentas de programa y pagar su alquiler (cola de OpenBook, cuenta del pool...). No es «el minero subiendo el precio», es el coste de crear cuentas.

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
