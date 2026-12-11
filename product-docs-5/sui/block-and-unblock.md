---
description: "Bloquear e desbloquear endereços na Sui: congelar ou liberar contas na página de gerenciamento."
---

# Como bloquear e desbloquear endereços na Sui

A página de gerenciamento de tokens da GTokenTool na Sui já traz congelamento e descongelamento: abra «Gerenciamento de token», busque ou selecione o token e use as abas «Bloquear conta» / «Desbloquear conta» para colocar endereços na blacklist ou tirá-los dela. Há ainda o bloqueio global e o desbloqueio global, tudo sem sair da página.

Para isso, o token precisa ter sido emitido com a função de blacklist habilitada e a carteira de gerenciamento precisa deter a autoridade de congelamento. A taxa da plataforma é de **1 SUI por operação**, e o Gas da rede é pago à parte.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Deixe pelo menos **2 SUI** na carteira: 1 SUI de taxa e o restante para o Gas.
3. O token precisa ter sido emitido com a função «Blacklist» habilitada, e a carteira atual precisa deter a autoridade de congelamento.

## Passo a passo

### 1. Abra o gerenciamento de token e conecte a carteira

Gerenciar token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

No canto superior direito, confirme que a rede é a «Mainnet» e clique em «Conectar carteira». Recomendamos a Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Busque ou selecione o token

Em «Buscar token», cole o endereço e clique em «Buscar», ou clique direto no token dentro de «Meus tokens».

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Buscar ou selecionar o token"><figcaption><p>Busque o token ou escolha um em «Meus tokens»</p></figcaption></figure>

### 3. Bloquear conta (colocar o endereço na blacklist)

Clique na aba «Bloquear conta» e informe em «Endereço» o que você quer bloquear:

* **Bloquear**: inclui o endereço na blacklist
* **Bloqueio global**: suspende de uma vez todas as transferências do token, útil para cortar perdas em emergências
* **Desbloquear global**: libera as transferências de novo

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Operações de gerenciamento de token"><figcaption><p>Gerenciamento de token: área de operação da aba selecionada</p></figcaption></figure>

Confira o endereço, clique no botão correspondente e confirme a transação na janela da carteira (taxa de 1 SUI).

### 4. Desbloquear conta (sair da blacklist)

Clique na aba «Desbloquear conta», informe o endereço que quer liberar, clique em «Desbloquear» e confirme na carteira.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Operações de gerenciamento de token"><figcaption><p>Gerenciamento de token: área de operação da aba selecionada</p></figcaption></figure>

### 5. Veja o resultado

Quando a operação passa, a página mostra o hash; clique nele para abrir o Suiscan e ver o resultado.

## Resultado e cuidados

* A operação deu certo quando aparece o hash e o Suiscan exibe a transação correspondente.
* Endereços bloqueados não conseguem enviar nem receber esse token; depois do desbloqueio, voltam ao normal.
* Só funciona com tokens emitidos com blacklist habilitada e com uma carteira que detenha a autoridade de congelamento.
* A taxa é de **1 SUI por operação** (vale o que aparece na página), mais o Gas da rede. Bloqueio global e bloqueio comum são cobrados separadamente.

## Dúvidas frequentes

### P: Onde fica a entrada para bloquear?

**R:** Abra «Gerenciamento de token», selecione o token e clique nas abas «Bloquear conta» ou «Desbloquear conta». Não existe página separada.

### P: Por que aparece que não é possível bloquear?

**R:** O token precisa ter sido emitido com a função «Blacklist» e a carteira atual precisa deter a autoridade de congelamento — as duas condições são obrigatórias.

### P: Dá para reverter um bloqueio?

**R:** Dá. Vá para «Desbloquear conta», informe o endereço e envie uma vez.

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
