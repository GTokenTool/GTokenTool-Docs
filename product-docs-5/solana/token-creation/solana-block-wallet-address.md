---
description: Use a autoridade de congelamento do token para congelar ou descongelar contas de holders, uma por uma ou em lote.
---

# Congelar conta Solana

A ferramenta de congelamento permite que o projeto que detém a autoridade de congelamento (Freeze Authority) bloqueie as contas de token de usuários específicos. Com a conta congelada, não entra nem sai esse token — é o equivalente on-chain a “dar block” em alguém. E dá para descongelar quando quiser. Funciona com tokens SPL e Token-2022.

Usos mais comuns: congelar ativos roubados em caso de hack ou golpe, para evitar que continuem sendo movimentados; e limitar a atuação de usuários mal-intencionados e bots no token do projeto. A ferramenta aceita um endereço por vez ou a seleção de contas de holders para executar em lote.

## Preparação

1. Ter mantido a autoridade de congelamento na criação do token, e a carteira conectada precisa ser o endereço dessa autoridade. Se a autoridade já foi renunciada, o recurso não funciona.
2. Os endereços que serão congelados (ou descongelados): pode ser o endereço da carteira do holder ou o endereço da conta de token.
3. SOL suficiente na carteira para a taxa e a tarifa de rede. O “Resumo da operação” no lado direito mostra o custo desta vez (nas capturas, 0.05 SOL para um congelamento avulso e 0.0001 SOL por endereço no lote — vale o que a página mostrar).

## Passo a passo

### 1. Abra a página de congelamento e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

Conecte a carteira e escolha **Main** (mainnet) no seletor de rede.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Conectar a carteira e escolher a rede</p></figcaption></figure>

### 2. Escolha entre congelamento individual e em lote

No topo há dois caminhos: “Congelar / descongelar” trata um endereço por vez; “Congelar / descongelar em lote” filtra os endereços de holders e processa vários de uma vez (veja o passo 4).

Na operação individual, clique em “Congelar / descongelar”. Serve para congelar ou liberar uma carteira de holder ou uma conta de token. Enquanto estiver congelada, a conta não recebe nem envia esse token.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Congelamento individual</p></figcaption></figure>

### 3. Informe o endereço e execute “Congelar” ou “Descongelar”

Primeiro preencha o endereço do token em “Endereço do token”. Depois de carregar, o “Resumo da operação” à direita mostra o endereço da autoridade de congelamento e se a carteira conectada tem a autoridade (só dá para seguir quando aparece “a carteira atual tem autoridade”).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Informar o endereço do token</p></figcaption></figure>

Em “Endereço da operação”, preencha na ordem:

1. **Tipo de endereço**: escolha “Endereço da carteira do holder” ou “Endereço da conta de token”.
2. **Endereço**: informe o endereço que será tratado.
3. **Ação**: escolha “Congelar” ou “Descongelar”.

Com tudo preenchido, o resumo à direita mostra o símbolo do token, o saldo do endereço de destino e o status de congelamento. Confira e clique no botão à direita, confirmando a transação na carteira.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Escolher o tipo de endereço, informar o endereço e a ação</p></figcaption></figure>

### 4. Congelar / descongelar em lote

Para tratar vários endereços de uma vez, clique em “Congelar / descongelar em lote”. Ele filtra os endereços de holders e então congela ou descongela as contas selecionadas de uma vez só.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Congelamento em lote</p></figcaption></figure>

**① Informe o endereço do token**: igual à operação individual, comece pelo endereço do token.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Informar o endereço do token</p></figcaption></figure>

**② Escolha o tipo de endereço e a ação**: o tipo pode ser “Endereço da carteira do holder” ou “Endereço da conta do holder”; a ação pode ser “Congelar” ou “Descongelar”.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Escolher o tipo de endereço e a ação</p></figcaption></figure>

**③ Defina os filtros (opcional)**: dá para preencher “Valor da posição” (≥ quanto em SOL) e “Saldo de tokens” (≥ quanto). O valor da posição é convertido em quantidade de tokens pelo preço atual; se você preencher os dois, os endereços que atenderem a qualquer um dos critérios ficam na lista.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Valor da posição e saldo de tokens são opcionais</p></figcaption></figure>

**④ Preencha a whitelist (opcional)**: um endereço de carteira por linha. Os endereços da whitelist não são congelados.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>Whitelist (itens excluídos)</p></figcaption></figure>

**⑤ Gere a lista de congelamento**: clique em “Consultar endereços de carteiras com saldo”; os endereços que atendem aos critérios entram na “lista de bloqueio”, com o total de endereços. Revise a lista item por item, envie a operação em lote e confirme a transação na carteira.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>Consultar os endereços e gerar a lista de congelamento</p></figcaption></figure>

## Resultado e cuidados

* Depois de concluir, informe o endereço de novo na operação individual e confira o “Status de congelamento” à direita.
* O congelamento afeta só as contas congeladas, não a circulação do token como um todo.
* Antes de congelar em lote, revise com atenção a lista de bloqueio e a whitelist para não congelar usuários legítimos por engano. Se acontecer, dá para reverter com “Descongelar”.

## Perguntas frequentes

### Q: O que é o bloqueio (congelamento)?

**A:** Congelar uma conta significa restringir temporariamente as entradas e saídas desse token naquela conta. Enquanto estiver congelada, ela não recebe, não envia e não negocia o token, até ser descongelada.

### Q: Quem pode congelar contas?

**A:** Só a carteira que detém a autoridade Freeze (congelamento) do token consegue executar o congelamento.

### Q: Uma conta congelada ainda recebe tokens?

**A:** Não. Congelada, a conta não recebe nem envia esse token.

### Q: Como descongelar uma conta?

**A:** A carteira que detém a autoridade Freeze pode iniciar o descongelamento quando quiser, nesta mesma página: basta escolher a ação “Descongelar”.

### Q: O congelamento afeta a circulação normal do token?

**A:** Afeta só as contas congeladas, não a circulação do token como um todo.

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
