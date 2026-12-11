---
description: Guia auxiliar para criar e remover liquidez na Orca oficial ou no GTokenTool.
---

# Criar / remover liquidez Orca

A Orca é uma das principais DEX da Solana. Você pode criar o pool na interface oficial da Orca ou escolher **Orca** no [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) do GTokenTool.

## Antes de começar

1. Uma carteira Solana; reserve a taxa da plataforma (**0.08 SOL por pool** no GTokenTool) e as taxas de conta/rede do lado da Orca.
2. Saldo do token alvo e do token de cotação; entenda o que significam os parâmetros de pool estável/liquidez concentrada.

## Passo a passo

### Recomendado: GTokenTool

1. Abra [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Escolha **Orca**.
3. Preencha o preço inicial e a quantidade depositada conforme a página → assine. Detalhes em [Criar pool estável Orca](../liquidity-management/orca-create-stable-liquidity.md).

### Interface oficial (auxiliar)

1. Abra a entrada de liquidez/pools em [https://www.orca.so](https://www.orca.so) (documentos antigos citam `orca.so/create-pool`) e conecte a carteira. Preencha as informações do token:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. Escolha o par e o tipo de pool e informe a quantidade ou a faixa de preço.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. Confirme a transação e guarde as informações da posição. Você acompanha tudo em Liquidez / Portfolio:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. Para sair, reduza a liquidez ou feche a posição na página da posição; vale a confirmação na carteira.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## Perguntas frequentes

### Q: Dá para compartilhar o mesmo pool com a Raydium?

**A:** Não. Posições de DEX diferentes não se misturam; na remoção, escolha a plataforma certa.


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
