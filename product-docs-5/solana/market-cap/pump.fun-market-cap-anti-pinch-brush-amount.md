---
description: Explicação do modo “volume anti-sanduíche” da página de valor de mercado, incluindo token como taxa e flash loan.
---

# Volume anti-sanduíche Pump.fun

“Volume anti-sanduíche” é um modo de execução da página de valor de mercado, não um site separado. Escolher o par, importar as carteiras, definir o intervalo e acompanhar o log funciona igual ao [Bot de volume](jup-volume-bot.md). Este guia só cobre os campos extras desse modo.

Dá para entrar pela entrada Jup, [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket), ou pela [entrada Raydium](raydium-volume-bot.md), e depois marcar “volume anti-sanduíche” em “modo”.

## Demonstração em vídeo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Antes de começar

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Siga primeiro o [Bot de volume](jup-volume-bot.md) para escolher token alvo, moeda base e DEX e importar as carteiras.
3. As carteiras importadas precisam de SOL próprio para a taxa de serviço da plataforma, a tarifa de rede e a taxa de prioridade do Gas; nas compras, também é preciso ter a moeda base.
4. As taxas são iguais às dos outros modos: **0.001 SOL** de taxa de serviço por transação de carteira, ou **0.0001 SOL** para membros, além de tarifa de rede, taxa de prioridade do Gas, taxa da casa de negociação e slippage.
5. Com a operação rodando, a página precisa continuar aberta.

## Passo a passo

### 1. Abra o valor de mercado e escolha token, DEX e carteiras

Abra [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) (DEX padrão PumpFun AMM) ou use a [entrada Raydium](raydium-volume-bot.md). Clique em **Connect** no canto superior direito e confirme a rede **Solana Mainnet**. As capturas deste guia são do estado vazio, sem carteira conectada.

Em “par de tokens” escolha o token alvo e a moeda base, em “escolha de DEX” selecione o pool certo e em “lista de carteiras” clique em “Importar carteira”. As capturas e a explicação completa desses passos estão no tutorial principal.

### 2. Marque “volume anti-sanduíche” e confira os campos

Em “modo”, marque “volume anti-sanduíche”. As opções de valor são iguais às do modo subida: “fixo” 0.01 SOL por padrão, com “tudo”, “aleatório” e “percentual aleatório”. O intervalo de execução (segundos) vai de 0 a 1 por padrão, o slippage (%) é 10 e o GAS vem em “padrão” com 500000.

A página sugere baixar o GAS no volume anti-sanduíche; se você já foi alvo de sanduíche, dá para subir o GAS para 2 a 3 milhões. Ajuste conforme a situação real, sem ficar só no padrão.

As configurações avançadas vêm desligadas: multithread, vários tokens ao mesmo tempo, token como taxa, flash loan e rodadas de volume. Destas, “token como taxa” e “flash loan” só aparecem no volume anti-sanduíche, não no modo subida. A descrição das configurações avançadas é: “os recursos opcionais ficam todos aqui, recolhidos por padrão; se não precisar, não mexa”.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Modo volume anti-sanduíche: valor, parâmetros de execução, token como taxa e flash loan"><figcaption><p>Marque “volume anti-sanduíche”. Nas configurações avançadas aparecem “token como taxa” e “flash loan”, desligados por padrão</p></figcaption></figure>

### 3. Clique em “Iniciar” e mantenha a página aberta

No “log de execução”, clique em “Iniciar” e, para encerrar, em “Parar”. Sem token escolhido, o “preço atual” pode aparecer como $ NaN. À direita aparece “taxa: 0.001 SOL”. Com a operação rodando, mantenha a página aberta. Este guia não tem captura de resultado.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Log de execução: iniciar, parar, taxa de 0.001 SOL"><figcaption><p>Clique em “Iniciar”. A taxa é de 0.001 SOL</p></figcaption></figure>

## Resultado e cuidados

* “Volume anti-sanduíche” é um modo da mesma página, não uma ferramenta nem um endereço separado.
* Não configure slippage de compra alto demais nem compre rápido demais. Mesmo usando “token como taxa” ou “flash loan”, o risco real depende do slippage e do valor de cada ordem.
* Cada transação de carteira custa 0.001 SOL de taxa de serviço, ou 0.0001 SOL para membros, além de tarifa de rede, taxa de prioridade do Gas, taxa da casa de negociação e slippage.
* Com a operação rodando, a página precisa continuar aberta. Cada operação é uma transação on-chain de verdade.
* O formulário e a ajuda da página atual não falam em Token2022, Ultra, GMGN, RPC nem slippage inteligente. Este guia também não repete frases dos tutoriais antigos, como “opera principalmente no mercado interno da PUMP”, que não existem mais na página.

## Perguntas frequentes

### Q: Qual a diferença entre “volume anti-sanduíche” e “girar volume”?

**A:** “Girar volume” envia ordens conforme as chances de compra e venda e usa faixa de valor de compra, percentual de venda e “quantidade mínima para vender ()”. “Volume anti-sanduíche” tem as mesmas opções de valor do modo subida e acrescenta “token como taxa” e “flash loan”. Os dois modos ficam na mesma página de valor de mercado.

### Q: Só dá para usar volume anti-sanduíche pela entrada Jup?

**A:** Não. A entrada Raydium também oferece “volume anti-sanduíche”. A descrição da página já disse que o modo aparecia só na entrada do agregador, mas hoje ele está nas duas entradas.

### Q: Quanto custa? O que acontece se eu fechar a página?

**A:** Cada transação de carteira custa 0.001 SOL de taxa de serviço, ou 0.0001 SOL para membros, mais tarifa de rede, taxa de prioridade, taxa da casa de negociação e slippage. Ao sair da página a tarefa para, e não há servidor continuando a enviar ordens.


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
