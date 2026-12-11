---
description: "Envio em lote na Sui: uma carteira distribui SUI ou tokens para vários endereços."
---

# Como enviar tokens em lote na Sui

A ferramenta de envio em lote da GTokenTool tem quatro modos: **um para muitos, muitos para um, muitos para muitos e transferência intermediária**. Este tutorial cobre o mais usado, o «um para muitos»: uma carteira envia SUI ou tokens para vários endereços de uma vez. Dá para colar os endereços ou subir uma lista em Excel / CSV / TXT, com valor fixo ou aleatório dentro de um intervalo.

A taxa da plataforma é de **2 SUI por operação** (vale o que aparece na página), e o Gas da rede é pago à parte.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Deixe SUI suficiente na carteira: além do valor a enviar, é preciso cobrir a taxa e o Gas.
3. Monte a lista de endereços de destino (um por linha, com ou sem valor).

## Passo a passo

### 1. Abra a página de envio em lote

Envio em lote: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

Confirme no canto superior direito que a rede é a «Mainnet» e clique em «Conectar carteira». Em «Este módulo», à direita, dá para alternar entre os quatro modos; o atual é «Um para muitos».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Escolha o token a enviar

Em «Token do airdrop», clique na moeda e escolha SUI ou o token específico; à direita aparecem o tipo do token, os decimais e o saldo da carteira.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Escolha do token do airdrop"><figcaption><p>Token do airdrop: escolha a moeda e confira o saldo</p></figcaption></figure>

### 3. Preencha os endereços de destino

Em «Endereços de destino», preencha endereço e valor linha por linha (`endereço,valor`). Também é possível:

* **Enviar arquivo:** importar Excel / CSV / TXT (planilha com as colunas de endereço e valor);
* **Colar direto:** um por linha ou separados por vírgula/espaço;
* se você preencher só os endereços, use «Valor uniforme» à direita para completar tudo de uma vez.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Preenchimento dos endereços de destino"><figcaption><p>Endereços de destino: envie um arquivo ou preencha endereço e valor por linha</p></figcaption></figure>

### 4. Defina o valor

Na área «Valor», escolha «Valor uniforme» ou «Aleatório no intervalo», digite o valor e clique em «Aplicar aos N endereços»:

* **Valor uniforme:** todos os endereços recebem a mesma quantidade;
* **Aleatório no intervalo:** cada endereço recebe um valor sorteado entre mínimo e máximo.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Definição do valor"><figcaption><p>Valor: uniforme ou aleatório no intervalo, aplicado a todos</p></figcaption></figure>

### 5. Envie e confirme na carteira

Confira endereços e valores (cada linha de valor precisa corresponder à linha do endereço), clique no botão de envio e confirme a transação na carteira.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Taxa e envio"><figcaption><p>Área de taxas: confira o total e a taxa antes de enviar</p></figcaption></figure>

## Resultado e cuidados

* O lote foi enviado quando a página mostra sucesso e o Suiscan exibe a transação correspondente.
* A taxa é de **2 SUI por operação** (vale o que aparece na página), mais o Gas da rede.
* Endereços e valores precisam corresponder linha a linha; quantidades diferentes fazem a validação falhar.
* Aceita listas em Excel / CSV / TXT e também texto colado; confira os endereços na página antes de enviar.
* Com muitos endereços, o envio é processado em lotes e você confirma cada um na carteira.

## Dúvidas frequentes

### P: Dá para enviar valores diferentes para cada endereço?

**R:** Dá. Preencha «endereço,valor» linha por linha ou use «Aleatório no intervalo» para gerar valores diferentes em massa.

### P: Quais formatos de lista são aceitos?

**R:** Texto colado, Excel, CSV e TXT. A planilha precisa ter as colunas de endereço e valor, e a página oferece um modelo para download.

### P: Onde ficam os outros três modos?

**R:** Em «Este módulo», à direita, você alterna para «Muitos para um», «Muitos para muitos» e «Transferência intermediária».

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
