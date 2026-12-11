---
description: Adicionar liquidez a uma pool STON.fi existente, com o outro lado calculado pela proporção da pool.
---

# Como adicionar liquidez na TON

A ferramenta de adição de liquidez coloca fundos em uma pool STON.fi que **já existe**: escolha o par, informe a quantidade de um dos lados e a página calcula o outro lado pela proporção atual da pool; confirmando, você recebe os LPs. Perfeito para reforçar a posição depois de criar a pool.

A taxa da plataforma é de **2 TON por operação de carteira**, com o Gas da rede à parte. Dá para conectar a carteira ou importar chave privada / frase de recuperação e assinar localmente.

## Antes de começar

1. Uma carteira Tonkeeper ([como instalar a Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), ou a chave privada / frase de recuperação que vai importar.
2. A pool de destino já existente e o par que você quer reforçar (por exemplo TON / USD₮).
3. TON e o Jetton correspondente na carteira, com os dois lados preparados na proporção da pool.
4. Taxa da plataforma de 2 TON por operação de carteira, mais o Gas da rede.

## Passo a passo

### 1. Abra a página de adição de liquidez

Abra: [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="Adição de liquidez"><figcaption><p>Página de adição de liquidez</p></figcaption></figure>

### 2. Escolha o par

Em «Escolha do par», confirme a moeda base e a moeda de cotação e selecione a pool correspondente na STON.fi.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="Escolha do par"><figcaption><p>Em destaque: confirme o par, como TON / USD₮</p></figcaption></figure>

### 3. Defina as quantidades

Em «Definição das quantidades», preencha a quantidade de um dos lados:

* **Cálculo automático:** informe um lado e o outro é calculado pela proporção atual da pool;
* **Entrada manual:** preencha os dois lados; se a proporção se afastar muito da pool, a página avisa.

Depois do depósito, você recebe LPs conforme a sua cota.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="Definição das quantidades"><figcaption><p>Em destaque: informe a quantidade em TON ou em USD₮</p></figcaption></figure>

### 4. Confira a prévia da transação

A «Prévia da transação», à direita, mostra as quantidades dos dois lados, os LPs estimados, a sua fatia da pool depois do depósito, o slippage, a taxa de serviço e o Gas da rede.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="Prévia da transação"><figcaption><p>Prévia: quantidades, LPs estimados, slippage e taxa de serviço</p></figcaption></figure>

### 5. Adicione a liquidez

Clique em «Adicionar liquidez» e confirme a transação na carteira. Depois da inclusão on-chain, os LPs entram na sua carteira e as reservas dos dois lados da pool crescem junto.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="Botão de adição de liquidez"><figcaption><p>Em destaque: conecte a carteira e clique em «Adicionar liquidez»</p></figcaption></figure>

## Resultado e cuidados

* A adição terminou quando, após a confirmação, a página mostra sucesso e a quantidade de LP; dá para conferir na STON.fi ou no explorador da TON.
* Os dois lados seguem a proporção atual da pool; informando apenas um lado, o outro é calculado pela página.
* A taxa é de 2 TON por operação de carteira, mais o Gas; vale o que a página e a confirmação da carteira mostram.
* O valor do LP varia com a proporção dos ativos na pool, incluindo o risco de perda impermanente; o rendimento de taxas aparece no valor do LP.

## Dúvidas frequentes

### P: Os dois lados precisam ter o mesmo valor?

**R:** A página calcula o outro lado pela proporção atual da pool, mantendo os valores dos dois lados próximos. Se você preencher manualmente muito fora da proporção, ela avisa.

### P: Quanto custa adicionar liquidez?

**R:** 2 TON de taxa da plataforma por operação de carteira, mais o Gas da rede, conforme o valor na confirmação da carteira.

### P: Como retirar depois do depósito?

**R:** Use o [tutorial de remoção de liquidez na TON](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng): escolha a posição de LP e a porcentagem de saída para resgatar os ativos dos dois lados.

### P: De onde vem o rendimento?

**R:** Das taxas de negociação da pool, refletidas no crescimento do valor dos LPs; a página não mostra rendimento diário separado.

### P: Dá para adicionar liquidez com várias carteiras?

**R:** Dá. A página aceita operação por carteira conectada e por chave privada; com várias carteiras importadas, cada uma assina e paga a taxa separadamente.

## Conecte-se ao GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Comunidade no Telegram**: [Entre no grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [Acompanhe as novidades](https://x.com/gtokentool)
* **Documentação oficial**: [Ver documentação no GitBook](https://docs.gtokentool.com/)
* **Código aberto**: [Visite o repositório no GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Vídeos**: [Inscreva-se no canal do YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de risco e isenção de responsabilidade**
>
> O GTokenTool reserva-se o direito de modificar, alterar ou cancelar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio.
>
> As informações acima são apenas para referência; o GTokenTool não faz qualquer recomendação ou garantia sobre ativos virtuais, produtos ou promoções nesta plataforma. O preço dos ativos virtuais oscila muito e investir ou negociar ativos virtuais envolve riscos elevados. **Invista com cautela.**
