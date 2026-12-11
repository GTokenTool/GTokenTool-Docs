---
description: O que é emitir token, qual rede escolher e se precisa de código — os conceitos que você precisa entender antes da primeira emissão
---

# Conceitos básicos

O que é emitir token, qual rede escolher e se precisa de código: os conceitos que vale entender antes da primeira emissão. O passo a passo de cada operação está nos tutoriais de cada ferramenta.

## Tutoriais relacionados

- [Visão geral dos recursos](../functions.md)
- [Suporte a múltiplas redes](../evm/start/duo-lian-zhi-chi.md)
- [Comparar tipos de token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)

Esta seção foca nos conceitos centrais e na lógica por trás da emissão de tokens, para quem está começando formar a base certa e não tropeçar em confusão de termos. As perguntas principais são:

### 1. O que exatamente queremos dizer com "emitir um token"?

* **Emitir token:** é criar um Token em uma blockchain. O nome e a quantidade são definidos por você — você é o criador daquele token.

### 2. Qual rede é melhor para quem está começando?

* **Adequação técnica para iniciantes:** em termos de barreira técnica e custo, **BNB Smart Chain (BSC) e Solana** são as mais indicadas para os primeiros testes, e o GTokenTool suporta várias redes importantes.

### 3. Como faço para emitir um token?

* Normalmente, emitir um token exige um programador escrevendo o código e depois fazendo o deploy na blockchain. Se você não programa, pode usar uma plataforma de emissão com um clique como o GTokenTool: basta pagar uma pequena taxa de serviço para criar o token.

### 4. A plataforma de emissão tem backdoor?

* A plataforma ganha com a taxa de serviço, ou seja, a taxa de criação. A cada token criado, o GTokenTool cobra o valor correspondente. Os contratos do GTokenTool são de código aberto e podem ser verificados no explorador de blocos. Se ainda tiver dúvida, você mesmo pode auditar o código.

### 5. Quanto de taxa de serviço preciso pagar para emitir um token?

* O valor varia conforme a blockchain e costuma ser pago na moeda nativa daquela rede. Por exemplo, na BNB Chain cobramos em BNB; na Solana, em SOL. O valor de cada rede está no [documento de taxas](https://docs.gtokentool.com/fu-wu-fei-yong).

### 6. Depois de emitir, o token já pode ser negociado?

* Basta criar um pool de liquidez (Liquidity Pool) para o token que ele pode ser negociado.

### 7. O token que eu emitir pode ser listado na Binance ou na OKX?

* Em teoria, não: é preciso o aval da exchange.

### 8. O token aparece com preço?

* Algumas plataformas mostram (Ave, GMGN, Dextool), outras não. Nesse caso, vale perguntar ao suporte de cada plataforma.

### 9. Dá para ver a foto e a descrição do token?

* As regras mudam conforme a plataforma e a carteira: algumas mostram direto, algumas cobram para mostrar e outras não mostram.

### 10. O token que criei aparece no GMGN e no Eagle?

* Claro. Basta criar liquidez e ter negociação: GMGN, Ave, Dextool, DexScreener (Eagle) e similares passam a exibir o token.

### 11. Meu token vai passar em todas as checagens de risco? Pode ser marcado como alto risco?

* O risco varia conforme a blockchain e as funcionalidades do token. Se risco é uma preocupação para você, não crie um token com funções: use o token padrão, que passa com tudo verde nas checagens. Afinal, qualquer função extra pode ser lida como risco.

### 12. O que é mercado interno? Qual a diferença para a emissão com um clique?

<table><thead><tr><th width="101.99996948242188">Tipo</th><th>Precisa de pool?</th><th>De quem são os tokens?</th><th>Mecânicas</th><th>Controle do projeto</th></tr></thead><tbody><tr><td>Emissão no mercado interno</td><td>Não precisa criar pool</td><td>É preciso comprar; não vem com tokens iniciais</td><td>Nenhuma função</td><td>Praticamente nenhum controle</td></tr><tr><td>Emissão com um clique</td><td>É preciso criar o pool manualmente</td><td>Todos os tokens vão para a sua carteira</td><td>Permite criar várias funções</td><td>Mais controle</td></tr></tbody></table>

* Emissão no mercado interno: depois de emitir não é preciso criar pool, mas você não recebe tokens — precisa comprar. E o token não tem nenhuma função, então o projeto praticamente não tem controle.
* Emissão com um clique: todos os tokens caem no seu endereço, mas você precisa criar o pool manualmente. O projeto tem mais controle e pode criar tokens com funções diferentes.

Hoje o GTokenTool, além da [emissão com um clique](https://sol.gtokentool.com/zh-CN/Token/createToken), também suporta [emissão no mercado interno da Pump](https://sol.gtokentool.com/zh-CN/pump/bundle) e [emissão na LetsBonk](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken), com várias ferramentas de negociação em bundle para deixar as operações mais eficientes.

### 13. De quem é a autoridade do token? Como mudo as funções?

* Alguns tokens têm autoridade, outros não (o token padrão, por exemplo). Se o seu token tiver, a autoridade fica por padrão na carteira que pagou a taxa de emissão. Pelo nosso console ou pelas ferramentas de gestão de autoridades, você usa essas permissões ou abre mão delas.
* [Gestão de tokens Solana](https://sol.gtokentool.com/), [console multichain de tokens na BSC](https://www.gtokentool.com/managetokens).

<figure><img src="../.gitbook/assets/Snipaste_2026-12-01_14-17-34.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2026-12-01_14-20-46.png" alt=""><figcaption></figcaption></figure>

### 14. Que carteira preciso ter para emitir?

* **Carteira (software/extensão):** no computador, instale o Chrome e uma extensão de carteira. Recomendamos a MetaMask e a OKX Wallet. No celular, recomendamos o app da OKX, o app da TokenPocket e o app da MetaMask.
* **Ativos (tokens):** o app de carteira gera o endereço, e esse endereço precisa ter o ativo necessário para pagar a taxa de emissão. Por exemplo, para emitir na BSC é preciso ter pelo menos 0.05 BNB na carteira.
