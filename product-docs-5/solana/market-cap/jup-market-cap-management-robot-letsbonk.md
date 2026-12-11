---
description: Use a opção Bonk na escolha de DEX da página de valor de mercado. Não existe uma tela separada de Letsbonk.
hidden: true
---

# Volume Jup para tokens Letsbonk

Se o token que você quer negociar está na casa Bonk, a página continua sendo a mesma de valor de mercado: basta escolher “Bonk” em “escolha de DEX”. Não existe item Letsbonk/LetsBonk no menu atual, nem uma tela dedicada a Letsbonk.

O passo a passo completo (escolher o par, importar carteiras, os quatro modos, taxas e log de execução) está em [Bot de volume](jup-volume-bot.md). Este guia só mostra como chegar ao Bonk.

## Demonstração em vídeo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Antes de começar

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. O endereço do token alvo e as carteiras que vão negociar. Confirme que o pool desse token está na Bonk.
3. As taxas são iguais às das outras opções: **0.001 SOL** de taxa de serviço por transação de carteira, ou **0.0001 SOL** para membros, além de tarifa de rede, taxa de prioridade do Gas, taxa da casa de negociação e slippage.
4. Com a operação rodando, a página precisa continuar aberta.

## Passo a passo

### 1. Abra a página de valor de mercado

Abra [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket). A navegação à esquerda mostra “valor de mercado” e a DEX padrão é PumpFun AMM. Também dá para entrar pela [entrada Raydium](raydium-volume-bot.md). Clique em **Connect** no canto superior direito e confirme a rede **Solana Mainnet**. As capturas deste guia são do estado vazio, sem carteira conectada.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Página de valor de mercado, com PumpFun AMM como DEX padrão"><figcaption><p>Entre na página de valor de mercado. Ela não é uma tela separada de Letsbonk</p></figcaption></figure>

### 2. Escolha “Bonk” em “escolha de DEX”

Em “par de tokens”, abra “escolha de DEX”. O menu tem 11 itens, entre eles “Bonk”; não há Letsbonk nem LetsBonk. A lista completa é: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

Depois de marcar “Bonk”, escolha o token alvo e a moeda base, clique em “Importar carteira” em “lista de carteiras” e configure subida, queda, girar volume ou volume anti-sanduíche. Esses passos são iguais aos do tutorial principal e não se repetem aqui.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Bonk visível no menu de escolha de DEX"><figcaption><p>Escolha “Bonk” na escolha de DEX. O menu não tem o nome Letsbonk</p></figcaption></figure>

### 3. Siga o fluxo normal do valor de mercado

Depois de conferir os parâmetros, clique em “Iniciar” no “log de execução” e mantenha a página aberta. Exemplo de subida em [Bot de volume](jup-volume-bot.md), volume anti-sanduíche em [Volume anti-sanduíche Pump.fun](pump.fun-market-cap-anti-pinch-brush-amount.md), e queda com multithread em [Venda rápida multithread](market-cap-multi-threaded-rapid-market-dumping.md).

## Resultado e cuidados

* Bonk é apenas uma opção da “escolha de DEX” da mesma página, não um produto Letsbonk separado nem outra interface.
* Cada transação de carteira custa 0.001 SOL de taxa de serviço, ou 0.0001 SOL para membros, além de tarifa de rede, taxa de prioridade do Gas, taxa da casa de negociação e slippage.
* Se o token tiver vários pools, escolha a DEX correspondente. Escolher a casa errada pode fazer a operação falhar ou gerar prejuízo.
* Com a operação rodando, a página precisa continuar aberta. Cada operação é uma transação on-chain de verdade.

## Perguntas frequentes

### Q: Existe alguma DEX chamada Letsbonk hoje?

**A:** No menu de “escolha de DEX” o nome é “Bonk”; não há Letsbonk nem LetsBonk. Escolha pelo rótulo do menu.

### Q: Depois de escolher Bonk, os modos e as taxas mudam?

**A:** Não existe um conjunto de parâmetros próprio. Os quatro modos, a lista de carteiras, o log e as taxas são iguais aos das outras opções de DEX; veja [Bot de volume](jup-volume-bot.md).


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
