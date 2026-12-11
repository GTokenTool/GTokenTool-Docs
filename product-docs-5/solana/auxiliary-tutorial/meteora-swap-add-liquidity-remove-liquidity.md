---
description: Guia auxiliar para criar e remover liquidez DLMM / DAMM na interface oficial da Meteora ou no GTokenTool.
---

# Adicionar / remover pool Meteora swap

A Meteora oferece infraestrutura de liquidez na Solana (com pools dinâmicos, DLMM e mais). Depois de criar o pool, o token pode entrar nas rotas de agregadores como a Jupiter (se aparece ou não depende das regras da Jupiter e da qualidade do pool).

## Antes de começar

1. Uma carteira Solana com token alvo e token de cotação suficientes (SOL/USDC etc.).
2. Se quiser facilitar a indexação pelos agregadores, é preciso atender aos requisitos deles de volume de liquidez (vale a documentação da Jupiter).
3. Também dá para criar direto no CreatePool do GTokenTool, escolhendo **DLMM** ou **DAMM V2**.

## Passo a passo

### Recomendado: GTokenTool

Abra [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), escolha **DLMM** ou **DAMM V2** e preencha conforme o tutorial correspondente. Taxa de plataforma de **0.08 SOL por pool**.

### Interface oficial (auxiliar)

1. Abra o app da Meteora: [https://app.meteora.ag](https://app.meteora.ag) (as entradas de tipo de pool seguem a navegação oficial). Encontre “Create Pool”:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Escolha “Create Pool” e selecione o tipo de pool conforme o projeto (pool volátil / pool estável etc.; algumas opções de meme podem travar a liquidez para sempre, então leia a descrição com atenção).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Escolha o Base (o seu token) e o Quote (SOL/USDC etc.) e informe as quantidades iniciais para definir o preço.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. Depois da confirmação na carteira, você entra na página do pool, onde gerencia com Deposit / Withdraw / Swap.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### Remover o pool

Na página oficial do pool, escolha **Withdraw**, ou use o [remover liquidez](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) do GTokenTool (em DAMM V2 etc., escolha o tipo de pool certo).

## Perguntas frequentes

### Q: É obrigatório ter 500 dólares de liquidez?

**A:** Esse era um limite empírico de documentos antigos para “entrar mais fácil na Jupiter”, não uma exigência on-chain para criar o pool; vale o requisito mais recente de listagem/roteamento da Jupiter.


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
