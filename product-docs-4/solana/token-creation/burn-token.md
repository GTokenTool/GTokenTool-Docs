---
description: "Quema tokens del monedero actual y reduce el suministro total. La quema no se puede deshacer."
---

# Quemar tokens en Solana

La herramienta de quema de GTokenTool destruye los tokens de tu monedero: desaparecen permanentemente del monedero y el suministro total baja. No hay que escribir contratos: eliges token, cantidad y confirmas en el monedero.

Los proyectos la usan para planes deflacionarios o campañas de quema y para mostrar compromiso a largo plazo. Ojo: quemar no garantiza que el precio suba.

## Antes de empezar

1. Un monedero de Solana, como Phantom ([instalar Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL suficiente. La quema cuesta 0,01 SOL; el gas lo paga aparte el monedero conectado.
3. La dirección del token y la cantidad a quemar; los tokens deben estar en el monedero conectado.

## Pasos

### 1. Conecta el monedero

Abre la página de quema de [GTokenTool](https://www.gtokentool.com): [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

Pulsa conectar arriba a la derecha, elige Phantom y el nodo **Main**. La imagen usa la red de prueba; para operar de verdad, elige Main.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Conectar el monedero y elegir la red</p></figcaption></figure>

### 2. Indica el token

En «Dirección del token» pega la dirección. Al cargar, la página muestra los datos; confirma que es el token correcto.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Introducir el token y cargar los datos</p></figcaption></figure>

### 3. Indica la cantidad

En «Cantidad a quemar» escribe la cantidad o pulsa 25 %, 50 %, 75 % o todo para rellenar por proporción. Debajo se muestra el saldo quemable del monedero para comprobar.

{% hint style="warning" %}
La quema es irreversible: los tokens destruidos salen para siempre de la circulación.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Introducir o elegir la cantidad</p></figcaption></figure>

### 4. Envía la quema

Revisa la cantidad y pulsa «`Confirmar quema`»; confirma en el monedero. Al terminar, la página avisa de que la quema salió bien.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Confirmar en el monedero</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Aviso de éxito</p></figcaption></figure>

## Resultado y avisos

* Si la página avisa de éxito, el saldo del monedero y el suministro total bajan en consecuencia.
* Antes de quemar, asegúrate de entender el objetivo y su impacto en el modelo económico.
* La quema es irreversible: una vez ejecutada, los tokens salen para siempre. Revisa la cantidad, un error puede costar dinero.

## Preguntas frecuentes

### P: ¿Qué significa cerrar la cuenta?

**R:** Cada token nuevo que recibes crea una cuenta de almacenamiento bajo tu dirección en Solana. «Cerrar la cuenta» destruye todos los tokens de esa cuenta y la cierra. No afecta al monedero y no hay que preocuparse.

### P: ¿Se pueden quemar NFT?

**R:** Aquí se refiere a los LP de los pools. En Orca los LP son NFT y por ahora no se pueden quemar (quemar pool); los que se pueden quemar son los LP de Raydium y Meteora.

### P: Tras quemar el pool, ¿se puede retirar la liquidez?

**R:** No. Tras quemar el pool, la liquidez no se puede retirar nunca.

### P: ¿Se puede deshacer la quema?

**R:** No. Los tokens se eliminan para siempre.

### P: ¿La quema sube el precio?

**R:** No lo garantiza, aunque reducir el suministro puede crear escasez.

## Conecta con GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
