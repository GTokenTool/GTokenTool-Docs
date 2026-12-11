---
description: Passo a passo completo do envio em lote na TON.
---

# Como enviar tokens em lote na TON

Com a ferramenta de envio em lote, você manda TON nativo ou Jettons para vários endereços de uma vez. Informe o endereço do token, cole ou suba a lista de destinatários, confira a prévia e assine por lotes na carteira. Cada lote aceita até 100 endereços, com taxa de 0.02 TON por endereço e o Gas da rede à parte.

## Tutorial em vídeo

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Antes de começar

1. Uma carteira Tonkeeper ([como instalar a Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Para enviar TON, tenha o valor das transferências e o Gas; para enviar Jettons, reserve o Gas indicado na página — o que sobrar volta automaticamente.
3. Lista de destinatários com duas colunas, endereço e valor; aceita colar direto, CSV, TXT e XLSX, além de «Baixar modelo».
4. Até 100 endereços por lote, com taxa de 0.02 TON por endereço.
5. A rede padrão é a mainnet da TON; para a testnet, acrescente `?testnet` ao endereço.

## Passo a passo

### 1. Conecte a carteira

Abra a página de envio em lote [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), clique em «Conectar carteira» no canto superior direito, escolha a Tonkeeper e confirme.

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>Clique em «Conectar carteira» no canto superior direito</p></figcaption></figure>

### 2. Escolha o que enviar

* **TON nativo:** deixe o endereço do token em branco.
* **Outro token (Jetton):** informe o endereço do contrato principal; a página lê nome, símbolo e decimais automaticamente.

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>Endereço do token em branco envia TON nativo</p></figcaption></figure>

### 3. Preencha os endereços de destino

Há três caminhos, escolha um:

* **Colar direto:** um endereço por linha, também aceita separação por vírgula ou espaço.
* **Subir lista:** CSV / TXT / XLSX com duas colunas, «endereço» e «valor»; há o botão «Baixar modelo».
* **Endereços primeiro, valores depois:** com muitos endereços, preencha só os endereços e complete tudo com «Valor uniforme», à direita.

Cada lote aceita até 100 endereços; acima disso, o envio é dividido automaticamente.

### 4. Preencha os valores

Endereços e valores se correspondem linha a linha, e a quantidade precisa ser a mesma:

* **Valor uniforme:** o mesmo valor para todo o lote; preencha e clique em «Aplicar a todos».
* **Aleatório no intervalo:** informe mínimo e máximo e sorteie o valor de cada endereço.

No topo das duas colunas aparece a contagem de linhas válidas; endereços em formato errado e linhas sem valor ficam em vermelho, então corrija antes de seguir.

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>Endereço e valor linha a linha; abaixo, a prévia do pareamento</p></figcaption></figure>

### 5. Confira a prévia e envie

A «Prévia do pareamento» lista endereço, valor e status de cada linha. Antes de assinar, confira:

* se a quantidade de endereços válidos e o total estão certos;
* se a taxa bate com o número de endereços (0.02 TON por endereço).

Confirmado, clique em «Enviar» e confirme por lote na carteira:

* enviando TON: uma confirmação por lote, e o envio sai direto;
* enviando Jetton: duas confirmações por lote — primeiro a autorização do lote para o contrato, depois a distribuição.

O contrato em lote reserva Gas e devolve automaticamente o que não for usado.

### 6. Sobre as taxas

* **Taxa da plataforma:** 0.02 TON por endereço.
* **Gas da rede:** conforme o valor mostrado na confirmação da carteira.
* **Exemplo:** 100 endereços = 2 TON de taxa (sem o Gas), enviados em um único lote.

## Resultado e cuidados

* Depois da confirmação de cada lote, a página mostra o resultado por lote, e dá para conferir no explorador da TON pelo hash da transação ou pelo endereço de destino.
* Listas com mais de 100 endereços são divididas automaticamente, com uma confirmação por lote; em Jettons, cada lote pede duas confirmações, autorização e envio.
* A taxa é calculada pelo número real de endereços, a 0.02 TON cada; o Gas reservado pelo contrato e não usado volta automaticamente.
* Endereços e valores precisam corresponder linha a linha; linhas com quantidade diferente ou formato inválido ficam em vermelho — corrija antes de enviar.

## Dúvidas frequentes

### P: O fluxo de TON e de Jetton é o mesmo?

**R:** A lista e a prévia são iguais, mas o Jetton exige primeiro autorizar o lote para o contrato e depois disparar a distribuição, então cada lote tem duas confirmações. TON vai direto, com uma confirmação só.

### P: O que acontece com listas acima de 100 endereços?

**R:** A ferramenta divide em lotes de 100 endereços e pede assinatura lote por lote. A taxa é pelo número real de endereços, a 0.02 TON cada.

### P: Por que a carteira mostra um valor maior que a taxa?

**R:** A confirmação da carteira inclui também o Gas da rede e o saldo reservado que o contrato em lote exige. A taxa da plataforma é só uma parte, e o Gas não usado costuma voltar automaticamente.

### P: Por que o envio de Jetton pede duas confirmações?

**R:** A primeira autoriza o contrato a usar o lote de tokens; a segunda distribui os tokens conforme a lista. O envio só termina depois das duas.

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
