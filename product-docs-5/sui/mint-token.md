---
description: "Mintar tokens na Sui: gerar suprimento extra de um token já emitido na página de gerenciamento."
---

# Como mintar tokens na Sui

A página de gerenciamento de tokens da GTokenTool na Sui já traz a função de mintagem: abra «Gerenciamento de token», busque ou selecione o token e vá direto para a aba «Mintar token» — não precisa sair para outra página. Dá para mintar para vários endereços de uma vez, o que cai bem para distribuir recompensas e reforçar a liquidez.

A taxa da plataforma é de **1 SUI por emissão** (vale o que aparece na página) e o Gas da rede é pago à parte.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Deixe pelo menos **2 SUI** na carteira: 1 SUI de taxa e o restante para o Gas.
3. A carteira conectada precisa ter a autoridade de mintagem (TreasuryCap) desse token.

## Passo a passo

### 1. Abra o gerenciamento de token e conecte a carteira

Gerenciar token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

No canto superior direito, confirme que a rede é a «Mainnet» e clique em «Conectar carteira». Recomendamos a Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Busque ou selecione o token

Em «Buscar token», cole o endereço do token e clique em «Buscar»; ou clique direto no token desejado dentro de «Meus tokens».

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Buscar ou selecionar o token"><figcaption><p>Busque o token ou escolha um em «Meus tokens»</p></figcaption></figure>

### 3. Vá para «Mintar token» e informe endereços e quantidades

Com o token selecionado, clique na aba «Mintar token» no topo da página. Na área de edição, preencha «endereço,quantidade» uma linha por endereço; você também pode clicar em «Enviar arquivo» para importar a lista. Se quiser repetir o mesmo valor, clique em «Preencher quantidade automaticamente».

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Operações de gerenciamento de token"><figcaption><p>Gerenciamento de token: área de operação da aba selecionada</p></figcaption></figure>

### 4. Clique em «Mintar» e confirme na carteira

Confira endereços e quantidades (atenção aos decimais do token), clique no botão de mintagem e confirme a transação e o pagamento na janela da carteira.

### 5. Veja o resultado

Quando a transação passa, a página mostra o hash; clique nele para abrir o Suiscan e ver a transação e a mintagem.

## Resultado e cuidados

* A mintagem deu certo quando a página mostra o hash da transação e o Suiscan exibe essa transação.
* Só quem tem a autoridade de mintagem (TreasuryCap) consegue mintar; se ela foi renunciada ou transferida, não há como operar.
* A quantidade é convertida pelos decimais do token. Confira os decimais antes de preencher para não mintar a mais nem a menos.
* A taxa é a que aparece na página (hoje 1 SUI por emissão), mais o Gas da rede.

## Dúvidas frequentes

### P: Onde fica a entrada para mintar?

**R:** Abra «Gerenciamento de token», busque ou selecione o token e clique na aba «Mintar token» no topo da página. Não existe página separada para isso.

### P: Dá para mintar para vários endereços de uma vez?

**R:** Dá. Preencha «endereço,quantidade» com um endereço por linha e assine uma única vez.

### P: Por que o botão de mintar está desabilitado?

**R:** Na maioria dos casos é porque nenhum token foi selecionado, a carteira não está conectada ou a carteira atual não tem a autoridade de mintagem desse token.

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
