---
description: Logo, pool, lock e operação de valor de mercado, além das dúvidas mais comuns depois do lançamento
---

# Lançamento e circulação

Logo, pool, lock e operação de valor de mercado, além das dúvidas mais comuns depois do lançamento. O passo a passo está nos tutoriais de cada ferramenta.

## Tutoriais relacionados

- [Liquidez e criação de pool](../evm/liquidity/README.md)
- [Lock](../evm/lock/README.md)
- [Bot de valor de mercado](../evm/market/README.md)

Um token só gera valor quando circula — o trabalho não termina no "criar". A gestão do token, o suporte à negociação e a resolução de problemas daí para frente é que definem se o projeto roda bem. É exatamente esse o foco desta seção.

### 1. Depois de emitir, onde ficam os tokens?

* Todos os tokens vão para a carteira conectada no momento da criação.

### 2. Por que não vejo o token na carteira?

* Algumas carteiras não exibem o token automaticamente. É preciso adicioná-lo manualmente, como token personalizado.

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. Depois de emitir, como abrir o código e verificar o contrato?

* Cada blockchain tem exigências diferentes de verificação de contrato:
* Nas redes EVM (BSC, ETH, Base etc.), o código já é aberto por padrão, sem nenhuma ação;
* Na X Layer é preciso abrir o código manualmente ([tutorial de código aberto](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng));
* Em Solana, Sui e TON, por enquanto não é necessário abrir o código;
* Na TRON é preciso abrir manualmente ([tutorial de código aberto](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. Depois de emitir, como colocar o token para negociar?

* É preciso criar um pool de liquidez para o token poder ser negociado. Cada blockchain e cada plataforma de negociação tem seu jeito de criar o pool; veja os tutoriais:
* [Criar liquidez na Raydium AMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Criar liquidez na Raydium CPMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Adicionar liquidez de stablecoin (CLMM) na Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Criar liquidez e comprar no PumpSwap (Solana)](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Criar liquidez no Meteora DLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Criar liquidez na BSC e comprar 100% antes (BNB Chain)](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Criar pool estável Cetus (Sui)](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. Dá para transferir o token sem pool?

* Dá. A transferência entre carteiras não depende de pool e pode ser feita a qualquer momento.

### 6. Por que o token é marcado como alto risco?

* O token padrão não tem risco algum. Muitas plataformas de análise e custódia avaliam risco por regras como autoridades do contrato, tamanho do pool e distribuição de holders — e cada uma usa uma lógica diferente. Funções complexas (mint adicional, blacklist) são marcadas com mais facilidade: o mesmo token pode passar na OKX e reprovar na Binance. Se risco é uma preocupação, crie direto um **token padrão**.

### 7. Por que o token não mostra foto/logo?

* As regras de exibição mudam conforme carteira, blockchain e plataforma:
* **Exibição paga:** algumas plataformas (Ave, carteira TP) só mostram mediante pagamento;
* **Exibição automática:** algumas plataformas (carteira OKX, por exemplo) podem exibir por padrão a foto de tokens da Solana;
* **Upload manual:** algumas blockchains (BSC, ETH) exigem upload da foto, com site e redes sociais para análise;
* **Dados agregados:** algumas plataformas (PancakeSwap, carteira Trust) puxam dados da CMC e da CG.
* Para enviar a foto, fale com o administrador do grupo [@xuxugege](https://t.me/xuxugege).

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. Por que o token não tem preço?

* Quem decide é a plataforma:
* **Mostram preço:** depois de criar o pool e haver negociação, Ave, Dextool, GMGN e similares exibem o preço; a carteira OKX pode exibir;
* **Não mostram:** plataformas como a carteira TP só passam a exibir com "volume alto, muitos holders e pool grande". Não existe padrão único.

### 9. Preciso criar site e whitepaper para o token?

* Recomendado, se orçamento e time técnico permitirem. Um projeto maduro costuma ter site, whitepaper, grupo no Telegram, conta no X, blog no Medium e Discord.
* Sugestões para ir além:
* Contratar uma empresa de auditoria e obter o relatório do token;
* Solicitar listagem na CMC (CoinMarketCap);
* Solicitar listagem na CG (CoinGecko).

### 10. O token pode ser integrado a um negócio físico, empresa ou app?

* Depende da complexidade da integração e, no geral, é pouco provável. É preciso alguém técnico dedicado à integração e o próprio token precisa estar em conformidade.

### 11. O token pode ser usado em outras blockchains?

* Tecnicamente é possível, mas exige construir uma bridge: a bridge leva o token de uma rede para várias outras. Sem bridge, não é possível.

### 12. Emiti o token, mas não tenho dinheiro para o pool nem para o logo. Posso fazer uma pré-venda?

* Pode. A pré-venda serve justamente para captar recursos com o próprio token e usar esse dinheiro em marketing.
* [Pré-venda com rune](https://www.gtokentool.com/createInscription), [IDO de pré-venda privada](https://www.gtokentool.com/idov2?chainId=56).

### 13. Quem pode criar o pool?

* Em teoria, qualquer endereço que tenha o token, mas o normal é o próprio projeto criar. Se você ativar a opção "ativar negociação manualmente", ninguém além do projeto consegue criar.

### 14. Depois de eu criar o pool, onde o usuário negocia?

* Em geral, onde o pool foi criado. Pool na BSC: negociação na PancakeSwap. Na ETH: Uniswap. Na Solana: Raydium, e assim por diante.

### 15. Dá para negociar direto no swap da OKX Wallet ou da carteira TP?

* Nem sempre. As carteiras usam DEX agregadores e só aceitam tokens que atendem aos requisitos delas (o swap da TP e o Swap interno da Phantom, por exemplo, têm exigências claras). Se o seu token não for negociável em alguma carteira, pergunte ao suporte da carteira.

### 16. Quanto é preciso investir para criar o pool? Existe um mínimo?

* Não existe um "mínimo global" para a primeira criação de liquidez — em teoria, dá para colocar bem pouco. Quanto colocar (USDT, BNB, ETH etc.) depende só do seu orçamento e do objetivo do projeto, sem padrão obrigatório.

### 17. Investir mais ou menos faz diferença?

* Em resumo: quanto mais capital no pool, mais tokens ficam disponíveis para compra.

* Com 100 USDT no pool, um usuário consegue comprar de 100 a 200 USDT em tokens por operação;
* Com 10 USDT no pool, cada operação fica limitada a 10 USDT em tokens.

### 18. Existe um jeito de investir pouco e o usuário comprar mais?

* Normalmente o pool precisa ter USDT equivalente para o usuário comprar. Mas em pool estável isso é possível.
* Na Solana, dá para usar a [criação de pool estável CLMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity): com "liquidez de um único token" você adiciona só o seu token, sem precisar de uma moeda de valor como o USDT, e o usuário ainda consegue comprar. Assim você tem "pool pequeno, volume grande".

### 19. Preciso colocar todos os tokens no pool? Posso reservar uma parte?

* Claro. Na primeira criação de liquidez você pode adicionar qualquer quantidade de tokens (sem ultrapassar o suprimento total) — não precisa ir tudo para o pool. Quanto reservar fica a seu critério.

### 20. Os tokens do pool acabam? E se acabarem?

* Pela lógica do contrato, "acabar os tokens do pool" não acontece. A quantidade diminui conforme as compras, mas o preço sobe. O estoque tende a zero e o preço tende ao infinito: ele nunca chega a zero de fato, só vai diminuindo, e quanto mais alto o preço, menos tokens cada compra leva. Para aumentar o estoque, basta adicionar liquidez.

* <mark style="color:blue;">Atenção:</mark> não transfira tokens direto para o endereço do pool — isso pode esvaziar o USDT do pool.

### 21. O dinheiro que coloquei no pool volta?

* Ao criar a liquidez você recebe um token LP, que representa a sua fatia no pool. Enquanto não queimar esse LP, você pode retirar os tokens do pool quando quiser. O quanto sai depende de quanto há no pool no momento.

### 22. Quando alguém compra meu token, para onde vai o dinheiro? Cai direto na minha carteira?

* Não. Quem compra coloca o dinheiro no pool e o pool entrega os tokens. Na venda é o contrário: o token vai para o pool e o pool entrega o dinheiro. Todo o fluxo passa pelo pool; para receber o dinheiro das compras, retire a liquidez.

* Compra: o usuário põe dinheiro no pool e o pool libera tokens;
* Venda: o usuário põe tokens no pool e o pool libera dinheiro;
* Recebimento pelo projeto: é preciso remover a liquidez para ficar com o dinheiro das compras.

### 23. Depois que alguém compra meu token, posso congelar para impedir a venda?

* Se o token tiver blacklist, sim. Mas essa função é perigosa: tokens com ela podem ser marcados como alto risco.

### 24. Como o preço do token é definido?

* O preço inicial vem da proporção da primeira adição de liquidez. Se você adiciona 100 U e 100 tokens, o token estreia a 1 U. Se adiciona 100 U e 10.000 tokens, estreia a 0.01 U, e assim por diante.

* 100 USDT + 100 tokens: preço inicial = 1 USDT por token;
* 100 USDT + 10.000 tokens: preço inicial = 0.01 USDT por token.
* A variação depende só de compra e venda: mais compradores que vendedores, o preço sobe; o contrário, cai. Simples assim — quanto mais se compra, mais sobe; quanto mais se vende, mais cai.

### 25. Dá para fixar o preço do token?

* Com um pool estável, o token oscila dentro de uma faixa estreita, o que deixa o preço relativamente estável.

* [Criar pool estável CLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Criar liquidez no Meteora DLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Criar pool estável Cetus (Sui)](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. Ouvi dizer que criar pool na Solana precisa de market ID. É verdade?

* Não exatamente. A plataforma oferece seis tipos de pool na Solana: AMM, AMM V4, CPMM, CLMM, PumpSwap e pool estável DLMM. Desses, só o AMM exige market ID (é preciso criar o market ID antes, com custo). Se não quiser esse custo, escolha outro tipo — veja os tutoriais:

* [Criar liquidez na Raydium AMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Criar liquidez na Raydium CPMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Adicionar liquidez de stablecoin (CLMM) na Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Criar liquidez e comprar no PumpSwap (Solana)](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Criar liquidez no Meteora DLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. E o que é market ID?

* O Openbook Market ID é um identificador único que permite o seu token ser negociado em plataformas DeFi. Por meio dele, as plataformas reconhecem a sua liquidez, então um ID corresponde a um único par (como USDT/SOL). É um recurso histórico e não obrigatório.

* [Ferramenta de criação de market ID](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [tutorial de criação de market ID](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. Por que, mesmo com o pool criado, aparece "liquidez insuficiente" ao negociar?

* Normalmente são dois motivos:

* A DEX não suporta aquela liquidez (o DEX agregado da carteira OKX, por exemplo, não aceita alguns pools);
* A quantidade da operação é maior que a de tokens no pool: adicione liquidez ou reduza o valor da operação.

### 29. Meu pool é o par BNB. Consigo comprar com USDT?

* Sem problema. O pool converte o USDT em BNB automaticamente e guarda no próprio pool, então pode trocar sem preocupação.
