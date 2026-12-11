---
description: Bloquear tokens ERC-20 até uma data definida e resgatar no desbloqueio; aceita estender o prazo e adicionar mais tokens.
---

# Criar bloqueio de token

O bloqueio de token coloca uma quantidade definida de tokens num contrato de lock, e ninguém consegue retirá-los antes da data de desbloqueio. É o recurso usado em cotações de time, tesouraria da comunidade e allotments de investidores — situações que pedem um compromisso público.

O registro fica on-chain, e a comunidade pode conferir no explorador de blocos. No vencimento, basta entrar em [Meus bloqueios](https://www.gtokentool.com/lockrecords?chainId=56) e desbloquear para receber os tokens de volta.

## Antes de começar

1. Uma carteira EVM ([tutorial de instalação da MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), com a moeda nativa para pagar o Gas.
2. Os tokens ERC-20 que vão ser bloqueados, em quantidade suficiente.
3. Uma data de desbloqueio no futuro.

{% hint style="warning" %}
Se o token cobra imposto de transferência, distribui dividendos (inclusive de LP) ou limita a posição por endereço, coloque antes o endereço do contrato de lock da rede atual na whitelist ou na lista de exclusão. Caso contrário, a transferência para o lock pode ser taxada, os dividendos podem ficar estranhos, ou o bloqueio pode falhar por passar do limite de posição por endereço.
{% endhint %}

A página mostra o endereço do contrato de lock da rede atual; cada rede tem o seu.

## Passo a passo

### 1. Conecte a carteira e escolha a rede

Abra [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56), conecte a carteira e escolha a rede.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>Preencha os parâmetros do bloqueio de token</p></figcaption></figure>

### 2. Preencha as informações do bloqueio

* **Endereço do token**: o contrato ERC-20 que vai ser bloqueado. Ao preencher, a página lê nome, símbolo, decimais e o saldo da carteira.
* **Quantidade a bloquear**: quanto vai ser bloqueado, sem passar do saldo da carteira. O `Máx.` ao lado preenche o saldo inteiro.
* **Data de desbloqueio**: tem de ser uma data futura; só depois dela o desbloqueio funciona.
* **Nome do bloqueio**: vai para o contrato e pode ficar em branco, por exemplo “Lock do time”. Máximo de 200 caracteres.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Preencha endereço do token, quantidade, data de desbloqueio e nome do bloqueio</p></figcaption></figure>

### 3. Envie

No primeiro bloqueio é preciso aprovar o token para o contrato de lock; se a aprovação já cobre a quantidade, esse passo é pulado e o bloqueio vai direto.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>Clique em “Confirmar bloqueio” e conclua aprovação e bloqueio na carteira</p></figcaption></figure>

Clique em `Confirmar bloqueio` e conclua na carteira a aprovação e a transação de bloqueio. Quando dá certo, o bloqueio aparece em [Meus bloqueios](https://www.gtokentool.com/lockrecords?chainId=56).

## Resultado e cuidados

* Em [Meus bloqueios](https://www.gtokentool.com/lockrecords?chainId=56) você vê a quantidade bloqueada, a disponível para desbloqueio, a já desbloqueada e a data de desbloqueio.
* No vencimento, clique em `Desbloquear` para receber os tokens.
* Antes do vencimento ainda dá para:
  * `Aumentar o prazo do bloqueio`: mover a data de desbloqueio para mais adiante;
  * `Adicionar ao bloqueio`: colocar mais tokens. O contrato só permite aumentar a quantidade bloqueada, nunca diminuir.

O detalhamento completo está em [Meus bloqueios: desbloquear, estender e adicionar](lock-records.md).

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Depois de criar, o bloqueio aparece em “Meus bloqueios”</p></figcaption></figure>

## Perguntas frequentes

### P: Dá para desbloquear antes do prazo?

**R:** Não. A data de desbloqueio está gravada no contrato de lock, e antes dela ninguém consegue retirar — é justamente isso que dá credibilidade ao bloqueio diante da comunidade.

### P: Posso mudar o prazo do bloqueio?

**R:** Pode estender, nunca antecipar. Em “Meus bloqueios”, clique em “Aumentar o prazo do bloqueio” e escolha uma data mais adiante.

### P: Posso bloquear em várias operações?

**R:** Sim. Cada bloqueio gera um registro próprio; e em um registro existente você pode clicar em “Adicionar ao bloqueio” para somar quantidade.

### P: Os dados do bloqueio são públicos?

**R:** São. O endereço do contrato, a data de desbloqueio e a quantidade ficam on-chain, e a comunidade pode conferir no explorador de blocos.

### P: Por que o aviso de colocar token com imposto ou dividendos na whitelist?

**R:** Porque o contrato de lock recebe os tokens como um endereço comum. Se o token cobra imposto, distribui dividendos ou limita posição por endereço na transferência, o bloqueio pode ser taxado, gerar dividendos estranhos ou simplesmente falhar. Coloque o contrato de lock na whitelist ou na lista de exclusão antes de bloquear.

### P: Esqueci a data de desbloqueio, e agora?

**R:** Conecte a carteira que fez o bloqueio e abra [Meus bloqueios](https://www.gtokentool.com/lockrecords?chainId=56): cada registro mostra a data de desbloqueio e o status atual.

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
