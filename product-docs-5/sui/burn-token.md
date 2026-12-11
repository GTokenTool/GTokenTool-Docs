---
description: "Queimar tokens na Sui: destruir tokens da sua carteira na página de gerenciamento."
---

# Como queimar tokens na Sui

A página de gerenciamento de tokens da GTokenTool na Sui já traz a função de queima: abra «Gerenciamento de token», busque ou selecione o token e vá para a aba «Queimar token» para destruir a parte que está na sua carteira — não precisa sair para outra página. A queima reduz o suprimento total de forma permanente e fica toda registrada on-chain.

A taxa da plataforma é de **1 SUI por emissão** e o Gas da rede é pago à parte.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Deixe pelo menos **2 SUI** na carteira: 1 SUI de taxa e o restante para o Gas.
3. Os tokens a queimar precisam estar na carteira conectada.

## Passo a passo

### 1. Abra o gerenciamento de token e conecte a carteira

Gerenciar token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

No canto superior direito, confirme que a rede é a «Mainnet» e clique em «Conectar carteira». Recomendamos a Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Busque ou selecione o token

Em «Buscar token», cole o endereço do token e clique em «Buscar», ou clique direto no token que quer queimar dentro de «Meus tokens».

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="Buscar ou selecionar o token"><figcaption><p>Busque o token ou escolha um em «Meus tokens»</p></figcaption></figure>

### 3. Vá para «Queimar token» e informe a quantidade

Clique na aba «Queimar token» no topo da página e digite em «Valor» a quantidade de tokens a destruir.

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="Operações de gerenciamento de token"><figcaption><p>Gerenciamento de token: área de operação da aba selecionada</p></figcaption></figure>

### 4. Clique em «Queimar» e confirme na carteira

Confira a quantidade e clique em «Queimar», confirmando a transação na janela da carteira. A página mostra a taxa de 1 SUI.

### 5. Veja o resultado

Quando a transação passa, a página mostra o hash; clique nele para abrir o Suiscan e ver a queima.

## Resultado e cuidados

* A queima deu certo quando a página mostra o hash e o Suiscan exibe a transação.
* Queimar **reduz o suprimento total de forma permanente e não tem como desfazer**; confirme token e quantidade antes de assinar.
* É preciso ter a autoridade (TreasuryCap) do token para queimar, e só dá para destruir a parte que está na carteira atual.
* A taxa é de **1 SUI por emissão**, mais o Gas da rede.

## Dúvidas frequentes

### P: Onde fica a entrada para queimar?

**R:** Abra «Gerenciamento de token», busque ou selecione o token e clique na aba «Queimar token» no topo da página.

### P: Dá para desfazer a queima?

**R:** Não. A queima reduz o suprimento de forma permanente e não tem retorno depois que a transação é confirmada, então confira a quantidade com cuidado.

### P: Por que aparece aviso de falta de permissão?

**R:** Queimar exige o TreasuryCap do token (autoridade de mintagem e queima). Se essa autoridade foi transferida para outro endereço ou renunciada, não há como continuar.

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
