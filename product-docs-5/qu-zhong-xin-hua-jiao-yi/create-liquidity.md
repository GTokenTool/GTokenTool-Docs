---
description: Como adicionar ou remover liquidez V2 pelo GTokenTool; se o pool não existir, ele é criado na proporção depositada.
---

# Adicionar / remover liquidez V2

A ferramenta de pool V2 do GTokenTool reúne “criar pool” e “retirar pool” na mesma página: você informa o endereço do token da plataforma, a página lê sozinha a moeda de base e a rota, e basta preencher as quantidades dos dois lados para entrar no pool. Depois, dá para sacar o LP na mesma tela. Se o pool ainda não existir, a entrada cria o par na proporção que você depositar.

## Tutorial em vídeo

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Antes de começar

1. Uma carteira EVM ([tutorial de instalação da MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), com a moeda nativa para pagar a taxa da plataforma e o Gas.
2. O endereço do contrato do token que você já emitiu.
3. A moeda de base: prefira tokens padrão sem imposto, como USDT, USDC e WBNB.
4. As quantidades dos dois lados. O pool V2 se precifica pela proporção, então na primeira entrada a proporção entre as duas moedas é o preço inicial.
5. A taxa da plataforma (vale o que aparece na página): na BSC, 0,01 BNB para entrar no pool; a retirada não tem taxa de plataforma, só o Gas.

{% hint style="warning" %}
Token com imposto de transferência, callback, dividendos ou limite de posição por endereço pode fazer a entrada no pool, o reembolso ou o processamento de dividendos falhar. Não escolha esse tipo de token como moeda de base; se o próprio token da plataforma tiver mecânica, faça primeiro um teste com valor pequeno.
{% endhint %}

## Passo a passo

### 1. Abra a página e conecte a carteira

Abra: [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56)

Conecte a carteira no canto superior direito e confirme se a rede é a mesma em que você vai entrar no pool. No topo da página há duas abas: “Adicionar liquidez” e “Remover liquidez”.

### 2. Informe o endereço do token e leia a moeda de base / rota

Cole o endereço do seu token ERC-20 em “Endereço do token” e clique em `Ler moeda de base / rota`.

* Se o token padrão criado pela plataforma tiver a moeda de base registrada, ela e a rota aparecem preenchidas automaticamente.
* Se não houver moeda de base registrada, a página pede para você escolher a moeda de base e a rota.
* Se o par já existir, o endereço do par aparece na hora; se não existir, ele é criado na proporção informada na hora de entrar no pool.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>Adicionar liquidez V2: endereço do token, rota, quantidades dos dois lados e taxa da plataforma</p></figcaption></figure>

### 3. Escolha a moeda de base, informe as quantidades e o slippage

* **Endereço da moeda de base**: escolha uma moeda comum na lista ou cole o endereço do contrato ERC-20.
* **Quantidade do token / quantidade da moeda de base**: informe quanto vai depositar de cada lado. Se o pool já existir, mudar um lado calcula o outro pela proporção das reservas on-chain.
* **Slippage (%)**: em branco ou 0 significa sem quantidade mínima; na prática, 1 já resolve.

A página mostra o preço atual e a estimativa de LP que você vai receber.

### 4. Aprove e adicione a liquidez

Na primeira vez que você entra no pool com um ERC-20, é preciso aprovar antes; o lado da moeda nativa não precisa de aprovação, ele é pago junto com a transação de entrada. Depois de aprovar, clique em `Adicionar liquidez` e confirme a transação na carteira. Com o pool criado, os tokens LP caem na sua carteira.

### 5. Remover a liquidez (opcional)

Vá para a aba “Remover liquidez”:

1. Informe o endereço do LP (o par) e clique em `Ler pool`. A página mostra as duas moedas, o seu saldo de LP e quanto você recebe conforme a sua fatia.
2. Informe a quantidade de LP a retirar; clique em `Tudo` para sacar 100%.
3. Na primeira retirada é preciso aprovar o token LP e depois clicar em `Remover liquidez` e confirmar na carteira.

O lado da moeda nativa é convertido pela rota e volta como BNB para você.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>Remover liquidez V2: leia o LP e receba os dois ativos na proporção atual</p></figcaption></figure>

## Resultado e cuidados

* Com o pool criado, você recebe os tokens LP, que representam a sua fatia no pool; ao retirar, eles são queimados e você recebe as duas moedas na proporção do momento.
* Se o pool não existir, a entrada cria o par: a proporção do primeiro depósito define o preço inicial, então confira mais uma vez antes de enviar.
* Na BSC, a taxa de plataforma para entrar no pool é de 0,01 BNB; nas outras redes vale o que a página mostra, e a retirada não tem taxa de plataforma.
* O que você recebe ao retirar varia com o preço e com as taxas acumuladas no pool; o valor em si fica mais ou menos o mesmo, mas pode haver perda impermanente.
* Cada passo custa Gas. Com token que cobra imposto ou distribui dividendos, confirme antes que a moeda de base é padrão, para não ver a entrada no pool falhar nem dividendos estranhos.

## Perguntas frequentes

### P: Quanto preciso ter das duas moedas para entrar no pool?

**R:** Se o pool já existe, as duas quantidades se ajustam à proporção das reservas on-chain; se é um pool novo, vale a proporção que você informar. A página mostra a quantidade esperada, basta seguir o cálculo dela.

### P: Dá para retirar logo depois de entrar?

**R:** Dá. A retirada não tem taxa de plataforma, só Gas. Você recebe as duas moedas na proporção atual, e as quantidades podem ser diferentes das que depositou.

### P: Por que a moeda de base recomendada é USDT, USDC ou WBNB?

**R:** Porque são tokens padrão sem imposto, o que deixa a entrada no pool e as trocas seguintes mais estáveis. Token com imposto de transferência, callback ou limite por endereço pode fazer a entrada, o reembolso ou o processamento de dividendos falhar.

### P: O token passa a ter preço automaticamente depois de entrar no pool?

**R:** Sim. O pool V2 se precifica pela proporção das reservas das duas moedas, e a proporção da primeira entrada é o preço de abertura. Quanto mais fundo o pool, menor o slippage.

### P: Taxa da plataforma e Gas são a mesma coisa?

**R:** Não. A taxa da plataforma é o serviço do GTokenTool para entrar no pool; o Gas é a tarifa da rede para empacotar a transação. Você precisa ter as duas coisas.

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

