---
description: "Copy trade: vigia as pools V2/V3 de um token e replica automaticamente as compras e vendas on-chain, com whitelist, faixa de valor, proporção e direção."
---

# Copy trade

O copy trade não segue a conta de um influencer: ele vigia **todas as pools V2/V3** de um token nas exchanges (PancakeSwap, Uniswap e as implantações delas em cada rede). Quando aparece uma compra ou venda que bate com as regras, você replica a operação na proporção definida; também dá para fazer o contrário: o outro compra e você vende, o outro vende e você compra.

As configurações que importam: a whitelist define “quem seguir”, a faixa de valor define “a partir de que tamanho vale seguir”, a proporção define “quanto seguir” e a direção define “seguir a compra ou seguir a venda”. Quando a regra bate, a transação sai direto, sem segunda confirmação — por isso os padrões são conservadores. Valide com valor pequeno antes de aumentar.

As carteiras de execução são exatamente as mesmas importadas no [bot de valor de mercado](market-cap-robot.md), não existe uma lista separada. O copy trade é uma página independente: navegar para outras páginas do site não interrompe a execução.

## Antes de começar

1. Uma carteira no navegador, com a rede trocada para uma das aceitas pelo copy trade. Hoje: BNB Chain, testnet da BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood e Arc; nas outras redes a página avisa “copy trade não suportado nesta rede”. Veja como instalar em [Instalar a carteira MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Carteiras de execução: gere ou importe no painel de carteiras do [bot de valor de mercado](market-cap-robot.md) ou em “gerenciar carteiras”, nesta mesma página. Cada carteira precisa de três coisas: o valor da operação, os 5% de taxa de serviço e pelo menos 0,001 da moeda nativa reservado para gas.
3. Token com pool criada: o token precisa ter pool em uma exchange V2 ou V3, como PancakeSwap ou Uniswap. Ao informar o endereço do contrato a página busca a pool sozinha, você não precisa procurar o endereço da pool antes.
4. Custos: **5%** sobre o valor executado, cobrados na moeda de cotação (pool em moeda nativa, cobra em BNB; pool em USDT, cobra em USDT). Na compra, a taxa sai da carteira; na venda, sai do valor recebido. Não há taxa fixa por rede e não é preciso assinatura.

## Passo a passo

### 1. Abra a página do copy trade e conecte a carteira

Abra o [Copy trade](https://www.gtokentool.com/bot/follow?chainId=56), confirme no menu do topo que está na BNB Chain e clique em “conectar carteira” no canto superior direito, escolhendo **Injected** (carteira de extensão, como a MetaMask). Só depois de conectar você vê as carteiras de execução e consegue enviar transações.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

### 2. Escolha a DEX, informe o token e a faixa de taxa

Em “configuração do copy trade”, escolha primeiro a DEX (na BNB Chain: PancakeSwap V2/V3, Uniswap V2/V3) e cole o endereço do contrato do token que você quer seguir. Assim que o endereço é preenchido, o painel busca a pool e mostra na barra de resumo o par, o preço de referência e as pools sendo monitoradas.

Se a DEX escolhida for V3, escolha também a taxa: PancakeSwap V3 tem 0,01% / 0,05% / 0,25% / 1%, e Uniswap V3 tem 0,01% / 0,05% / 0,3% / 1%; as faixas sem pool nessa DEX ficam cinza. Cada faixa tem um preço diferente, e a escolha é sua. Deixando “moeda de cotação (pool)” em branco, a pool é em moeda nativa (BNB); também dá para escolher USDT e outras moedas de cotação.

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>Escolha a DEX e informe o token; o painel encontra o par e as pools monitoradas</p></figcaption></figure>

### 3. Defina whitelist, faixa de valor e direção

Na **whitelist**, um endereço por linha, você decide de quais endereços as operações serão seguidas; deixando em branco não há restrição de quem seja, mas aí todas as operações da pool entram na conta (a página avisa em vermelho). Os **endereços excluídos** são os que você não quer seguir, e as carteiras de execução entram automaticamente nessa lista para você não operar contra si mesmo.

A **faixa de valor monitorada** é preenchida na moeda de cotação (BNB, no caso de pool em moeda nativa); ordem de origem abaixo do mínimo ou acima do máximo não é seguida, e deixar o máximo em branco significa sem limite. A **proporção** é a porcentagem da quantidade da ordem de origem, de 1 a 500: para seguir compras, o cálculo é sobre o BNB gasto pela origem — origem comprando 1 BNB com 100% replica 1 BNB, com 10% replica 0,1 BNB; para seguir vendas, o cálculo é sobre a quantidade de tokens vendida pela origem. A **proteção de slippage** define o mínimo que você aceita receber na operação, 10% por padrão.

Por último, marque a direção: para compras da origem você pode “seguir comprando” ou “vender ao contrário”; para vendas da origem, “seguir vendendo” ou “comprar ao contrário”. Pode ligar só um dos dois. Repare no aviso logo abaixo: quando a regra bate, a transação sai direto, sem segunda confirmação, e cada operação paga 5% de taxa sobre o valor executado.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Whitelist, faixa de valor, proporção, slippage e direção</p></figcaption></figure>

### 4. Prepare as carteiras de execução

Abra o card “carteiras de execução”: ele lista o mesmo pool de carteiras do bot de valor de mercado, na tabela endereço / saldo em moeda nativa / saldo de token / ordem de uso. O copy trade usa essas carteiras em rodízio, e cada uma precisa cobrir “o valor da operação + 5% de taxa” e ainda sobrar um pouco de moeda nativa para o gas.

Se faltam carteiras ou você quer trocar o lote, clique em “gerenciar carteiras” no canto direito do card para abrir as “carteiras do bot” e importar chaves privadas ou gerar carteiras novas. Com o copy trade rodando não dá para trocar o pool de carteiras: pare primeiro.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>Carteiras de execução: endereço, saldo e ordem de uso</p></figcaption></figure>

### 5. Inicie o copy trade

Clique em “iniciar copy trade” para começar o monitoramento. Enquanto roda, aparece uma faixa vermelha de “copy trade em execução” no topo do painel, com quatro contadores: varridas / compatíveis / executadas / ignoradas. Nesse momento as configurações ficam travadas; para mudar algo, clique em “parar copy trade” antes. Navegar para outras páginas do site não interrompe; fechar ou atualizar a página, ou trocar de rede, interrompe.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>Clique em “iniciar copy trade” para monitorar as operações da pool</p></figcaption></figure>

## Resultado e cuidados

Depois de iniciar, o log escreve linha por linha: os pares e a quantidade de pools monitoradas, as configurações que entraram em vigor e o motivo de cada operação seguida ou ignorada.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Log de execução: pools monitoradas, configurações em vigor e operações filtradas</p></figcaption></figure>

* No log, o hash marcado como “origem” é a transação de outra pessoa que disparou o copy trade; o marcado como “operação” é a sua. Os dois abrem no explorer ao clicar.
* As operações ignoradas aparecem de duas formas: as filtragens (fora da whitelist, endereço excluído, direção não ligada) são agrupadas em uma linha “filtradas no último minuto”, com a contagem; as de valor fora da faixa, saldo insuficiente na carteira ou reserva de gas curta viram uma linha de “ignorada” na hora. “Ocultar ignoradas” esconde essas linhas.
* Os 5% de taxa de serviço são só um dos custos: some a taxa da pool (cerca de 0,25% a 0,3% na V2, e a faixa escolhida na V3), o slippage e o gas. O copy trade replica a operação de outra pessoa segundo as suas regras e não garante que a cópia dê lucro.
* Com a whitelist em branco, qualquer compra da pool dentro da faixa de valor dispara a cópia. Recomendo começar com um ou dois endereços e proporção em torno de 10%, rodar uma operação pequena com sucesso e só depois aumentar.
* O copy trade invertido também gasta dinheiro de verdade: comprar quando o outro vende é apostar contra uma alta consistente. Valide com valor pequeno.
* Trocar de rede na barra do topo para o copy trade na hora (o monitoramento é das pools da rede antiga); se você trocar o token ou a faixa de taxa, confira de novo as “pools monitoradas” na barra de resumo.
* A chave privada das carteiras de execução só assina no navegador do seu computador; o copy trade em si não guarda nem envia chave privada nenhuma. O pool de carteiras é o mesmo do bot de valor de mercado.

## Perguntas frequentes

### P: O copy trade usa a minha chave privada?

**R:** As carteiras de execução são geradas ou importadas no painel do bot de valor de mercado, e a assinatura acontece no navegador do seu computador; o copy trade não guarda nem envia chave privada.

### P: Quais redes são suportadas?

**R:** BNB Chain, testnet da BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood e Arc. Ao entrar em outra rede, a página avisa “copy trade não suportado nesta rede: esta rede ainda não tem exchanges V2/V3 configuradas”.

### P: Dá para deixar a whitelist em branco?

**R:** Dá, mas aí você está seguindo a pool inteira: qualquer compra dentro da faixa de valor dispara. Se quer seguir só algumas pessoas, coloque um endereço por linha.

### P: Por que algumas operações não foram seguidas?

**R:** Faixa de valor, whitelist, endereços excluídos e direção já filtram uma parte; mesmo batendo as regras, a operação pode ser ignorada por saldo insuficiente na carteira, reserva de gas curta ou atraso do nó. O log mostra o motivo exato, e os motivos de filtragem são contados juntos.

### P: Como é calculada a taxa de serviço?

**R:** 5% sobre o valor executado, na moeda de cotação. Por exemplo, em pool de moeda nativa, seguindo com 100% uma compra de 1 BNB, a operação gasta 1 BNB mais 0,05 BNB de taxa (fora o gas); na venda, os 5% saem do valor recebido.

### P: Qual é a relação entre copy trade e bot de valor de mercado?

**R:** Os dois usam o mesmo lote de carteiras de execução e a mesma lista de nós, mas o copy trade é uma página própria (/bot/follow) e segue operações reais da pool, não gera volume por intervalo. Ao trocar de rede, o copy trade para.

### P: O que é copy trade invertido?

**R:** É inverter a direção: se a origem compra, você vende; se a origem vende, você compra. Serve para hedge ou para pegar o repique, mas é ordem real, também dá prejuízo. Valide com valor pequeno.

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
