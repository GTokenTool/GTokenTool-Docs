---
description: Criar uma pool de liquidez para tokens da TON na STON.fi e definir o preço inicial.
---

# Como criar liquidez na TON

A ferramenta de criação de liquidez abre um par entre TON e um Jetton na STON.fi: escolha o token, informe as quantidades dos dois lados — a proporção do primeiro depósito define o preço inicial — confirme e assine na carteira para criar a pool e receber os LPs. Ideal para a primeira abertura de preço depois da emissão.

A taxa da plataforma é de **2 TON por operação de carteira**, com o Gas da rede à parte. Dá para conectar a carteira ou importar chave privada / frase de recuperação e assinar localmente.

## Antes de começar

1. Uma carteira Tonkeeper ([como instalar a Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), ou a chave privada / frase de recuperação que vai importar.
2. TON suficiente na carteira e os Jettons do par, com o valor dos dois lados calculado pelo preço de abertura que você planeja.
3. O endereço do contrato principal do Jetton de destino.
4. Taxa da plataforma de 2 TON por operação de carteira, mais o Gas da rede; ao importar várias carteiras, a cobrança é por carteira.

## Passo a passo

### 1. Abra a página de criação de liquidez

Abra: [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="Criação de liquidez"><figcaption><p>Página de criação de liquidez</p></figcaption></figure>

### 2. Prepare a carteira

* **Carteira conectada:** use direto a carteira conectada no canto superior direito, sem informar chave privada;
* **Chave privada / frase de recuperação:** importe na área da carteira; a chave serve só para assinar localmente e não é enviada.

Depois de importar, a página mostra o endereço da carteira e o saldo de TON.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="Preparação da carteira"><figcaption><p>Conecte a carteira ou importe chave privada / frase de recuperação abaixo</p></figcaption></figure>

### 3. Escolha a DEX

Em «Escolha da DEX», confirme **STON.fi**. Hoje só a STON.fi é suportada; outras DEX estão em integração.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="Escolha da DEX"><figcaption><p>Em destaque: escolha a STON.fi</p></figcaption></figure>

### 4. Configure o Token A e o Token B

* **Token A:** por padrão é o TON nativo; informe quanto TON entra na pool;
* **Token B:** busque ou cole o endereço do contrato principal do Jetton e informe quanto token entra na pool;
* a página calcula o **preço inicial estimado** e os **LPs estimados** a partir das duas quantidades.

A proporção do primeiro depósito é o preço inicial da pool. Depositando 100 TON e 10.000 tokens, por exemplo, o preço inicial fica em 1 TON = 100 tokens.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Configuração do Token A/B"><figcaption><p>Em destaque: escolha o Token B e preencha as duas quantidades</p></figcaption></figure>

### 5. Confira slippage e taxas

* **Slippage (%):** 1% por padrão; os LPs estimados são reduzidos nessa proporção e esse passa a ser o mínimo de LP recebido;
* **Taxa de serviço:** 2 TON por operação de carteira, mais o Gas da rede;
* confirme que há saldo de TON e do Jetton na carteira.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="Slippage e taxas"><figcaption><p>Em destaque: slippage; abaixo, a explicação da taxa de serviço</p></figcaption></figure>

### 6. Crie a liquidez

Clique em «Criar liquidez» e confirme a transação na carteira. Depois da inclusão on-chain, a pool aparece na STON.fi e os LPs entram na sua carteira.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="Botão de criação de liquidez"><figcaption><p>Em destaque: criar liquidez; o botão libera após conectar e preencher</p></figcaption></figure>

## Resultado e cuidados

* A criação deu certo quando, após a confirmação na carteira, a página mostra os dados da pool e a quantidade de LP; dá para conferir na STON.fi ou no explorador da TON.
* O preço inicial vem da proporção do primeiro depósito; depois da criação, a proporção muda com adições, remoções e negociações, mas o preço não é editado diretamente.
* A taxa é de 2 TON por operação de carteira, mais o Gas; com várias carteiras importadas, a cobrança é por carteira.
* Antes de criar, confirme o endereço do contrato e as quantidades: os ativos da pool ficam presos por cota e só saem com uma remoção de liquidez.

## Dúvidas frequentes

### P: Como definir o preço inicial?

**R:** Pela proporção das duas quantidades no primeiro depósito. Depositando 100 TON e 10.000 tokens, o preço inicial é 1 TON = 100 tokens.

### P: Quanto custa criar a pool?

**R:** 2 TON de taxa da plataforma por operação de carteira, mais o Gas da rede, conforme o valor na confirmação da carteira.

### P: Qual a diferença em relação a criar direto na STON.fi?

**R:** Aqui escolher token, preencher quantidades, calcular preço inicial e LP ficam na mesma página, com suporte a importar carteiras para operar em lote; a plataforma cobra 2 TON por operação de carteira. Direto na STON.fi não há essa taxa, mas são mais passos.

### P: Dá para mudar o preço inicial depois?

**R:** Não diretamente. O preço vem da proporção atual dos ativos na pool e só muda com adições, remoções e negociações.

### P: Outras DEX são suportadas?

**R:** Hoje só a STON.fi; outras estão em integração.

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
