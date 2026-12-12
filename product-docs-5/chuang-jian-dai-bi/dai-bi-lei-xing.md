---
description: "Como os 7 tipos de token da GTokenTool funcionam e qual escolher: padrão, dividendos do buraco negro, retorno de marketing, dividendos para holders, dividendos de LP, juros compostos e dividendos NFT"
---

# Tipos de token (7)

A escolha é feita uma única vez, em “Escolher o tipo de token” na página de criação, e define a mecânica de negociação e a estrutura de custos do contrato. Tipo errado significa implantar de novo: confira a tabela abaixo antes de decidir.

## Tutorial em vídeo

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Tipo | Mecânica | Indicado para | Custo na BSC | Atenção |
| --- | --- | --- | --- | --- |
| [Token padrão](../evm/start/duo-lian-zhi-chi.md) | Sem imposto de negociação e sem mecânica extra, contrato limpo | Projetos que querem um contrato genérico e vão operar por conta própria | 0.05 BNB | Carteiras, DEXs e exploradores reconhecem como token padrão |
| [Dividendos do buraco negro](black-hole-dividends.md) | O imposto das negociações vai para o endereço do buraco negro e é queimado, virando peso de dividendos | Quem quer um modelo deflacionário e usar o volume para remunerar holders | 0.01 BNB; 0.25% descontado em cada negociação | Lógica complexa e Gas mais alto por transação; evite chains com Gas caro |
| [Retorno de marketing](liquidity-generator-token.md) | O imposto vai para a carteira de marketing e volta automaticamente como liquidez | Projetos com verba de divulgação de longo prazo e caixa recorrente | 0.05 BNB | Os impostos de compra e de venda são configurados separadamente |
| [Dividendos para holders](baby-token.md) | O imposto vira um token principal e é distribuído aos holders conforme a posição | Projetos de comunidade que incentivam o holding | 0.05 BNB | Dá para definir valor mínimo por pagamento e posição mínima; Gas mais alto |
| [Com pool (dividendos de LP)](add-pool-lp-dividend-token.md) | O imposto é distribuído proporcionalmente a quem detém LP | Quem quer aprofundar o pool e reduzir o slippage | 0.05 BNB | Só há LP para distribuir depois que alguém adiciona liquidez |
| [Juros compostos](interest-bearing-token.md) | O saldo rende juros compostos automaticamente e cresce com o tempo | Quem quer premiar holding longo, sem pressa para vender | 0.05 BNB | Os parâmetros podem ser alterados antes do início dos juros; depois ficam travados. Desligar os juros interrompe o rendimento, e dá para religar depois |
| [Dividendos NFT + LP](nft-dividend-token.md) | O imposto é dividido entre holders de NFT e detentores de LP | Quem já tem comunidade de NFT e quer vincular NFT e token | 0.05 BNB | Precisa de um contrato NFT pronto; o peso de NFT e de LP é ajustável |

Os valores da tabela são os do token padrão na BSC. Ethereum, Base e Arbitrum cobram 0.02 ETH; X Layer, 0.2 OKB; Core, 1 CORE. Nas outras chains e nos outros tipos vale o que a página de criação mostra — o Gas da rede é cobrado à parte. O leque de tipos disponível em cada chain também aparece na página de criação.

## Como escolher: responda a três perguntas

1. **Precisa de imposto de negociação?** Se não, use o token padrão: o contrato é mais simples e as ferramentas que você plugar depois encontram menos limites.
2. **Para quem vai o imposto?** Para os holders, dividendos para holders; para divulgação, retorno de marketing; para engrossar o pool, dividendos de LP; para deflação, dividendos do buraco negro.
3. **Existe outro ativo no projeto?** Se há comunidade de NFT, dá para somar dividendos NFT; se a ideia é rendimento composto, escolha juros compostos.

## O imposto não é comissão da plataforma

Os 0,25% descontados sobre o volume na modalidade de dividendos do buraco negro são executados pelo contrato do token e não têm nenhuma relação com a taxa de serviço da plataforma. A taxa da plataforma é cobrada uma única vez, na implantação; valores em [Taxas de serviço](../fu-wu-fei-yong.md).

## Perguntas frequentes

### Q: Escolhi um tipo com imposto. Dá para mudar a alíquota depois?

Depende de o contrato daquele tipo abrir ou não um ponto de alteração, e a página de criação indica isso. Nos tipos sem essa opção, a alíquota fica definida na implantação.

### Q: Quando os parâmetros do token com juros compostos ficam travados?

Antes de iniciar os juros compostos, os parâmetros de distribuição podem ser alterados; ao iniciar, ficam travados e não mudam mais. Desligar os juros só interrompe o rendimento — depois é possível ligar de novo.

### Q: Dá para emitir um token padrão e um token com dividendos na mesma chain?

Dá. São duas implantações independentes, que geram dois contratos sem relação entre si, e cada uma paga a taxa de serviço uma vez.

### Q: Como combinar tipo e chain?

Os tipos valem para qualquer chain EVM e o processo é idêntico. Escolha o tipo nesta página e depois vá para o [tutorial de criação de token](biao-zhun-dai-bi/README.md) para selecionar a chain e o ponto de entrada.

