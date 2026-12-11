---
description: "Atualizar as informações de um token na Sui: mudar nome, símbolo e logo na página de gerenciamento."
---

# Como atualizar as informações do token na Sui

A página de gerenciamento de tokens da GTokenTool na Sui já traz a função «Alterar informações»: abra «Gerenciamento de token», busque ou selecione o token e vá para a aba «Alterar informações» para editar nome, símbolo, logo e descrição — não precisa sair para outra página. Só é possível alterar se o token ainda mantiver a autoridade de metadados.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Deixe um pouco de SUI na carteira para pagar o Gas da rede.
3. A carteira conectada precisa ter a autoridade de metadados desse token.

## Passo a passo

### 1. Abra o gerenciamento de token e conecte a carteira

Gerenciar token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

No canto superior direito, confirme que a rede é a «Mainnet» e clique em «Conectar carteira». Recomendamos a Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Busque ou selecione o token

Em «Buscar token», cole o endereço e clique em «Buscar», ou clique direto no token que quer alterar dentro de «Meus tokens». Depois da seleção, o bloco de informações mostra nome, endereço de criação, suprimento total e cada autoridade do token.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Buscar ou selecionar o token"><figcaption><p>Busque o token ou escolha um em «Meus tokens»</p></figcaption></figure>

### 3. Vá para «Alterar informações»

Clique na aba «Alterar informações» no topo da página. Se a «autoridade sobre os metadados» aparecer como não detida, a aba nem aparece e não há como alterar nada.

### 4. Edite os dados e confirme

Em «Alterar informações», mude o que precisar (nome, símbolo, logo, descrição etc.), confira e clique em confirmar; assine e pague o Gas na janela da carteira.

### 5. Veja o resultado

Quando a transação passa, a página mostra o hash; clique nele para abrir o Suiscan e ver a atualização.

## Resultado e cuidados

* A atualização deu certo quando a página mostra o hash e o Suiscan exibe a transação.
* Tudo depende da autoridade sobre os metadados: se ela foi renunciada ou transferida, a aba «Alterar informações» não aparece.
* Nome, símbolo e demais metadados também aparecem nas carteiras e nos exploradores, então pode ser preciso limpar o cache depois da mudança.
* O Gas da rede é obrigatório; o valor exato aparece na própria página.

## Dúvidas frequentes

### P: Onde fica a entrada para alterar as informações?

**R:** Abra «Gerenciamento de token», selecione o token e clique na aba «Alterar informações». Se a aba não existir, a carteira atual não detém a autoridade sobre os metadados.

### P: O que dá para alterar?

**R:** Normalmente nome, símbolo, logo e descrição — vale o que estiver editável no formulário de «Alterar informações».

### P: Alterei, mas a carteira continua mostrando o antigo.

**R:** Carteiras e exploradores guardam ícone e nome em cache. Espere um pouco ou reimporte o token para que a mudança apareça.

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
