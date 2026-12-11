---
description: Venda posições da pump.fun em bundle, com várias carteiras, tudo dentro do mesmo bloco.
---

# Vender Pump com um clique

«Venda em lote com várias carteiras» coloca a venda de até cerca de 34 endereços na mesma execução em bundle, para concentrar a saída no mesmo bloco. A página mostra **0.005 SOL** de taxa por carteira (0.001 SOL para membros). Sobre quem paga o Jito / a gorjeta, a explicação de custos do formulário e a introdução/guia do topo da página não são totalmente coerentes: vale o que a página mostrar antes de enviar (veja os passos e as perguntas abaixo).

## Tutorial em vídeo

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Preparação

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. O contrato do token a vender e as carteiras que o detêm.
3. Cada carteira que vai vender precisa manter um pouco de SOL para a taxa de rede; a taxa de serviço, segundo a página, é descontada de uma vez da primeira carteira.
4. **Custos (valem os que a página mostrar no momento)**: **0.005 SOL** de taxa por carteira (0.001 SOL para membros); as faixas de gorjeta vêm em **0.0001** / rápido **0.0003** / turbo **0.0008** SOL, com opção de valor personalizado. O guia diz que o limite por operação é de **34** endereços.

## Passo a passo

### 1. Abra a página de venda em lote

Acesse: [https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

O título da página é «Venda em lote com várias carteiras». Clique em **Connect** para conectar a carteira e confirme **Solana Mainnet**. Esta página não tem seletor de DEX nem de tipo de pool; os rótulos PUMP / SEL na barra do topo são apenas indicativos.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Página inteira de venda em lote, sem carteira conectada"><figcaption><p>Tela completa sem conexão: endereço do token, lista de carteiras e gorjeta de aceleração; o botão é Connect</p></figcaption></figure>

### 2. Informe o endereço do token

Em «01 Endereço do token», siga o texto do campo, «selecione ou informe o endereço do token», e preencha o token que será vendido.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Campo de endereço do token vazio"><figcaption><p>Selecione ou informe o token que será vendido</p></figcaption></figure>

### 3. Importe as carteiras de venda

Em «02 Lista de carteiras», clique em «Importar carteiras». Também há «Atualizar carteiras», «Excluir todas», «Transferir» e «Consolidar». O estado vazio avisa: nenhuma carteira importada; clique em «Importar carteiras» para adicionar. A tabela tem as colunas #, endereço, saldo de SOL e ação.

{% hint style="warning" %}
Importe chaves privadas apenas pelo campo de importação da página oficial, e nunca as envie para outras pessoas nem cole em conversas. Depois de importar, clique em «Atualizar carteiras» para conferir o saldo antes de seguir.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Lista de carteiras vazia"><figcaption><p>Com a lista vazia, clique em «Importar carteiras» para adicionar; dá para atualizar, excluir todas, transferir e consolidar</p></figcaption></figure>

### 4. Confira os custos e defina a gorjeta

A explicação de custos dentro da lista de carteiras diz:

* Taxa de serviço: 0.005 SOL por carteira (0.001 SOL para membros), descontada de uma vez da **primeira carteira**.
* Gorjeta: cobrada uma vez por envio, independente do número de carteiras; o texto também diz que sai da **primeira carteira**.
* Taxa de rede: cobrada por transação, de quem envia aquela transação.

Em «03 Gorjeta de aceleração», escolha **padrão 0.0001** / **rápido 0.0003** / **turbo 0.0008** ou informe um valor personalizado. Sem conexão, o botão do rodapé é **Connect**; conectado e com as carteiras marcadas, execute a venda pelo botão da página e confirme na carteira (este tutorial não traz captura de resultado).

A introdução do topo e a linha «quem paga» do guia ainda dizem: o primeiro endereço paga a taxa de serviço e **o último endereço paga a gorjeta do Jito**. Isso diverge do texto do formulário, que diz que a gorjeta também sai da primeira carteira. Leia as duas versões e considere o que a página mostrar antes de enviar.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Explicação de custos e gorjeta de aceleração"><figcaption><p>Confira as explicações de taxa de serviço, gorjeta e taxa de rede, e escolha a faixa de gorjeta</p></figcaption></figure>

## Resultado e cuidados

* A venda em bundle existe para que várias ordens compartilhem o mesmo preço de antes da venda; ainda é transação real on-chain, então teste com valor pequeno primeiro.
* Garanta SOL suficiente na primeira carteira para a taxa de serviço (e para a gorjeta, caso siga o texto do formulário).
* Cada carteira ainda precisa manter o SOL da própria taxa de rede.
* Esta página não tem seletor de DEX; se o token já saiu da curva de bonding da pump.fun, confirme antes se a ferramenta ainda se aplica.

## Perguntas frequentes

### Q: Por que vender em bundle em vez de vender uma por uma?

**A:** Na curva de bonding, cada venda empurra o preço para baixo, então vender em sequência piora o resultado a cada ordem; a venda em bundle busca concentrar as ordens na mesma execução.

### Q: Quem paga a taxa de serviço e a gorjeta?

**A:** O formulário diz que tanto a taxa de serviço quanto a gorjeta saem da primeira carteira; a taxa de rede é paga pela carteira que envia a transação. A introdução do topo e o guia dizem que o último endereço paga a gorjeta do Jito. Quando as duas versões divergirem, vale o que a página mostrar antes de enviar — e mantenha SOL suficiente nas carteiras envolvidas.

### Q: Quantos endereços cabem?

**A:** O guia da página diz até 34 na execução em bundle.

### Q: Todas as carteiras precisam ter SOL?

**A:** Precisam. Cada endereço paga a própria taxa de rede com o próprio saldo, mesmo que a taxa de serviço fique com o primeiro endereço.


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
