---
description: Na página de valor de mercado, escolha o par e a DEX, importe as carteiras e execute em lote nos modos subida, queda, volume ou volume anti-sanduíche.
---

# Bot de volume

O valor de mercado permite programar e executar ordens automaticamente, em lote, na DEX escolhida. O tutorial de volume anti-sanduíche, o de venda rápida multithread e a entrada Raydium abrem todos a **mesma** página de valor de mercado; o que muda é a DEX padrão ou o modo explicado.

Este guia entra pela entrada “valor de mercado”, onde a DEX padrão é PumpFun AMM, e usa o modo “subida” como exemplo completo. Os detalhes de volume anti-sanduíche, queda multithread e entrada Raydium estão nos links no fim do texto.

## Demonstração em vídeo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Antes de começar

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. O endereço do token alvo. A moeda base (moeda de valor) já vem como SOL ao abrir a página.
3. As carteiras que vão executar as ordens, adicionadas em “lista de carteiras” > “Importar carteira”. Não envie a chave privada a ninguém nem deixe aparecer em conversa ou print.
4. As carteiras importadas precisam de SOL próprio para a taxa de serviço da plataforma, a tarifa de rede e a taxa de prioridade do Gas; nas compras, também é preciso ter a moeda base.
5. Taxas: o valor de mercado cobra **0.001 SOL** de taxa de serviço por transação de carteira, ou **0.0001 SOL** para membros; cada transação ainda paga tarifa de rede da Solana, taxa de prioridade do Gas, taxa da casa de negociação e slippage. A carteira conectada serve para validar o status de membro e mostrar saldos; quem assina as ordens de verdade são as carteiras importadas.
6. Com a operação rodando, a página precisa continuar aberta. Fechada a aba, não há servidor continuando a enviar ordens.

## Passo a passo

### 1. Abra a página e confirme a rede

