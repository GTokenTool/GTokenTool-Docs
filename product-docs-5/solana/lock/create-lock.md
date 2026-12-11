---
description: Bloqueie SPL / Token-2022 ou LP na Solana até a data escolhida; criação custa 0.02 SOL e o resgate no vencimento, 0.0001 SOL.
---

# Criar bloqueio Solana

A ferramenta **criar bloqueio** do GTokenTool transfere uma quantidade definida de tokens SPL ou Token-2022 (inclusive LP) para uma conta de bloqueio dedicada, onde ficam até a data de desbloqueio que você definir. Durante o bloqueio não há resgate antecipado: é um **time lock** e não oferece proteção de preço.

Taxa de serviço da plataforma: **0.02 SOL por criação** (a página mostra `taxa: 0.02 SOL`), mais a tarifa de rede e o aluguel da conta de bloqueio. No vencimento, o resgate em **gestão de bloqueios** custa mais **0.0001 SOL** + tarifa de rede.

{% hint style="info" %}
A árvore da documentação tem hoje só a página “Criar bloqueio Solana”. Este guia cobre as duas etapas, **criar** e **gerenciar**; a entrada da gestão é https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), na rede **Solana Mainnet**.
2. Os tokens ou o LP a bloquear na carteira, mais **0.02 SOL** reservados para a taxa, o aluguel e a tarifa de rede.
3. Um nome para o bloqueio (vai para os metadados on-chain) e uma data/hora de desbloqueio **no futuro** (mostrada no fuso local do navegador).
4. Aceitar as regras: antes do vencimento **não** dá para cancelar, encurtar nem resgatar; o desbloqueio abre **de uma vez, o valor inteiro**, e não em liberações diárias.

## Passo a passo

### A. Criar o bloqueio

### 1. Abra a página e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

No canto superior direito, confirme a rede **Solana Mainnet** e clique em “Connect”.

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Formulário de criação de bloqueio vazio"><figcaption><p>Criar bloqueio (desconectado / taxa: 0.02 SOL)</p></figcaption></figure>

### 2. Escolha o token ou o LP

Em “token ou LP”, selecione na lista ou cole direto o endereço do mint. Confira o saldo disponível antes de informar a quantidade.

### 3. Preencha nome, quantidade e data de desbloqueio

* **Nome do bloqueio**: para reconhecer depois na gestão e no registro on-chain.
* **Quantidade bloqueada**: em unidades do token; use os atalhos **25% / 50% / 75% / 100%** e não passe do saldo.
* **Data de desbloqueio**: escolha uma data e hora futuras; antes disso não há resgate.

{% hint style="warning" %}
Confira o horário de desbloqueio no fuso local. O bloqueio não pode ser encurtado nem cancelado; antes de enviar, revise a quantidade e o tipo de ativo (token ou LP).
{% endhint %}

### 4. Assine e envie

Confirme a linha de taxa **taxa: 0.02 SOL**, envie e pague na carteira a taxa de serviço, a tarifa de rede e o aluguel. Os tokens/LP vão para a conta de bloqueio. Guarde a assinatura da transação.

### B. Gestão de bloqueios (resgate no vencimento)

### 5. Abra a gestão e conecte a **mesma** carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Lista de gestão de bloqueios vazia"><figcaption><p>Gestão de bloqueios (conecte a carteira / taxa: grátis)</p></figcaption></figure>

Com outra carteira você não vê os mesmos registros. Consultar e filtrar é **grátis**; o status costuma ser bloqueado / resgatável / resgatado.

### 6. Encontre o bloqueio desejado

Dá para buscar pelo endereço do token ou do LP e filtrar por bloqueio de token, bloqueio de LP e status. Confira a quantidade bloqueada e a data de desbloqueio; o resgate só fica disponível quando aparece “resgatável” — no vencimento o ativo **não** volta sozinho para a carteira.

### 7. Resgate depois do vencimento

Clique em resgatar e confirme na carteira. A transferência de resgate cobra **0.0001 SOL** + tarifa de rede. O ativo volta para a carteira de recebimento daquele bloqueio; guarde a nova assinatura e atualize a lista para ver o status mudar para resgatado.

## Resultado e cuidados

* Dá para bloquear qualquer SPL / Token-2022 da carteira, **inclusive LP** (bloquear o LP prova que o pool não pode ser retirado antes do vencimento).
* Regra de desbloqueio: tudo de uma vez no vencimento, não é vesting linear.
* Transação que falha não cobra a taxa de criação (vale o que a página e a rede mostrarem).
* Se o objetivo é abrir mão da liquidez para sempre, e não desbloquear numa data, use [queimar liquidez](../liquidity-management/burn-liquidity.md).

## Perguntas frequentes

### Q: Posso resgatar antes do vencimento?

**A:** Não. Também não dá para cancelar nem encurtar o bloqueio.

### Q: O desbloqueio é liberado em partes?

**A:** Não. No vencimento, o valor inteiro fica disponível de uma vez.

### Q: Dá para bloquear LP?

**A:** Sim. O LP segue o mesmo fluxo de um SPL comum.

### Q: Quanto custa?

**A:** Criar custa **0.02 SOL** + aluguel e tarifa de rede; resgatar custa **0.0001 SOL** + tarifa de rede.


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
