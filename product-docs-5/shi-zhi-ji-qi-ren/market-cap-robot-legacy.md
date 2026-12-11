---
description: "Bot de valor de mercado (versão antiga): interface e fluxo da versão anterior."
---

# Bot de valor de mercado (versão antiga)

> Este é o tutorial da versão antiga do bot de valor de mercado. A versão nova já está no ar; interface e recursos estão em [Bot de valor de mercado](market-cap-robot.md).

## Vídeo tutorial do bot de valor de mercado

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## Redes e swaps aceitos pelo bot

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4 (CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## Como o bot funciona, na prática

### 1. Conecte a carteira

Bot de valor de mercado: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Abra a página do bot, clique em conectar carteira no canto superior direito (escolha a MetaMask) e depois selecione a rede. Nos exemplos abaixo uso a testnet da BSC. A rede da carteira conectada precisa ser a mesma da rede selecionada, para você não ter prejuízo à toa.

<mark style="color:purple;">Taxa para quem não é assinante: 0,0001 BNB por operação; cada rede cobra um valor diferente, vale o que aparece marcado na tela.</mark> Clique em “`desbloquear os benefícios da assinatura`” para ir à página de contratação.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Conectar a carteira</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Selecionar a rede</p></figcaption></figure>

### 2. Configuração básica

Escolha a exchange, informe o endereço do token e selecione ou digite o tipo de pool correspondente. Se escolher PancakeSwap V3, também é preciso escolher a faixa de taxa da pool.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Configurar os dados do token</p></figcaption></figure>

Depois de configurar, clique em “`buscar pool`” e confirme se as informações da pool estão certas. Se a busca falhar, verifique se os dados da pool estão corretos.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Buscar a pool</p></figcaption></figure>

### 3. Escolha o modo de operação e ajuste os parâmetros

São quatro modos: pump (subir o preço), dump (derrubar o preço), gerar volume e comprar na baixa / vender na alta.

#### Modo pump:

* **Como calcular a compra:** valor, quantidade (se você informar o mesmo número nos dois campos, o valor fica fixo)
* **Intervalo:** 8 a 15 segundos por padrão, ajustável
* **Slippage:** obrigatório, defina conforme a sua necessidade
* **Configurações avançadas:** opcionais
* **Uso das carteiras:** em ordem ou aleatório
* **Preço-alvo:** o programa para quando o preço-alvo é atingido (<mark style="color:purple;">no modo pump, o preço-alvo precisa ser maior que o preço atual</mark>)
* **gasLimit**_**gasPrice**_**carteiras operando ao mesmo tempo:** várias carteiras compram e vendem juntas (<mark style="color:purple;">o modo pump só aceita compra com um clique, e o cálculo da compra precisa ser por valor</mark>); dá para definir quantas execuções (padrão: uma)

Para usar as carteiras operando ao mesmo tempo, clique primeiro em “`autorizar`” e depois em “`comprar com um clique`”.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Parâmetros do modo pump</p></figcaption></figure>

#### Modo dump:

* **Como calcular a venda:** porcentagem, valor, quantidade (se você informar o mesmo número nos dois campos, o valor fica fixo)
* **Intervalo:** 8 a 15 segundos por padrão, ajustável
* **Slippage:** obrigatório, defina conforme a sua necessidade
* **Configurações avançadas:** opcionais
* **Uso das carteiras:** em ordem ou aleatório
* **Preço-alvo:** o programa para quando o preço-alvo é atingido (<mark style="color:purple;">no modo dump, o preço-alvo precisa ser menor que o preço atual</mark>)
* **gasLimit**_**gasPrice**_**carteiras operando ao mesmo tempo:** várias carteiras compram e vendem juntas (<mark style="color:purple;">o modo dump só aceita venda com um clique, e o cálculo da venda precisa ser por quantidade ou porcentagem</mark>); dá para definir quantas execuções (padrão: uma)

Para usar as carteiras operando ao mesmo tempo, clique primeiro em “`autorizar`” e depois em “`vender com um clique`”.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Parâmetros do modo dump</p></figcaption></figure>

#### Modo volume:

* **Probabilidade de compra:** a probabilidade de venda é calculada automaticamente (com 40% de compra, a venda fica em 60%)
* **Como calcular a compra:** valor, quantidade (se você informar o mesmo número nos dois campos, o valor fica fixo)
* **Como calcular a venda:** porcentagem, valor, quantidade (se você informar o mesmo número nos dois campos, o valor fica fixo)
* **Intervalo:** 8 a 15 segundos por padrão, ajustável
* **Preço mínimo:** se durante a execução o preço atual cair abaixo do mínimo, a execução para; padrão 0 (opcional)
* **Preço máximo:** se durante a execução o preço atual passar do máximo, a execução para; padrão infinito (opcional)
* **Slippage:** obrigatório, defina conforme a sua necessidade
* **Configurações avançadas:** opcionais
* **Uso das carteiras:** em ordem ou aleatório
* **gasLimit**_**gasPrice**_**carteiras operando ao mesmo tempo:** várias carteiras compram e vendem juntas (<mark style="color:purple;">o modo volume não aceita</mark>); dá para definir quantas execuções (padrão: uma)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Parâmetros do modo volume</p></figcaption></figure>

#### Modo comprar na baixa / vender na alta:

* **Como calcular a compra:** valor, quantidade (se você informar o mesmo número nos dois campos, o valor fica fixo)
* **Como calcular a venda:** porcentagem, valor, quantidade (se você informar o mesmo número nos dois campos, o valor fica fixo)
* **Intervalo:** 8 a 15 segundos por padrão, ajustável
* **Preço mínimo:** abaixo de determinado preço o bot começa a comprar, o que serve de piso para o valor de mercado
* **Preço máximo:** acima de determinado preço o bot começa a vender, o que serve de teto para o valor de mercado
* **Slippage:** obrigatório, defina conforme a sua necessidade
* **Configurações avançadas:** opcionais
* **Uso das carteiras:** em ordem ou aleatório
* **gasLimit**_**gasPrice**_**carteiras operando ao mesmo tempo:** várias carteiras compram e vendem juntas (<mark style="color:purple;">o modo comprar na baixa / vender na alta não aceita</mark>); dá para definir quantas execuções (padrão: uma)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Parâmetros do modo comprar na baixa / vender na alta</p></figcaption></figure>

### 4. Importe as carteiras

Clique em “`importar carteira`”, informe a chave privada e clique em “`importar`”.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Importar carteira</p></figcaption></figure>

Quando a importação termina, a parte de baixo mostra o saldo da carteira, o saldo de token da pool e o saldo de token. Se não aparecer, clique em “atualizar” para buscar o saldo mais recente. <mark style="color:purple;">Recomendo atualizar antes de cada operação, para a transação não falhar por saldo insuficiente.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Carteira importada</p></figcaption></figure>

### 5. Comece a operar

Clique em “`começar`” para iniciar as operações. Se você não definiu preço-alvo nem ativou as carteiras operando ao mesmo tempo, é preciso clicar em “`parar`” manualmente. Quando uma transação dá certo, o hash aparece; clique nele para abrir o explorer da rede e ver os detalhes.

#### Modo pump:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Log de operações do modo pump</p></figcaption></figure>

Clique em “`atualizar`” para ver se a compra entrou.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Resultado do modo pump</p></figcaption></figure>

#### Modo dump:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Log de operações do modo dump</p></figcaption></figure>

Clique em “`atualizar`” para ver se a venda entrou.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Resultado do modo dump</p></figcaption></figure>

#### Modo volume:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Log de operações do modo volume</p></figcaption></figure>

Clique em “`atualizar`” para ver se as operações entraram.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Resultado do modo volume</p></figcaption></figure>

#### Modo comprar na baixa / vender na alta:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Log de operações do modo comprar na baixa / vender na alta</p></figcaption></figure>

Clique em “`atualizar`” para ver se as operações entraram.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Resultado do modo comprar na baixa / vender na alta</p></figcaption></figure>

### 6. Outros recursos

#### Gerar carteiras:

Clique em “`gerar carteiras`”, informe quantas quer gerar e clique em “`confirmar`”. <mark style="color:purple;">Atenção: gerar carteiras substitui as que já existem e elas não podem ser recuperadas. Salve sem falta as chaves privadas das carteiras atuais.</mark><mark style="color:purple;background-color:purple;">Uso gratuito.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Gerar carteiras</p></figcaption></figure>

Depois de gerar, clique em “`exportar chaves privadas`”. <mark style="color:purple;">Confirme que as informações foram baixadas por completo, para não ter prejuízo à toa.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Exportar chaves privadas</p></figcaption></figure>

#### Transferir:

Clique no botão `transferir` ao lado da moeda para enviar o token da carteira conectada para cada carteira. <mark style="color:purple;">Cada transferência custa 0,02 BNB, paga pela carteira conectada; assinantes pagam metade.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Transferência em lote</p></figcaption></figure>

Quando a transferência termina, aparece um aviso de sucesso; você também pode clicar em “`atualizar`” para ver como ficou.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Transferência em lote concluída</p></figcaption></figure>

#### Vender de uma carteira só:

Clique no botão `vender` ao lado da carteira para vender todos os tokens daquela carteira. <mark style="color:purple;">A taxa é a mesma do modo dump,</mark><mark style="color:purple;background-color:purple;">e para assinantes é grátis.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Vender de uma carteira só</p></figcaption></figure>

#### Vender tudo com um clique:

Clique em “`vender tudo com um clique`” para vender os tokens de todas as carteiras. <mark style="color:purple;">A taxa é a mesma do modo dump,</mark><mark style="color:purple;background-color:purple;">e para assinantes é grátis.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Vender tudo com um clique</p></figcaption></figure>

#### Coleta:

Clique no botão de coleta ao lado da moeda para juntar os tokens de todas as carteiras em um endereço escolhido. <mark style="color:purple;background-color:purple;">Uso gratuito.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Coleta em lote</p></figcaption></figure>

## Perguntas frequentes

### P: Quem compra e vende em lote é identificado como sanduíche ou como bot?

**R:** Não. Sanduíche e bot se apoiam em antecipar blocos e isso é fácil de identificar. Já as compras e vendas do sistema de valor de mercado são operações normais e não são classificadas como bot.

### P: A plataforma tem acesso às suas chaves privadas?

**R:** De jeito nenhum: a sua chave privada não fica armazenada na plataforma, tudo roda no front-end. Pode usar tranquilo.

### P: Quantas carteiras dá para importar?

**R:** Para manter a operação estável e fluida, o ideal é importar menos de 100 carteiras por vez.

### P: Quanto custa transferir em cada rede (assinantes pagam metade)?

**R:** Cada rede tem a sua taxa de transferência; vale o que aparece marcado na página.

* Ethereum: 0,002 ETH
* BSC: 0,02 BNB
* Arbitrum: 0,002 ETH
* Base: 0,002 BSAE
* Polygon: 0 POL
* X Layer: 0,05 OKB
* Robinhood: 0,002 ETH

### P: Qual é o custo para quem não é assinante em cada rede?

**R:** Cada rede tem o seu custo; vale o que aparece marcado na página.

* Ethereum: 0,00003 ETH
* BSC: 0,0001 BNB
* Arbitrum: 0,00003 ETH
* Base: 0,00003 BSAE
* Polygon: 0,2 POL
* X Layer: 0,001 OKB
* Robinhood: 0,00003 ETH

### P: Quais erros são mais comuns?

* Tem Gas, mas falta token da pool

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Tem token da pool suficiente, mas falta Gas

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Falta tanto Gas quanto token da pool

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

### Conecte-se ao GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
