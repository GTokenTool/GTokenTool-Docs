# Como alugar energia na Tron

A ferramenta de aluguel de energia da GTokenTool compra energia da rede Tron por hora: escolha a quantidade e a duração, pague com a carteira e a energia é delegada ao endereço pagador, chegando em cerca de **6 segundos**. Uma transferência TRC-20 consome perto de 32.000 de energia, e alugar costuma sair mais barato do que queimar TRX direto.

O pedido mínimo é de **65.000** e o máximo, **2.000.000.000** de energia; as durações são 15 minutos, 1 hora, 3 horas e 1 dia. O preço segue o mercado, com teto de **100 sun por energia** — quando a cotação passa disso, o pedido é interrompido.

## Antes de começar

1. TronLink ou qualquer carteira de navegador que injete o objeto da rede Tron.
2. TRX suficiente na carteira para o aluguel e as taxas de rede; a energia é delegada ao endereço que paga.
3. Saiba quanta energia precisa: uma transferência TRC-20 comum consome cerca de 32.000, e o mínimo por pedido é 65.000.
4. Rede em «Mainnet».

## Passo a passo

### 1. Abra a página de aluguel de energia

Abra: [https://tron.gtokentool.com/energy](https://tron.gtokentool.com/energy)

A página mostra o preço atual da energia no mercado, os pedidos mínimo e máximo e as durações disponíveis.

<figure><img src="../.gitbook/assets/en-tron2-energy-form.png" alt="Pedido de aluguel de energia"><figcaption><p>Informe a quantidade e a duração</p></figcaption></figure>

### 2. Conecte a carteira

Clique em «Conectar carteira» no canto superior direito e autorize a TronLink. A energia é delegada ao endereço que paga; o «Destino do pagamento» exibido na página é o endereço de recebimento do mercado e você não precisa preencher nada.

### 3. Informe a quantidade

Em «Quantidade», digite a energia desejada, entre 65.000 e 2.000.000.000 por pedido. Os atalhos somam rapidamente 65.000, 100.000 ou 1.000.000 de energia.

### 4. Escolha a duração

As opções são 15 minutos, 1 hora, 3 horas e 1 dia. Períodos mais longos custam só um pouco mais, então escolha conforme o uso real.

### 5. Confira a cotação

Depois de preencher, o lado direito mostra os dados do pedido, o valor a pagar e a estimativa de «transferências possíveis». A cotação é uma estimativa com preço fixo; o valor final segue o mercado no momento do pedido, protegido pelo teto de 100 sun por energia.

Exemplo: alugar 100.000 de energia por 1 hora sai por cerca de **8.75 TRX**, o suficiente para umas 3 transferências TRC-20 comuns.

<figure><img src="../.gitbook/assets/en-tron2-energy-quote.png" alt="Cotação da energia"><figcaption><p>Dados do pedido, valor a pagar e estimativa de transferências</p></figcaption></figure>

### 6. Pague e confirme a entrega

Clique em «Pagar agora» e confirme a transação na carteira. Normalmente a energia chega em cerca de 6 segundos, e a página consulta por até 90 segundos; quando chega, você já pode seguir enviando transações.

{% hint style="info" %}
A energia é um direito de uso comprado por um período fixo e expira no fim dele. Não é preciso fazer staking de TRX nem esperar desbloqueio.
{% endhint %}

## Resultado e cuidados

* A energia é comprada a preço de mercado, com mínimo de 65.000 por pedido e teto de 100 sun por energia.
* O pedido só é criado quando há cotação para fechar; execução parcial não é aceita, e aluguel que não fecha não cobra nada.
* A energia é delegada ao endereço que paga e costuma chegar em cerca de 6 segundos.
* Transferências TRC-20 consomem energia, e a banda cobre apenas o tamanho da transação; ainda assim, deixe um pouco de TRX na carteira.
* A energia expira no fim do período; para continuar usando, faça um novo pedido.

## Dúvidas frequentes

### P: Se o aluguel falhar, sou cobrado?

**R:** Não. O pedido só é criado quando há como fechar, execução parcial não é aceita e aluguel sem negócio não gera custo.

### P: Preciso fazer staking de TRX para alugar energia?

**R:** Não. Você compra a energia por um período fixo, que expira no fim — sem staking e sem espera de desbloqueio.

### P: Por que o mínimo é 65.000?

**R:** O mercado recusa pedidos de 64.000 ou menos, então a ferramenta começa em 65.000 para não enviar um pedido fadado a falhar.

### P: Quanto tempo leva para chegar?

**R:** Normalmente uns 6 segundos. A página consulta por até 90 segundos e avisa assim que a energia chega.

### P: Preciso de energia ou de banda?

**R:** Transferências TRC-20 consomem energia, e a banda cobre apenas o tamanho da transação. Se faltar qualquer uma das duas, a transação falha, então deixe um pouco de TRX na carteira.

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
