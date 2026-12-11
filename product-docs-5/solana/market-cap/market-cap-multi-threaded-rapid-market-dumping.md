---
description: O modo “queda” da página de valor de mercado e o multithread das configurações avançadas.
---

# Venda rápida multithread

“Queda” é um modo de execução da página de valor de mercado; “multithread” é uma opção das “configurações avançadas” desse modo. Não são ferramentas separadas. Para escolher o par, importar as carteiras e acompanhar o log, veja o [Bot de volume](jup-volume-bot.md). Também dá para entrar pela [entrada Raydium](raydium-volume-bot.md) e depois marcar “queda”.

## Antes de começar

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Escolha antes, no tutorial principal, o token alvo, a moeda base e a DEX, e importe as carteiras. Vender é uma operação de saída: a carteira precisa ter o token alvo suficiente e SOL para as taxas.
3. As taxas são iguais às dos outros modos: **0.001 SOL** de taxa de serviço por transação de carteira, ou **0.0001 SOL** para membros, além de tarifa de rede, taxa de prioridade do Gas, taxa da casa de negociação e slippage.
4. Com a operação rodando, a página precisa continuar aberta.
5. O “Vender tudo” da “lista de carteiras” é outro botão, que vende o token alvo das carteiras marcadas. Este guia trata do modo “queda” e não executa “vender tudo”.

## Passo a passo

### 1. Abra o valor de mercado e escolha token e carteiras

Abra [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) ou use a [entrada Raydium](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0). Clique em **Connect** no canto superior direito e confirme a rede **Solana Mainnet**. As capturas deste guia são do estado vazio, sem carteira conectada.

Em “par de tokens” escolha o token alvo e a moeda base, em “escolha de DEX” selecione o pool certo e em “lista de carteiras” clique em “Importar carteira”. O passo a passo completo está no [Bot de volume](jup-volume-bot.md).

### 2. Marque “queda” e defina o valor

Em “modo”, marque “queda”. O valor padrão é “fixo” 1000, sem o sufixo SOL na captura; você também pode usar “tudo”, “aleatório” ou “percentual aleatório”. Preencha conforme a quantidade que quer vender e não trate o 1000 como um valor padrão válido para qualquer token.

Aqui não existe campo “preço-alvo”, nem RaydiumV2, RaydiumV3 ou um controle separado de “tipo de pool”.

O intervalo de execução (segundos) vai de 0 a 1 por padrão, o slippage (%) é 10 e o GAS vem em “padrão” com 500000. As configurações avançadas vêm desligadas: multithread, vários tokens ao mesmo tempo e rodadas de volume. A descrição das configurações avançadas é: “os recursos opcionais ficam todos aqui, recolhidos por padrão; se não precisar, não mexa”.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Parâmetros padrão do modo queda, com multithread desligado"><figcaption><p>Marque “queda”. O valor fixo padrão é 1000 e o multithread vem desligado</p></figcaption></figure>

### 3. Precisa de várias ordens ao mesmo tempo? Ative “multithread”

Ao ativar “multithread”, as configurações avançadas mostram “1 item ativado”. Aparecem “multithread (várias transações ao mesmo tempo)”, com padrão 4, e “intervalo de execução da tarefa (segundos)”, com padrão de 3 a 4. A descrição da página explica: com multithread, vários workers pegam carteiras aleatórias e executam cada um no seu intervalo aleatório.

Se você não precisa disparar várias ordens ao mesmo tempo, deixe o “multithread” desligado.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Modo queda com multithread ativado, padrão 4 e intervalo de 3 a 4 segundos"><figcaption><p>Com “multithread” ativado aparece “1 item ativado”, 4 transações simultâneas por padrão e intervalo de 3 a 4 segundos</p></figcaption></figure>

### 4. Clique em “Iniciar” e mantenha a página aberta

No “log de execução”, clique em “Iniciar” e, para encerrar, em “Parar”. Sem token escolhido, o “preço atual” pode aparecer como $ NaN. À direita aparece “taxa: 0.001 SOL”. Com a operação rodando, mantenha a página aberta. Este guia não tem captura de resultado.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Log de execução: iniciar, parar, taxa de 0.001 SOL"><figcaption><p>Clique em “Iniciar”. A taxa é de 0.001 SOL</p></figcaption></figure>

## Resultado e cuidados

* “Queda” e “multithread” ficam na mesma página de valor de mercado, não são ferramentas separadas.
* O modo queda atual não tem campo “preço-alvo”, nem RaydiumV2, RaydiumV3 ou um controle separado de “tipo de pool”.
* Cada transação de carteira custa 0.001 SOL de taxa de serviço, ou 0.0001 SOL para membros, além de tarifa de rede, taxa de prioridade do Gas, taxa da casa de negociação e slippage.
* Com a operação rodando, a página precisa continuar aberta. Fechada a aba, não há servidor continuando a enviar ordens.
* Cada operação é uma transação on-chain de verdade. Antes de começar, confira a quantidade a vender, o slippage e o saldo das carteiras.

## Perguntas frequentes

### Q: Qual é a unidade do valor padrão 1000 no modo queda?

**A:** Hoje o padrão é “fixo” 1000 e o campo não tem sufixo SOL na captura. Preencha a quantidade que você quer vender e não trate 1000 como valor padrão para qualquer token. Também dá para usar “tudo”, “aleatório” ou “percentual aleatório”.

### Q: Qual é o padrão do multithread?

**A:** Com “multithread” ativado, o padrão é 4 em “multithread (várias transações ao mesmo tempo)” e de 3 a 4 segundos em “intervalo de execução da tarefa (segundos)”. Se não precisa de várias ordens simultâneas, basta deixar desligado.

### Q: “Vender tudo” e “queda” são a mesma coisa?

**A:** Não. “Vender tudo” é um botão da “lista de carteiras”, que vende o token alvo das carteiras marcadas. “Queda” é um modo de execução em “modo”, com valor, intervalo e multithread opcional.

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
