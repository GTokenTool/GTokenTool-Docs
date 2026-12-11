---
description: "Da abertura da página de criação até o deploy: conectar a carteira, preencher os parâmetros e confirmar as taxas"
---

# Prática de emissão

Da abertura da página de criação até o deploy: conectar a carteira, preencher os parâmetros e confirmar as taxas, com as dúvidas completas de cada etapa. O passo a passo está nos tutoriais de cada ferramenta.

## Tutoriais relacionados

- [Token padrão](../chuang-jian-dai-bi/standard-token.md)
- [Comparar tipos de token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Taxas de serviço](../fu-wu-fei-yong.md)

Esta seção foca no fluxo técnico da emissão, da escolha da blockchain ao deploy do token, explicando cada etapa em linguagem simples. As perguntas principais são:

### 1. Parâmetros básicos

* **Nome completo:** o nome do token, como Bitcoin. Pode ser em português, em inglês ou misto.
* **Símbolo:** a sigla do token, como BTC ou ETH. Também pode ser em português, em inglês ou misto.
* **Suprimento total:** a quantidade máxima de tokens. A faixa recomendada vai de 1 bilhão a 10 bilhões. (A quantidade cai de uma vez na carteira; não há emissão parcelada nem mineração.)
* **Decimais:** a menor unidade divisível do token. Pode deixar o padrão.
* **Foto:** algumas blockchains aceitam foto, como a Solana; outras não, como a BSC. E mesmo enviando a foto, isso não significa que ela vai aparecer.

### 2. Entendendo as funções avançadas

* **Mint adicional:** permite emitir mais tokens a qualquer momento, sem limite máximo de suprimento.
* **Blacklist:** quando um endereço entra na blacklist, ele não consegue transferir nem vender o token.
* **Whitelist:** quando um endereço entra na whitelist, ele ganha isenções, como não pagar imposto ou não ter limite de posição.
* **Imposto de queima:** em cada negociação, uma parte dos tokens vai para o endereço de queima (black hole), criando um efeito deflacionário.
* **Imposto de marketing:** em cada negociação, uma parte dos tokens é enviada automaticamente para a carteira de marketing do projeto.
* **Imposto de retorno:** em cada negociação, uma parte dos tokens é adicionada automaticamente ao pool, garantindo liquidez constante.
* **Imposto de dividendos para holders:** em cada negociação, uma parte dos tokens é usada para comprar o token de dividendos e distribuí-lo aos holders.
* **Imposto de dividendos de LP:** em cada negociação, uma parte dos tokens é usada para comprar o token de dividendos e distribuí-la aos detentores de LP.
* **Limite máximo por carteira:** quanto um único endereço pode acumular, para evitar que uma "baleia" domine o token.
* **Comissão de indicação:** o usuário vincula a relação de indicação via airdrop e, quando o indicado negocia, o indicador recebe a comissão. A indicação só pode ser criada até 3 níveis; a taxa é informada em %.
* **Ativar negociação manualmente:** depois de criar o pool, é preciso ligar essa opção para o token poder ser negociado; sem isso, não há negociação.
* **Aumentar holders:** a cada negociação, uma quantidade mínima do token é enviada por airdrop para endereços aleatórios, aumentando o número de holders. O limite é de 10.
* **Anti-bot:** ao ativar a negociação, endereços que compram em sequência muito rápida são tratados como "bots" e entram na blacklist, evitando ataques de robô.
* **Token padrão:** sem funções, sem imposto e sem autoridades — é só um token, com checagem de risco toda verde.
* **Dividendos para holders:** quem segura o token recebe dividendos em outro token (USDT, BNB etc.).
* **Token com retorno de marketing:** o modelo permite configurar o imposto para adicionar liquidez automaticamente, mantendo o pool sempre abastecido, e ainda criar um imposto de marketing para gerar receita extra ao projeto.
* **Token com dividendos de LP:** quem adiciona liquidez e se torna LP recebe recompensas extras em token (normalmente USDT ou BNB).
* **Token com juros compostos:** quem segura o token vê o saldo crescer automaticamente por emissão composta (os modelos anteriores pagam dividendos sobre as negociações; aqui o rendimento vem do mint adicional).
* **Dividendos NFT + dividendos de LP:** o token a ser distribuído precisa ter pool correspondente ao par escolhido, ou ser o mesmo token do pool base — pool em U paga em U, pool em BNB paga em WBNB.
* **Dividendos black hole:** quem envia tokens para o endereço de queima passa a ter direito aos dividendos.
* **Protocolo 314:** um contrato de token que permite negociação mesmo sem passar por swap.
* **Rune:** o usuário envia BNB ou ETH para o endereço de pré-venda e faz mint, recebendo o token (uma forma de captar recursos antes da largada do projeto).
* **Queima do pool de base:** de tempos em tempos, uma parte dos tokens do pool é queimada; como a quantidade do outro ativo (USDT ou BNB) permanece, o preço do token sobe automaticamente.
* **Mineração de LP:** quem adiciona liquidez e se torna LP recebe recompensas de mineração.

### 3. Diferenças entre as blockchains

* **Redes EVM (BSC, ETH, Base, X Layer etc.)**
  * Vantagem: o conjunto de funções mais completo, ideal para lógica de contrato complexa;
  * Desvantagem: custo e complexidade de operação maiores;
  * Particularidade: normalmente não exibem foto do token.
* **Solana**
  * Vantagem: alta popularidade, aceita foto e permite criar tokens com preço estável;
  * Desvantagem: funções simples — só token padrão, token com taxa (Token2022) e dividendos para holders;
  * Particularidade: tem blacklist, mint adicional e atualização dos dados do token.
* **Sui**
  * Vantagem: aceita foto e permite criar tokens com preço estável;
  * Desvantagem: um único tipo de token, sem imposto configurável;
  * Particularidade: tem blacklist, mint adicional e atualização dos dados do token.
* **TRON**
  * Vantagem: permite configurar e alterar foto e descrição;
  * Desvantagem: emissão cara e funções limitadas — hoje só token padrão e token puramente com taxa;
  * Particularidade: nomes que são URL, cópias de outros tokens ou nomes em chinês são bloqueados com facilidade.
* **TON**
  * Vantagem: tem foto;
  * Desvantagem: funções limitadas, com apenas um tipo de token;
  * Particularidade: permite mint adicional e atualização dos dados do token.
