---
description: "Bot de valor de mercado: gere volume, compre, venda e opere as oscilações com as suas próprias carteiras em lote, em várias redes EVM."
---

# Bot de valor de mercado

O bot de valor de mercado usa o lote de carteiras que você gerou ou importou para comprar e vender o seu próprio token: o volume e a movimentação de holders vêm de carteiras que estão sob o seu controle, não de carteiras alugadas. As estratégias são comprar, vender, gerar volume e operar as oscilações (comprar na baixa e vender na alta, inclusive com proteção contra sanduíche). Faixa de valor, intervalo e slippage são ajustáveis, e cada transação vai para o log de execução.

## Tutorial em vídeo

{% embed url="https://youtu.be/wogKatGN3Ls" %}

O bot roda na sua própria aba do navegador e não envia nada para servidor nenhum; a rede segue o menu do topo da página e qualquer rede EVM aceita pelo site funciona.

## Antes de começar

1. Uma carteira no navegador: MetaMask ou qualquer carteira EVM, usada para conectar a carteira principal da página. Veja como instalar em [Instalar a carteira MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Carteiras de execução: gere um lote de uma vez em “carteiras do bot” ou importe chaves privadas existentes. As chaves ficam só no navegador do seu computador, com opção de definir um modo de desbloqueio; cada carteira precisa do seu próprio saldo — o valor de uma compra mais um pouco de Gas.
3. Custos: a taxa por operação muda de rede para rede (0,0001 BNB por operação na BSC, 0,00003 ETH por operação na Ethereum; vale o que a página mostra). Com a assinatura de valor de mercado ativa, o uso do nó público da plataforma deixa de ser cobrado por operação. **A assinatura só pode ser contratada na BNB Chain** e, depois de ativa, vale também nas outras redes.
4. Token com pool criada: ao informar o endereço do contrato, o painel lista sozinho as pools disponíveis (tipo de pool, moeda de cotação e faixa de taxa).

## Passo a passo

### 1. Escolha a rede e conecte a carteira

Abra o [Bot de valor de mercado](https://www.gtokentool.com/bot/robot?chainId=56), escolha a rede no menu do topo e clique em “conectar carteira” no canto superior direito, selecionando **Injected** (carteira de extensão do navegador, como a MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

### 2. Informe o endereço do token e escolha a pool

Em “1 · ativo negociado”, cole o endereço do contrato do token e o painel lê as pools disponíveis. O nó já vem como o da plataforma (para assinantes, o nó público não é cobrado); a pool pode ser “automática pela liquidez” ou “escolhida manualmente”.

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Informe o endereço do token e escolha o nó e a pool</p></figcaption></figure>

### 3. Escolha a estratégia e ajuste os parâmetros

Em “2 · estratégia”, escolha uma: comprar, vender, gerar volume, operar as oscilações ou volume com proteção contra sanduíche. Depois defina a faixa de valor por operação, o intervalo entre lotes e o slippage; em “configurações avançadas” você define o preço-alvo e a distribuição das carteiras.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Escolha a estratégia e ajuste valor, intervalo e slippage</p></figcaption></figure>

### 4. Prepare as carteiras e comece a rodar

Em “3 · execução”, clique em “gerenciar carteiras” para gerar ou importar as carteiras de execução; primeiro faça a “preparação das carteiras” (colocar Gas e o valor da compra em cada uma) e depois clique em “aprovar antes da execução”.

Escolha o modo de execução, “seguro” ou “rápido”, e defina quantas carteiras operam por rodada. Na primeira execução, use 1 carteira por rodada e valores pequenos; confirme no log que as ordens entram e entenda os motivos das falhas antes de aumentar.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Carteiras do bot: gere ou importe o lote de carteiras</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Defina o modo de execução e as carteiras por rodada e comece</p></figcaption></figure>

### 5. Acompanhe o log e pare quando quiser

O log mostra rodada por rodada e operação por operação, e o hash da transação abre direto no explorer. Trocar de página não para o bot; fechar ou atualizar a página para. Depois de parar, consolide na mesma página o token e a moeda nativa em um único endereço.

## Resultado e cuidados

* O custo fixo de cada rodada de “compra + venda” é: imposto de compra + imposto de venda + taxa da pool × 2 + impacto de preço × 2 + Gas × 2. Em pool sem imposto isso fica em torno de 0,6% a 1%; em token com 5%/5%, uma ida e volta já passa de 10%.
* Volume rápido demais facilita o ataque sanduíche; comece com 1 carteira por rodada e intervalos mais longos.
* As chaves privadas ficam só no navegador do seu computador; guarde bem o arquivo exportado, porque quem tiver acesso a ele leva os fundos.
* O bot roda junto com a aba: fechar ou atualizar a página para as tarefas em andamento.
* A assinatura de valor de mercado só pode ser contratada na BNB Chain; depois de ativa, o bot nas outras redes também usa o nó público sem cobrança por operação.

## Perguntas frequentes

### P: Preciso da assinatura para usar o bot?

**R:** Não, mas sem ela o limite é menor e cada operação custa mais. Com a assinatura, o nó público deixa de ser cobrado por operação. A assinatura só pode ser contratada na BNB Chain e vale em todas as redes.

### P: Onde ficam as chaves privadas das carteiras?

**R:** As carteiras geradas ficam no seu navegador, sobrevivem a um refresh e podem ser exportadas a qualquer momento; dá para guardá-las criptografadas com um modo de desbloqueio.

### P: Quais redes são suportadas?

**R:** As do menu do topo: todas as redes EVM aceitas pelo site (BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, Robinhood e outras).

### P: Por que eu levo sanduíche?

**R:** O ataque sanduíche é quando alguém vê a sua ordem de compra e coloca uma operação antes e outra depois para ficar com a diferença. Você pode usar a estratégia “volume com proteção contra sanduíche”, ou simplesmente alongar os intervalos e reduzir as carteiras por rodada.

### P: Quanto custa gerar volume?

**R:** O custo fixo por rodada de compra e venda está em “Resultado e cuidados”, acima. O objetivo do volume é reduzir ao mínimo a perda estrutural, não lucrar.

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

