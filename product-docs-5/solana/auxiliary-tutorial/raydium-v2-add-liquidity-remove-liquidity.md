---
description: Guia auxiliar para criar e remover liquidez na interface antiga da Raydium (V2 / AMM); prefira o CreatePool do GTokenTool.
---

# Adicionar / remover liquidez Raydium V2

Este guia mostra, em linhas gerais, como criar e remover liquidez na **interface antiga de liquidez da Raydium** (conhecida como V2 / AMM padrão, que depende do mercado OpenBook). Se você usa principalmente o GTokenTool, vale mais a pena ir direto à página de criação de pool da plataforma; taxas e passos seguem o que está no ar.

## Antes de começar

1. Uma carteira Solana como a Phantom, na mainnet.
2. Normalmente o token alvo já precisa estar **sem autoridade de congelamento** (senão a criação oficial pode retornar `freeze authority enabled`). Isso se resolve em [gestão de token](https://sol.gtokentool.com/zh-CN/Token/management).
3. No caminho antigo da V2, em geral é preciso ter antes um **Market ID da OpenBook**. No GTokenTool, prefira o [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) com **AMM V4** (o fluxo cria o mercado sozinho, sem precisar manter uma página separada de “criar/consultar Market ID”).
4. Reserve a taxa oficial de criação, o aluguel do mercado e a tarifa de rede (os valores mudam com a configuração da Raydium/OpenBook; vale o que cada página mostrar).

## Passo a passo

### Opção recomendada: criação de pool no GTokenTool

Abra [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), escolha **AMM V4** (ou CPMM etc.) e siga o tutorial correspondente em [Gerenciamento de liquidez](../liquidity-management/). A taxa de serviço da plataforma é de **0.08 SOL por pool**.

### Criação na interface oficial V2 (auxiliar)

1. Com o Market ID em mãos, abra a página de liquidez da Raydium (domínio e entradas oficiais mudam; vale a navegação atual em [raydium.io](https://raydium.io); documentos antigos citam `v2.raydium.io/pools`). Se você não salvou o Market ID na hora, também dá para buscar o hash de criação no explorador da Solana e encontrar no detalhe da transação:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Conecte a carteira → crie o pool → informe o Market ID da OpenBook.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Defina as quantidades dos dois lados e o horário de abertura → confirme a inicialização. Normalmente a carteira pede **várias** transações; deixar de assinar uma faz a operação falhar.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. Guarde o ID do AMM / do pool. Antes do horário de abertura, a interface pode não mostrar a posição.

### Remover liquidez na interface oficial

1. Encontre a sua posição em “Liquidez / Portfolio” da Raydium.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Escolha remover, informe a quantidade ou o percentual de LP (MAX remove tudo) → confirme na carteira.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

Também dá para usar o [remover liquidez](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) do GTokenTool (taxa de **0.005 SOL**).

## Resultado e cuidados

* Travamentos ocasionais da interface oficial são comuns; se demorar muito sem responder, atualize, troque de nó ou use o GTokenTool.
* Na Solana, “travar o pool” costuma significar [queimar o LP](../liquidity-management/burn-liquidity.md) ou [criar um bloqueio](../lock/create-lock.md), e não o modelo de plataformas centralizadas de lock.

## Perguntas frequentes

### Q: Apareceu “base token freeze authority enabled”. O que fazer?

**A:** Renuncie à autoridade de congelamento antes de criar o pool.

### Q: Apareceu “base lot size is zero”. O que fazer?

**A:** Saldo insuficiente ou quantidade muito baixa no lado de cotação; aumente a quantidade do token de cotação.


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
