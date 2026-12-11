---
description: "Tipos de pool, permisos y diferencias entre pool interno y emisión en un clic antes de crear un token o un pool en Solana."
---

# Nociones básicas de Solana

Antes de hacer tokens y liquidez en Solana, conviene distinguir los tipos de pool, qué significa cada permiso y la diferencia entre «pool interno» y «emisión en un clic»; así se evitan muchos errores.

## Antes de empezar

1. Un monedero instalado (ver [instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Algo de SOL para red y comisiones.
3. Ten claro qué vas a hacer: emisión estándar + pool propio, o el modelo de pool interno tipo Pump.

## Puntos clave

### Tipos de pool habituales (en Raydium)

* **AMM / AMM V4 (a menudo «V2 estándar»)**: relacionado con el mercado de OpenBook; en CreatePool de GTokenTool, AMM V4 lo crea automáticamente. La ruta tradicional soporta poco Token-2022.
* **CPMM**: pool de producto constante más nuevo, normalmente **sin** OpenBook propio y mejor para Token-2022.
* **CLMM**: liquidez concentrada (estilo Uniswap V3), con rango de precio; parámetros más complejos, permite un rango de market making más «estable».

En GTokenTool todas estas entradas están en [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).

### Qué hace cada permiso

* **Renunciar a actualización**: no se pueden cambiar nombre, logo ni otros metadatos.
* **Renunciar a congelación**: no se pueden congelar cuentas de tenedores; muchos DEX exigen que ya se haya renunciado.
* **Renunciar a acuñación**: no se pueden crear más tokens; el suministro queda fijo.

Tras renunciar normalmente **no se recupera**; planifícalo antes de emitir.

### Pool interno vs emisión en un clic

| Tipo | Fondo | Propiedad del token | Control |
| --- | --- | --- | --- |
| Emisión en pool interno (tipo Pump) | Lo gestiona la curva/mecanismo interno | El proyecto puede no tener todo el circulante al inicio | Muchas restricciones del mecanismo |
| Emisión en un clic (SPL) | Hay que [crear el pool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) | Los tokens llegan primero a tu monedero | Permisos y pool más autónomos |

### ¿Hay que llenar el pool con todo el suministro?

No. La primera inyección puede ser una parte; decide cuánto reservar (sin superar saldo ni suministro).

### ¿Se puede comprar el pool hasta 0?

Con producto constante, los tokens del pool bajan al comprar y el precio sube; teóricamente tiende a 0 pero no se «agota». **No** envíes tokens directamente a la dirección del pool; una transferencia errónea puede perder fondos.

### ¿A quién va el dinero de las compras?

El dinero entra en las **reservas del pool**, no en la dirección del proyecto. Para monetizar, el proyecto debe [retirar liquidez](../liquidity-management/remove-liquidity.md) según las reglas (con LP y sin quemar/bloquear).

## Preguntas frecuentes

### P: ¿Cómo evito que se retire el pool?

**R:** Puedes [quemar liquidez](../liquidity-management/burn-liquidity.md) o [bloquear el LP](../lock/create-lock.md); no es lo mismo: quemar renuncia para siempre, bloquear impide moverlo hasta vencer.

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
