---
description: "Como criar um par ou adicionar liquidez no Uniswap V2: definir as quantidades dos dois lados, aprovar e confirmar."
---

# Adicionar / remover liquidez no Uniswap V2

O Uniswap V2 usa o modelo de formador de mercado automático (AMM): você deposita duas moedas no pool numa certa proporção, recebe tokens LP e ganha a taxa de negociação. Tokens com dividendos, imposto de transferência e outras mecânicas normalmente vão para pool V2.

## Antes de começar

1. Uma carteira EVM ([tutorial de instalação da MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) conectada na Ethereum.
2. ETH na carteira para o Gas e as duas moedas que vão entrar no pool.
3. O endereço do contrato do seu token e a moeda de base (ETH, USDT ou outra moeda padrão).
4. As quantidades dos dois lados e o preço inicial já definidos.

## Passo a passo

### 1. Abra a página de pool do Uniswap e conecte a carteira

Abra: [https://app.uniswap.org/pool](https://app.uniswap.org/pool)

Clique em “Pools” e depois conecte a carteira.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>Abra a página de pools</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Conecte a carteira</p></figcaption></figure>

### 2. Escolha o pool V2

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>Escolha V2</p></figcaption></figure>

### 3. Crie o pool ou adicione liquidez V2

Na página V2 aparecem as liquidezes que você já tem; se não tiver nenhuma, o Uniswap mostra “Nenhuma liquidez encontrada”.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>Crie um par ou adicione liquidez V2</p></figcaption></figure>

* **Criar par**: cria um par novo. É a opção da primeira vez.
* **Importar pool**: importa um pool que já existe.
* **Adicionar liquidez V2**: aumenta a liquidez de um pool já existente.

### 4. Escolha os tokens e defina a proporção

Encontre o seu token pelo endereço do contrato e forme o par com ETH (ou outra moeda de base).

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Escolha o token pelo endereço do contrato</p></figcaption></figure>

Informe as quantidades dos dois lados. A proporção entre elas define o preço inicial.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>Informe as quantidades dos dois lados</p></figcaption></figure>

### 5. Aprove e confirme

Clique em “Aprovar” e confirme a aprovação na carteira; depois clique em “Fornecer” e confirme a entrada no pool na carteira. Com os dois passos concluídos, os tokens LP caem na sua carteira.

## Resultado e cuidados

* Com o pool criado, você recebe tokens LP e ganha a taxa do par conforme a sua fatia.
* A primeira vez que você fornece liquidez para um token exige aprovação; nas próximas, com o mesmo token, normalmente não precisa aprovar de novo.
* Ao retirar, você recebe as duas moedas na proporção do momento — as quantidades podem ser diferentes das que depositou, e pode haver perda impermanente.
* Se o par ainda não existe, a primeira entrada cria o par. Confira a proporção e o preço inicial antes de enviar.
* Cada passo custa Gas. Antes de confirmar, confira na carteira o valor e o endereço do contrato.

## Perguntas frequentes

### P: O que é um pool de liquidez?

**R:** São duas moedas travadas num contrato inteligente. Os traders compram e vendem contra elas, e quem forneceu a liquidez ganha a taxa conforme a sua fatia.

### P: Qual a diferença entre Uniswap V2 e V3?

**R:** O V2 usa toda a faixa de preço e aceita qualquer token padrão. O V3 usa liquidez concentrada, serve só para tokens padrão — token com mecânica própria deve ir para o V2.

### P: O que acontece com os meus ativos depois de entrar no pool?

**R:** As duas moedas vão para o pool e você fica com os tokens LP. O valor acompanha o preço; ao resgatar, você recebe os dois lados na proporção atual, com possível perda impermanente.

### P: Como a liquidez do pool é calculada?

**R:** No V2 vale `x × y = k`. O produto das reservas dos dois lados fica constante, e cada negociação muda a proporção e o preço.

### P: Dá para sair a qualquer momento?

**R:** Dá. Não há taxa de plataforma para retirar, só o Gas; você resgata as duas moedas na proporção atual.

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