Abra a página de valor de mercado: [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

A navegação à esquerda mostra “valor de mercado” e a barra à direita, “este módulo · valor de mercado”. O título da página é “Valor de mercado” e a DEX padrão é PumpFun AMM. O endereço antigo `https://sol.gtokentool.com/zh-CN/market/marketManagement` redireciona para cá.

Clique em **Connect** no canto superior direito e confirme a rede **Solana Mainnet**. As capturas deste guia são do estado vazio, sem carteira conectada.

No topo da página há as abas “valor de mercado”, “histórico de execução” e “tela cheia”. Abaixo vêm o “relatório de dados” (com a nota “dados atuais atualizados a cada 40 segundos”) e a “validação de saldo”.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Página de valor de mercado, com valor de mercado à esquerda e PumpFun AMM como DEX padrão"><figcaption><p>Entre pela entrada “valor de mercado”, conecte a carteira e confirme a rede Solana Mainnet</p></figcaption></figure>

### 2. Escolha o par e a DEX

Em “par de tokens” (01), clique em “escolher token alvo” e informe o token. A “moeda base (moeda de valor)” vem como SOL (na captura, o endereço aparece como So11...1112). Ao clicar, abre a janela “escolher moeda base” com a lista: SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Par de tokens: token alvo, SOL como moeda base e PumpFun AMM como DEX"><figcaption><p>Escolha o token alvo e a moeda base. Na entrada “valor de mercado”, a DEX padrão é PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Janela de escolha da moeda base"><figcaption><p>Escolha da moeda base: SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

Na entrada “valor de mercado”, “escolha de DEX” vem em PumpFun AMM. O menu suspenso tem 11 itens, nesta ordem: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe. Não existe item chamado Letsbonk/LetsBonk, nem Raydium Auto, RaydiumV2 ou RaydiumV3, e a página também não tem um controle separado de “tipo de pool”.

A descrição na página diz que o Raydium Auto escolhe sozinho entre AMM v4 / CPMM / CLMM; é o que o texto explica, mas o menu suspenso não tem o item “Raydium Auto”. O FAQ lembra: ao rodar vários tokens de uma vez, todos precisam usar o mesmo tipo de pool.

Abaixo do par aparece o aviso “leia antes de usar”: não configure slippage de compra alto demais nem compre rápido demais, pelo risco de ataque de bot sanduíche; se houver vários pools, escolha a DEX correspondente. A plataforma não se responsabiliza por perdas causadas por configuração ou escolha de pool inadequada. Vale o que a página informar.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Primeira metade do menu de DEX"><figcaption><p>Primeira metade do menu de DEX: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="Segunda metade do menu de DEX"><figcaption><p>Segunda metade do menu de DEX: PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Importe as carteiras

Em “lista de carteiras” (06), os botões são “Importar carteira”, “Atualizar carteiras”, “Excluir tudo” e “Vender tudo”, além de “Transferir” e “Coletar”. As colunas são: #, endereço, saldo em SOL, ações, compra e venda. O estado vazio avisa: “nenhuma carteira importada; clique em importar carteira para adicionar”. No rodapé aparecem quantas carteiras foram importadas e quantas estão marcadas.

“Vender tudo” serve para vender o token alvo que estiver nas carteiras marcadas. Este guia só explica para que serve o botão, sem executar “vender tudo”. Antes de cada uso, clique em “Atualizar carteiras” para ver os saldos mais recentes. Não cole chaves privadas em tutoriais nem em conversas.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Lista de carteiras vazia"><figcaption><p>Clique em “Importar carteira” para adicionar; sem importação, a lista fica vazia</p></figcaption></figure>

### 4. Conheça os quatro modos e configure o modo “subida” como exemplo

“Modo” (02) tem quatro opções: subida, queda, girar volume e volume anti-sanduíche. A entrada Raydium também usa esses quatro.

* **Subida:** o valor padrão é “fixo” 0.01 SOL, com opções “tudo”, “aleatório” e “percentual aleatório”. O intervalo de execução (segundos) vai de 0 a 1 por padrão, o slippage (%) é 10 e o GAS vem em “padrão” com 500000 (não é “rápido”). As configurações avançadas vêm desligadas: multithread, vários tokens ao mesmo tempo, limite máximo de compra, rodadas de volume e comprar e vender na hora. Não existe campo “preço-alvo”.
* **Queda:** o valor padrão é “fixo” 1000 (sem o sufixo SOL na captura). Intervalo, slippage e GAS são iguais aos do modo subida. As configurações avançadas vêm desligadas: multithread, vários tokens ao mesmo tempo e rodadas de volume. O passo a passo detalhado está em [Venda rápida multithread](market-cap-multi-threaded-rapid-market-dumping.md).
* **Girar volume:** chance de compra (%) 50 por padrão, chance de venda (%) 50, valor de compra (SOL) de 0.01 a 0.02, percentual de venda (%) de 40 a 60 e quantidade mínima para vender () igual a 1. Os parâmetros de execução são os mesmos. As configurações avançadas vêm desligadas: multithread, vários tokens ao mesmo tempo e rodadas de volume.
* **Volume anti-sanduíche:** as opções de valor são iguais às do modo subida, também com “fixo” 0.01 SOL por padrão. As configurações avançadas vêm desligadas: multithread, vários tokens ao mesmo tempo, token como taxa, flash loan e rodadas de volume. Detalhes em [Volume anti-sanduíche Pump.fun](pump.fun-market-cap-anti-pinch-brush-amount.md).

A descrição das configurações avançadas é: “os recursos opcionais ficam todos aqui, recolhidos por padrão; se não precisar, não mexa”.

Este guia usa o modo “subida”: confirme que o modo é “subida”, revise valor, intervalo, slippage e GAS e, se precisar, abra as configurações avançadas.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Modo subida: valor padrão, parâmetros de execução e configurações avançadas"><figcaption><p>Modo “subida”: fixo 0.01 SOL por padrão, intervalo de 0 a 1 segundo, slippage de 10% e GAS padrão de 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Parâmetros padrão do modo queda"><figcaption><p>Visão geral do modo queda. O passo a passo completo está em venda rápida multithread</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="Parâmetros padrão do modo girar volume"><figcaption><p>Visão geral do modo girar volume: chances de compra e venda, faixa de valor de compra e percentual de venda</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Parâmetros padrão do modo volume anti-sanduíche"><figcaption><p>Visão geral do volume anti-sanduíche. O passo a passo completo está no tutorial de volume anti-sanduíche</p></figcaption></figure>

### 5. Clique em “Iniciar” e acompanhe o log

No “log de execução” (07), os botões são “Iniciar” e “Parar”. Sem token escolhido, o “preço atual” pode aparecer como $ NaN. Há também “Limpar log” e “Consultar pool de liquidez” (este guia só cita os nomes, sem clicar). À direita aparece “taxa: 0.001 SOL”.

Depois de clicar em “Iniciar”, mantenha a página aberta e clique em “Parar” quando quiser encerrar. O resultado vai aparecendo no log. Este guia não tem captura de resultado.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Log de execução: iniciar, parar, taxa de 0.001 SOL"><figcaption><p>Clique em “Iniciar”. A taxa é de 0.001 SOL. Sem token escolhido, o preço atual pode aparecer como $ NaN</p></figcaption></figure>

## Resultado e cuidados

* A entrada “valor de mercado”, a entrada Raydium, o volume anti-sanduíche e o tutorial de queda usam a mesma página de valor de mercado.
* Cada transação de carteira custa 0.001 SOL de taxa de serviço, ou 0.0001 SOL para membros, além de tarifa de rede, taxa de prioridade do Gas, taxa da casa de negociação e slippage.
* Não configure slippage de compra alto demais nem compre rápido demais, pelo risco de ataque de bot sanduíche. Se o token tiver vários pools, escolha a DEX correspondente.
* Com a operação rodando, a página precisa continuar aberta. Fechada a aba, não há servidor continuando a enviar ordens.
* Cada operação sai de uma carteira importada, é uma transação on-chain real e fica registrada publicamente.
* O formulário e a ajuda da página atual não falam em Token2022, Ultra, GMGN, RPC nem slippage inteligente; este guia não repete essas expressões dos tutoriais antigos.

## Perguntas frequentes

### Q: É obrigatório conectar a carteira? Dá para só importar as chaves privadas?

**A:** A carteira conectada valida o status de membro e mostra saldos; quem assina as ordens de verdade são as carteiras importadas. Elas continuam precisando de SOL próprio para tarifa de rede e taxa de prioridade e, nas compras, da moeda base. Não envie a chave privada a ninguém.

### Q: Quanto custa mais ou menos uma rodada?

**A:** O valor de mercado cobra 0.001 SOL de taxa de serviço por transação de carteira, ou 0.0001 SOL para membros, mais tarifa de rede, taxa de prioridade, taxa da casa de negociação e slippage. Vale o “taxa: 0.001 SOL” da página e a descrição de “custo e envio”.

### Q: Por que não existe Raydium Auto no menu suspenso?

**A:** A descrição da página diz que o Raydium Auto escolhe sozinho entre AMM v4 / CPMM / CLMM, mas o menu de “escolha de DEX” não tem o item “Raydium Auto”. Escolha pelo rótulo, por exemplo Raydium AMM, Raydium CPMM ou Raydium CLMM.

### Q: O que acontece se eu atualizar ou fechar a página?

**A:** O ciclo roda dentro da página atual: sair da página para. Parâmetros e histórico podem ficar salvos localmente, mas com a aba fechada não há servidor continuando a enviar ordens. Mantenha a aba aberta durante toda a tarefa.

### Q: Essas transações ficam públicas na rede?

**A:** Sim. Cada uma é uma troca on-chain real, com custo real e registro público.

### Q: Como uso o volume anti-sanduíche, a queda, o Bonk e a entrada Raydium?

**A:** Tudo fica na mesma página de valor de mercado. Veja [Volume anti-sanduíche Pump.fun](pump.fun-market-cap-anti-pinch-brush-amount.md), [Venda rápida multithread](market-cap-multi-threaded-rapid-market-dumping.md) e [Bot de volume Raydium](raydium-volume-bot.md). Bonk é um item da “escolha de DEX”, sem página própria.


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
