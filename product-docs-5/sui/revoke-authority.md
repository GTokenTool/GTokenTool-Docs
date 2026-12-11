---
description: "Renunciar autoridades na Sui: abrir mão da mintagem ou do congelamento na página de gerenciamento."
---

# Como renunciar às autoridades na Sui

A página de gerenciamento de tokens da GTokenTool na Sui já traz a função «Renunciar autoridades»: abra «Gerenciamento de token», busque ou selecione o token, vá para a aba «Renunciar autoridades», marque o que quer abandonar e envie — não precisa sair para outra página. A renúncia é irreversível, então confirme o token e o tipo de autoridade antes de enviar.

A operação **não tem taxa de serviço (0 SUI)**; você paga apenas o Gas da rede.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Deixe um pouco de SUI na carteira para pagar o Gas da rede.
3. A carteira conectada precisa deter a autoridade que você vai renunciar (mintagem ou congelamento).

## Passo a passo

### 1. Abra o gerenciamento de token e conecte a carteira

Gerenciar token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

No canto superior direito, confirme que a rede é a «Mainnet» e clique em «Conectar carteira». Recomendamos a Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Busque ou selecione o token

Em «Buscar token», cole o endereço e clique em «Buscar», ou clique direto no token dentro de «Meus tokens».

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="Buscar ou selecionar o token"><figcaption><p>Busque o token ou escolha um em «Meus tokens»</p></figcaption></figure>

### 3. Vá para «Renunciar autoridades» e marque o que abandonar

Clique na aba «Renunciar autoridades». A página mostra o endereço atual do token e dois interruptores:

* **Renunciar à autoridade de congelamento**
* **Renunciar à autoridade de mintagem**

Marque conforme a necessidade e clique em «Renunciar às autoridades selecionadas». A página avisa: «Esta operação é irreversível; renuncie apenas às autoridades que você tem certeza de que não vai precisar».

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="Operações de gerenciamento de token"><figcaption><p>Gerenciamento de token: área de operação da aba selecionada</p></figcaption></figure>

### 4. Confirme na carteira

Confirme a transação na janela da carteira. A taxa é de 0 SUI; só o Gas da rede é cobrado.

## Resultado e cuidados

* Renunciar é uma **operação irreversível**: sem a autoridade de mintagem você nunca mais mintará; sem a de congelamento, nunca mais congelará nem descongelará endereços.
* Só a carteira que detém a autoridade pode executar; se ela já foi transferida, não há como operar.
* Antes de enviar, confirme o token e o tipo de autoridade para não renunciar por engano e travar a operação futura.
* A taxa de serviço é 0 SUI; o Gas da rede é por sua conta.

## Dúvidas frequentes

### P: Onde fica a entrada para renunciar às autoridades?

**R:** Abra «Gerenciamento de token», selecione o token e clique na aba «Renunciar autoridades». Não existe página separada.

### P: Dá para recuperar depois de renunciar?

**R:** Não. Uma vez renunciada, a autoridade on-chain não volta. Confirme o token e o tipo de autoridade antes de operar.

### P: Qual é a diferença entre renunciar à mintagem e ao congelamento?

**R:** Sem a mintagem, você não cria mais tokens novos; sem o congelamento, não bloqueia nem desbloqueia mais endereços. Dá para renunciar a cada uma separadamente.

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
