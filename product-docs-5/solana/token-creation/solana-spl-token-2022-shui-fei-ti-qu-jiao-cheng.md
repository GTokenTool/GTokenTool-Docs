---
description: Com a carteira que detém a autoridade de retirada, resgate para a sua conta as taxas do Token-2022 que ficaram retidas em cada conta.
---

# Retirar as taxas do SPL Token-2022

Em tokens Token-2022 com a extensão de taxa de transferência, a taxa cobrada em cada transferência não cai direto na sua conta: ela fica retida nas contas dos holders. A ferramenta de retirada varre esses saldos retidos e os transfere para a conta de token da carteira que detém a autoridade de retirada.

A ferramenta só vale para tokens Token-2022 com a extensão de taxa de transferência. Tokens SPL padrão, tokens antigos e Token-2022 sem a extensão de taxa são recusados ao carregar o endereço: eles não retêm taxa alguma e não há valor a retirar. Para criar um token com taxa, veja [Token SPL Token-2022 com taxa de transferência](token-2022-creation.md).

## Preparação

Confirme duas coisas antes de começar:

* **A carteira conectada precisa ser a autoridade de retirada atual do token** (withdraw withheld authority). Se a autoridade de retirada foi renunciada ou nunca existiu, a taxa retida não é liberada e fica para sempre nas contas dos holders; a própria configuração da taxa de transferência também só pode ser alterada pela carteira que hoje detém a autoridade.
* **A carteira precisa ter pelo menos 0.052 SOL.** A ferramenta paga antes a taxa de rede e a taxa de prioridade para começar a varredura; a taxa de serviço de 0.05 SOL entra na última transação de retirada.

## Passo a passo

### 1. Escolha o token

Abra «Retirada de taxas», escolha um token Token-2022 na lista de tokens da carteira ou cole o endereço direto. A página lê o mint on-chain e verifica se ele tem a configuração de taxa de transferência.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Informar o token Token-2022</p></figcaption></figure>

### 2. Conecte a carteira que detém a autoridade de retirada

Conecte a carteira que detém a autoridade de retirada. O endereço da autoridade mostrado na página deve ser igual ao endereço da carteira conectada.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>O endereço da autoridade de retirada é igual ao da carteira conectada</p></figcaption></figure>

### 3. Faça a varredura e retire

Clique em varrer e confirme a retirada. A ferramenta varre o saldo retido em todas as token accounts do token (incluindo cofres de pool e contas de programa), empacota na transação apenas as contas com valor retido maior que 0 e mostra na página quantas contas foram encontradas.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Clicar em varrer e retirar</p></figcaption></figure>

* Cada transação carrega no máximo 30 contas; todas compartilham o mesmo blockhash, e depois de uma assinatura são enviadas em sequência, com confirmação uma a uma.
* A taxa retida vai para a conta de token associada a esse token no seu nome. Se a conta não existir, ela é criada na primeira transação, com aluguel de cerca de 0.00204 SOL, que volta se você fechar a conta depois.
* No fim, a página mostra o link da última transação.

## Como ler o resultado

* A retirada não minta tokens nem altera a oferta total: a taxa já foi descontada do pagador em cada transferência, e a retirada apenas move o saldo retido para a sua conta.
* O valor real pode não bater com “volume negociado × alíquota”: a alíquota resulta da combinação entre a taxa em pontos-base e o teto por transação, e o saldo retido acumula várias transferências, podendo atravessar mudanças de alíquota.
* Se aparecer “não há taxas a retirar”, normalmente é porque ainda não houve transferência depois de ativar a taxa, ou porque você já retirou. Transferências para pools ou contas de programa também pagam a taxa e entram no saldo retido.
* Não dá para retirar a taxa para outra carteira: a transação de retirada é assinada pela carteira que detém a autoridade e só credita a conta de token dela. Para retirar em outro endereço, é preciso antes transferir a autoridade de retirada para ele.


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
