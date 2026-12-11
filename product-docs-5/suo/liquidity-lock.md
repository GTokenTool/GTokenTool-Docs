---
description: Bloquear o comprovante de liquidez de uma DEX (o token LP), mostrar esse compromisso publicamente e resgatar no desbloqueio.
---

# Bloquear liquidez (LP Lock)

O bloqueio de liquidez trava os tokens LP da DEX — o comprovante de liquidez. Com o LP bloqueado, ninguém consegue retirar o pool antes do desbloqueio, e o projeto usa isso para assumir um compromisso público de liquidez com a comunidade.

O que fica bloqueado é o token LP em si, não os dois ativos dentro do pool; durante o bloqueio os usuários continuam comprando e vendendo normalmente, só que a liquidez não pode ser retirada.

## Antes de começar

1. Uma carteira EVM ([tutorial de instalação da MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), com a moeda nativa para pagar o Gas.
2. Um pool de liquidez já criado e o token LP correspondente.
3. Uma data de desbloqueio no futuro.

{% hint style="warning" %}
Se o token cobra imposto de transferência, distribui dividendos (inclusive de LP) ou limita a posição por endereço, coloque antes o endereço do contrato de lock da rede atual na whitelist ou na lista de exclusão. Caso contrário, a transferência para o lock pode ser taxada, os dividendos podem ficar estranhos, ou o bloqueio pode falhar por passar do limite de posição por endereço.
{% endhint %}

## Passo a passo

### 1. Conecte a carteira e escolha a rede

Abra [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56), conecte a carteira e escolha a rede.

Se você chegou aqui pelo atalho de liquidez do painel do token, a página já preenche o endereço do token LP do pool atual e você pode ir direto ao passo 3.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>Escolha o par e resolva o endereço do token LP</p></figcaption></figure>

### 2. Resolva o endereço do token LP

* **Rota da DEX**: escolha a DEX usada para criar a liquidez, por exemplo PancakeSwap V2.
* **Endereço do token / endereço do par**: informe as duas moedas do par. Dá para escolher uma moeda de base comum ou colar o endereço de qualquer token.
* Clique em `Resolver endereço do LP` e a página deriva o endereço do token LP a partir da factory da DEX escolhida, mostrando nome e decimais.

Você também pode mudar para o modo manual e informar o endereço do contrato do token LP.

### 3. Preencha os parâmetros do bloqueio

* **Quantidade a bloquear (tokens LP)**: quanto LP vai ser bloqueado, sem passar do saldo da carteira.
* **Data de desbloqueio**: tem de ser uma data futura.
* **Nome do bloqueio**: vai para o contrato e pode ficar em branco, por exemplo “Liquidez travada por 2 anos”.

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>Escolha o par, resolva o endereço do LP e preencha os parâmetros</p></figcaption></figure>

### 4. Envie

No primeiro bloqueio é preciso aprovar o token LP para o contrato de lock; se a aprovação já cobre a quantidade, esse passo é pulado.

Clique em `Confirmar bloqueio de liquidez` e conclua na carteira a aprovação e a transação de bloqueio. Quando dá certo, o bloqueio de LP aparece em [Meus bloqueios](https://www.gtokentool.com/lockrecords?chainId=56).

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Confira tudo, clique em “Enviar” e aprove e bloqueie na carteira</p></figcaption></figure>

## Resultado e cuidados

* Em [Meus bloqueios](https://www.gtokentool.com/lockrecords?chainId=56), bloqueios de token e de LP aparecem juntos, com quantidade bloqueada, quantidade já desbloqueada, data de desbloqueio e status.
* No vencimento, clique em `Desbloquear` para receber os tokens LP de volta.
* Antes do vencimento dá para `Aumentar o prazo do bloqueio` ou `Adicionar ao bloqueio`; o contrato não permite reduzir a quantidade bloqueada.
* O bloqueio não afeta a negociação: os usuários continuam comprando e vendendo normalmente, apenas a liquidez do pool não pode ser retirada antes do desbloqueio.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Depois de criar, o bloqueio aparece em “Meus bloqueios”</p></figcaption></figure>

## Perguntas frequentes

### P: Fica bloqueado o token ou o BNB?

**R:** O token LP. Ele representa a sua fatia no pool, então travar o LP equivale a travar a proporção correspondente da liquidez.

### P: O bloqueio atrapalha as negociações dos usuários?

**R:** Não. Os usuários continuam comprando e vendendo normalmente; o projeto só não consegue retirar a parte bloqueada da liquidez antes do desbloqueio.

### P: Dá para desbloquear antes?

**R:** Não. A data de desbloqueio está no contrato, e antes dela não há como retirar.

### P: Posso mudar o prazo do bloqueio?

**R:** Pode estender, nunca antecipar. Em “Meus bloqueios”, clique em “Aumentar o prazo do bloqueio”.

### P: Por que o endereço do LP não é resolvido?

**R:** Confirme se a DEX está certa, se os dois endereços de token estão corretos e se esse par realmente já teve liquidez criada nessa DEX. Se a resolução falhar, use o modo manual e informe o endereço do token LP.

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
