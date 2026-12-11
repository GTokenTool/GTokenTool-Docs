---
description: A entrada Raydium abre o mesmo conjunto de ferramentas de valor de mercado, com Raydium AMM como DEX padrão.
---

# Bot de volume Raydium

A entrada Raydium abre o **mesmo** conjunto de ferramentas de “valor de mercado”; a diferença é que a navegação lateral mostra Raydium e a barra da direita traz “este módulo · área Raydium”, com **Raydium AMM** como DEX padrão. O título da página continua “Valor de mercado”, e os quatro modos, a lista de carteiras e o log são iguais aos da entrada Jup. Para a explicação completa de pares, modos e taxas, veja [Bot de volume](jup-volume-bot.md).

## Demonstração em vídeo

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Antes de começar

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. O endereço do token alvo e as carteiras que vão executar as negociações.
3. As carteiras importadas precisam ter SOL próprio para a taxa de serviço da plataforma, a tarifa de rede e a taxa de prioridade do Gas; nas compras, também é preciso ter o token base.
4. As taxas são as mesmas da entrada Jup: **0.001 SOL** de taxa de serviço por transação de carteira, ou **0.0001 SOL** para membros, além de tarifa de rede, taxa de prioridade do Gas, taxa da casa de negociação e slippage.
5. Com o bot rodando, a página precisa continuar aberta.

## Passo a passo

### 1. Entre no valor de mercado pela entrada Raydium

Abra a entrada Raydium: [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

Confirme que a navegação lateral mostra Raydium, que a barra da direita traz “este módulo · área Raydium” e que “escolha de DEX” está em Raydium AMM. Clique em **Connect** no canto superior direito e confirme a rede **Solana Mainnet**. As capturas deste guia são do estado vazio, sem carteira conectada.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Entrada Raydium no valor de mercado, com Raydium AMM como DEX padrão"><figcaption><p>Na entrada Raydium o título continua “valor de mercado”, com Raydium AMM como DEX padrão</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Par de tokens, com Raydium AMM como DEX padrão"><figcaption><p>A mesma área de par da entrada Jup, só que com Raydium AMM como DEX padrão</p></figcaption></figure>

A página não tem RaydiumV2, RaydiumV3 nem um controle separado de “tipo de pool”. Para trocar de pool dentro da família Raydium, mude em “escolha de DEX” para Raydium AMM, Raydium CPMM ou Raydium CLMM. A lista completa com 11 itens e a divergência entre “Raydium Auto” na descrição e o menu suspenso estão em [Bot de volume](jup-volume-bot.md).

### 2. Escolha o par, importe as carteiras e defina o modo

Igual ao tutorial principal: em “par de tokens” escolha o token alvo e o token base, em “lista de carteiras” clique em “Importar carteira” e depois escolha subir o preço, derrubar (dump), girar volume ou girar volume anti-sanduíche. O aviso “leia antes de usar” também vale: não exagere no slippage nem na velocidade das compras; se houver vários pools, escolha a DEX correspondente.

### 3. Clique em “Iniciar” e mantenha a página aberta

No “log de execução” os botões também são “Iniciar”, “Parar”, “Limpar log” e “Consultar pool de liquidez”, com “taxa: 0.001 SOL” à direita. Depois de clicar em “Iniciar”, mantenha a página aberta e clique em “Parar” quando quiser encerrar. Este guia não tem captura de resultado, nem cliques em “Consultar pool de liquidez” ou “Vender tudo”.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Log de execução: iniciar, parar, taxa de 0.001 SOL"><figcaption><p>O log da entrada Raydium é igual ao da entrada Jup, com taxa de 0.001 SOL</p></figcaption></figure>

## Resultado e cuidados

* É a entrada Raydium do **mesmo** conjunto de ferramentas de valor de mercado, não outro produto. A DEX padrão é Raydium AMM, não PumpFun AMM.
* A página não tem RaydiumV2, RaydiumV3 nem um controle separado de “tipo de pool”.
* Cada transação de carteira custa 0.001 SOL de taxa de serviço, ou 0.0001 SOL para membros, além de tarifa de rede, taxa de prioridade do Gas, taxa da casa de negociação e slippage.
* Com o bot rodando, a página precisa continuar aberta. Cada operação é uma transação on-chain de verdade.

## Perguntas frequentes

### Q: Para onde vai hoje o endereço antigo marketManagement?

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` redireciona para a entrada Jup, `https://sol.gtokentool.com/zh-CN/market/jupMarket`. Para entrar pela Raydium já com Raydium AMM selecionado, use `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`.

### Q: Ainda dá para escolher Raydium V2 ou V3?

**A:** A página atual não tem RaydiumV2, RaydiumV3 nem um controle separado de “tipo de pool”. Escolha direto em “escolha de DEX”: Raydium AMM, Raydium CPMM ou Raydium CLMM.

### Q: As taxas e os modos são iguais aos do tutorial Jup?

**A:** São. Os quatro modos, a lista de carteiras, o log e as taxas ficam na mesma página. O passo a passo completo está em [Bot de volume](jup-volume-bot.md).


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
