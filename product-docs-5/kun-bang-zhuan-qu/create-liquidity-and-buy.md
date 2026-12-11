---
description: "Criar o pool de liquidez V2 do PancakeSwap e fazer a primeira compra com várias carteiras no mesmo empacotamento: pool e compras caem no mesmo bloco."
---

# Criar pool e comprar na mesma hora (só BNB)

Um token recém-emitido não tem preço porque ainda não existe par — o preço só existe dentro do pool de liquidez. O **criar pool e comprar na mesma hora** monta “criar o pool V2” e “primeira compra de várias carteiras” como um lote de transações: a criação do pool e as compras de cada carteira caem no mesmo bloco sempre que possível, encurtando a janela em que um robô entra na frente.

O processo **não precisa de carteira do navegador**: a criação do pool e a taxa da plataforma saem da chave privada da carteira criadora que você informar, e as carteiras de compra entram por chave privada importada ou gerada — a chave só assina localmente.

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira na BSC ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. A chave privada da carteira criadora: ela cria o pool, paga a taxa da plataforma e o Gas.
4. Os endereços e as quantidades de TokenA (moeda de referência) e TokenB (token do projeto) que vão entrar no pool.
5. A chave privada das carteiras que participam da primeira compra e o valor de compra de cada uma.
6. Taxa de serviço de 0,005 BNB por endereço, paga pela carteira criadora; cada carteira de compra reserva mais uns 0,001 BNB de Gas.

## Passo a passo

### 1. Abra a página e confirme a rede

Abra [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56) e confirme se a rede no canto superior direito é a **BNB Chain**.

A página não precisa de carteira conectada; a carteira que cria o pool entra pela chave privada do passo 2.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Criar pool e comprar na mesma hora: pool e primeiras compras no mesmo bloco</p></figcaption></figure>

### 2. Informe a chave privada da carteira criadora

Preencha a chave privada em “Chave privada da carteira que cria a liquidez” (64 caracteres hexadecimais, com ou sem 0x).

Abaixo aparecem o **endereço da carteira** e o **saldo de BNB** correspondentes. A criação do pool, a taxa da plataforma e o Gas da compra da própria carteira criadora saem desse saldo, então ele precisa dar conta.

{% hint style="danger" %}
Use uma carteira nova, só para criar o pool — nunca uma carteira em que você guarda ativos. A chave privada só assina localmente: não é enviada nem gravada em disco.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>Informe a chave privada e a página mostra o endereço e o saldo de BNB</p></figcaption></figure>

### 3. Preencha os parâmetros da liquidez

* **TokenA**: a moeda de referência, WBNB por padrão; dá para escolher uma moeda comum na lista ou colar o endereço do contrato ERC-20.
* **Quantidade de TokenA**: quanto da moeda de referência entra no pool.
* **Endereço do TokenB**: o endereço do contrato do token que você emitiu.
* **Quantidade de TokenB**: quanto do token do projeto entra no pool.

As duas quantidades definem o preço de abertura: `quantidade de TokenA ÷ quantidade de TokenB` é o preço inicial. Depois de preencher, a página mostra o símbolo, os decimais e o saldo da carteira.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>Informe os endereços e as quantidades de TokenA / TokenB</p></figcaption></figure>

### 4. Configure o interruptor de negociação (opcional)

Se o contrato do TokenB tiver um método sem parâmetros do tipo “abrir negociação” (por exemplo, `openTrading`), marque “Interruptor de negociação” e informe o nome do método. Ele é chamado logo depois da criação do pool, para você não precisar abrir a negociação na mão.

Se não tiver certeza de que o TokenB tem esse método, deixe desmarcado.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>Interruptor de negociação: chama o método sem parâmetros do TokenB depois de criar o pool</p></figcaption></figure>

### 5. Importe ou gere as carteiras de compra

Em “Parâmetros de compra · Caixa de ferramentas”, clique em “Gerar carteiras” ou “Importar carteiras”:

* O valor de compra de cada carteira vai direto na coluna “Valor de compra” da tabela, e toda linha precisa estar preenchida;
* Se o valor for igual, use “Valor de compra unificado” + “Aplicar a todas”;
* Cada carteira reserva cerca de 0,001 BNB de Gas;
* A taxa da plataforma e o custo da criação do pool saem da carteira criadora informada acima; as carteiras da tabela pagam só a própria compra e o próprio Gas.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>Gere 3 carteiras de compra e preencha o valor de cada linha</p></figcaption></figure>

### 6. Clique em “Confirmar”

Confira o “Total de taxa de serviço” (0,005 BNB por endereço) e a soma das compras e clique em “Confirmar”.

A página simula o lote inteiro antes: se qualquer transação não passar, ela para ali e você não gasta nada. Passando a simulação, o lote é assinado localmente e enviado:

1. taxa da plataforma;
2. aprovação do TokenB (se necessário);
3. criação do pool de liquidez V2;
4. primeira compra de cada carteira.

Quando dá certo, “Status” mostra **On-chain** e a lista abaixo traz cada transação do lote (com 3 carteiras, 6 transações); o hash abre no explorador de blocos.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Pool e compras concluídos: taxa, criação do pool e compras no mesmo bloco</p></figcaption></figure>

## Resultado e cuidados

* A criação do pool e as primeiras compras caem no mesmo bloco sempre que possível, o que dá uma posição de entrada mais cedo. Isso reduz a janela de tempo, não garante comprar no preço mais baixo.
* A taxa de serviço é de 0,005 BNB por endereço, paga pela carteira criadora; cada carteira de compra ainda precisa do seu Gas.
* Antes de criar o pool, o lote inteiro é simulado; se algo não passar, o processo para e nada é cobrado. Só depois da simulação ele é enviado.
* A chave privada só assina localmente e não vai para servidor. Use carteiras novas e troque depois de terminar.
* A página atende mainnet e testnet da BNB Chain, mas a testnet não tem o serviço real de empacotamento no mesmo bloco; para emitir de verdade, use a mainnet.

## Perguntas frequentes

### P: Por que o criar pool e comprar na mesma hora falha?

**R:** Normalmente porque o BNB da carteira criadora não cobre a taxa da plataforma, a criação do pool e o Gas, ou porque alguma carteira de compra está sem BNB. A página indica qual transação não passou, e a fase de simulação não custa nada.

### P: Como a taxa de serviço é calculada?

**R:** A taxa da plataforma é de 0,005 BNB por endereço, paga pela carteira criadora; o Gas da criação do pool e o de cada carteira de compra são à parte. O limite é de 46 carteiras.

### P: Existe uma proporção obrigatória entre as quantidades do pool?

**R:** Não há exigência. `Quantidade de TokenA ÷ quantidade de TokenB` é o preço inicial; defina conforme o seu modelo econômico e o preço de abertura esperado.

### P: O interruptor de negociação é obrigatório?

**R:** Só se o contrato do TokenB tiver um método sem parâmetros para abrir a negociação. Se não tiver, deixe em branco — isso não afeta a criação do pool nem as compras.

### P: A página funciona na testnet?

**R:** A página atende mainnet e testnet da BNB Chain, mas para emitir de verdade use a mainnet; a testnet não tem o serviço real de empacotamento no mesmo bloco, e o comportamento pode ser diferente.

### P: A chave privada fica segura?

**R:** A chave só assina localmente e não é enviada a servidor. Use carteiras novas, feitas só para isso, e troque depois de criar o pool.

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
