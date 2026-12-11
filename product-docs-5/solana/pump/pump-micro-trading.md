---
description: Use carteiras importadas para enviar ordens de compra pequenas e contínuas em um token da pump.fun, controlando faixa de valor, ordem e intervalo.
---

# Micro volume Pump

O «micro volume» usa as carteiras importadas para enviar compras pequenas repetidas no token escolhido. Você define a faixa de valor por compra, o intervalo, a ordem das carteiras e se quer limitar o número de rodadas. Aparecer na home da Pump depende das regras da plataforma — a ferramenta não garante exposição. Mantenha a página aberta durante a execução.

## Tutorial em vídeo

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Preparação

1. Uma carteira Solana ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), na rede **Solana Mainnet**.
2. O endereço do token, que ainda precisa ser negociável na plataforma escolhida (a plataforma padrão da página é **Pump**; na lista também aparecem Raydium, PumpSwap, BonkFun e outras opções).
3. As carteiras importadas que vão fazer o volume, cada uma com saldo para a compra e a taxa de rede, e pagando a taxa de serviço por ordem.
4. **Custos (valem os que a página mostrar no momento)**: **0.001 SOL por ordem**, descontado junto com a compra e pago pela carteira que executa.

## Passo a passo

### 1. Abra a página de micro volume

Acesse: [https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

O título da página é «Micro volume». Clique em **Connect** para conectar a carteira.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Página inteira de micro volume, sem carteira conectada"><figcaption><p>Tela completa sem conexão: token do volume, lista de carteiras, configurações do volume e log de execução vazio</p></figcaption></figure>

### 2. Escolha o token e a plataforma

Em «01 Token do volume», preencha o token conforme «selecione ou informe o endereço do token» e confirme a plataforma (a captura mostra **Pump**). A lista inclui Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora, Orca e outros. Se o token já saiu da curva de bonding, a página pode não continuar; nesse caso escolha a plataforma onde ele está de fato.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="Campo do token do volume e plataforma"><figcaption><p>Preencha o endereço do token e confirme a plataforma (exemplo: Pump)</p></figcaption></figure>

### 3. Importe as carteiras do volume

Em «02 Lista de carteiras», clique em «Importar carteiras». O estado vazio avisa: nenhuma carteira importada; clique em «Importar carteiras» para adicionar. A tabela tem as colunas #, endereço, saldo de SOL, número de ordens e ação. A área de totais mostra o número de endereços, o saldo de SOL e o saldo de GTOKENTOOL.

{% hint style="warning" %}
Não cole chaves privadas em conversas. Depois de importar, use atualizar para conferir o saldo; carteiras com saldo abaixo do valor da ordem mais a reserva de custos podem ser puladas.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Lista de carteiras do micro volume vazia"><figcaption><p>Importe as carteiras que farão o volume; sem importação, a lista fica vazia</p></figcaption></figure>

### 4. Defina os parâmetros do volume

Em «03 Configurações do volume», ajuste (com a tarefa ainda parada):

* **Valor por compra**: aceita faixa (o exemplo padrão da página fica em torno de 0.01 a 0.02); com os dois valores iguais, o valor é fixo. Há a chave «aleatório».
* **Intervalo de execução (segundos)**
* **Ordem das carteiras**: «sequencial» ou «aleatória»
* **Taxa de prioridade (Gas)**: «padrão», «rápido» etc.
* **Rodadas do volume**: desligado, roda até você parar; ligado, para sozinho depois do número definido

Sem conexão, o botão é **Connect**; conectado e com as carteiras marcadas, inicie pelo botão da página. A taxa aparece como **0.001 SOL por ordem**. Para mudar parâmetros, pare e comece de novo.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="Configurações do volume e custos"><figcaption><p>Defina valor por compra, intervalo, ordem das carteiras, Gas e rodadas; a taxa é de 0.001 SOL por ordem</p></figcaption></figure>

### 5. Acompanhe o log de execução

O «Log de execução» fica em 0 enquanto não roda. A tabela vazia explica: cada execução aparece aqui com carteira, horário e hash da transação. Este tutorial mostra apenas o log vazio, sem capturar hashes reais.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Log de execução vazio"><figcaption><p>O log fica vazio antes de começar; depois mostra horário, carteira e hash de cada ordem</p></figcaption></figure>

## Resultado e cuidados

* Cada ordem é uma negociação real on-chain; fechar ou atualizar a página interrompe o ciclo.
* A página avisa que ordens a partir de cerca de 0.01 SOL têm mais chance de aparecer na home da Pump, e que isso não é garantido.
* Uma ordem que falha normalmente afeta só ela mesma; o ciclo continua depois do intervalo. Carteiras sem saldo suficiente podem ser puladas.
* O dinheiro dessas carteiras é seu: on-chain, elas ainda podem ser agrupadas por análise.

## Perguntas frequentes

### Q: O micro volume garante aparecer na home da Pump?

**A:** Não. A ordenação da home é controlada pela Pump. Compras pequenas repetidas só aumentam a atividade pública de negociação — não são garantia de resultado.

### Q: Quanto custa cada ordem de verdade?

**A:** 0.001 SOL de taxa de serviço por ordem, mais taxa de rede e de prioridade; o SOL usado na compra vira tokens na carteira, então o que se gasta de fato são as taxas e o slippage.

### Q: E se o saldo da carteira não for suficiente?

**A:** O guia da página diz: abaixo do valor da ordem mais a reserva de custos, a carteira é pulada e a próxima segue, sem interromper a rodada.

### Q: A chave privada é enviada para algum servidor?

**A:** Segundo a página, as carteiras importadas são decodificadas e assinadas localmente no navegador, e só a transação assinada vai on-chain. Faça backup por conta própria e não envie chaves privadas para ninguém.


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
