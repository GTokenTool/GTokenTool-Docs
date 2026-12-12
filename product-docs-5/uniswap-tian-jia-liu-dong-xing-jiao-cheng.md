---
description: "Adicionar liquidez a um par de tokens na Uniswap V2"
---

# Tutorial de adição de liquidez na Uniswap

A Uniswap é a exchange descentralizada mais usada na Ethereum. Este guia segue o fluxo padrão da Uniswap V2: formar um par com o token e ETH (ou outro token) e adicionar liquidez.

## Preparação

1. Uma carteira EVM (como MetaMask), com os dois ativos que serão adicionados.
2. ETH suficiente na carteira para pagar o gas.
3. Confirme o endereço do contrato do token para não escolher uma moeda falsa com o mesmo nome.
4. A página de liquidez da Uniswap V2.

## Passo a passo

### 1. Abra a página de criação de liquidez da Uniswap e conecte a carteira

[Clique para abrir a página de adição de liquidez da Uniswap](https://app.uniswap.org/positions/create/v2)

Depois de abrir, clique no canto superior direito para conectar a carteira.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Abrir a Uniswap</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Conectar a carteira</p></figcaption></figure>

### 2. Selecione V2

A V2 é a versão antiga da Uniswap, com interface e operação simples; é adequada para a primeira vez adicionando liquidez.

### 3. Informe o endereço do par

Selecione ou cole os endereços de contrato dos dois tokens para formar o par que receberá liquidez.

### 4. Informe a quantidade a adicionar

Digite as quantidades dos dois tokens conforme a página; o sistema calcula o outro lado com base na proporção atual do pool.

### 5. Revise e crie

Clique em “Revisar”; se estiver tudo certo, clique em “Criar”e confirme a transação na carteira.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>Informar as quantidades</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Confirmar na carteira</p></figcaption></figure>

## Resultado e observações

* Ao adicionar com sucesso, você recebe LP Tokens e ganha uma parte das taxas do par, proporcional à sua participação.
* Na primeira vez adicionando liquidez a um token, geralmente é preciso fazer um approve (autorização) antes de confirmar a adição.
* Ao resgatar, você recebe os dois tokens na proporção atual; a quantidade pode diferir do depósito — isso é a perda impermanente.
* Cada etapa paga gas; confira valores e endereços de contrato na carteira antes de enviar.

## Perguntas frequentes

### P: O que acontece com meus ativos depois de adicionar liquidez?

**R:** Você recebe LP Tokens e ganha as taxas de negociação do par (normalmente 0,3%) proporcionalmente. O rendimento se acumula no pool e é retirado junto no resgate.

### P: Por que o botão de adicionar liquidez está cinza?

**R:** Possíveis motivos:

* Carteira não conectada (como MetaMask).
* Saldo de token insuficiente.
* Token não autorizado para o contrato.
* Quantidade informada igual a 0 ou inválida.

### P: Por que recebo menos tokens do que depositei no resgate?

**R:** Pode ser perda impermanente ou oscilação de preço. Se um token valoriza muito, no resgate você recebe mais do token desvalorizado e menos do token valorizado.

### P: Posso sair a qualquer momento depois de adicionar liquidez?

**R:** Sim, pagando gas. Ao sair, você resgata os dois tokens na proporção atual (incluindo eventuais taxas acumuladas).

### P: Por que um token do par aparece como “-”?

**R:** Pode ser um token novo ou com pouca liquidez. Tenha cautela: pools assim podem ter risco muito alto.

## Conecte-se ao GTokenTool

* **Comunidade no Telegram**: [Entre no grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [Acompanhe as novidades](https://x.com/gtokentool)
* **Documentação oficial**: [Ver documentação no GitBook](https://docs.gtokentool.com/)
* **Código aberto**: [Visite o repositório no GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Vídeos**: [Inscreva-se no canal do YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de risco e isenção de responsabilidade**
>
> O GTokenTool reserva-se o direito de modificar, alterar ou cancelar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio.
>
> As informações acima são apenas para referência; o GTokenTool não faz qualquer recomendação ou garantia sobre ativos virtuais, produtos ou promoções nesta plataforma. O preço dos ativos virtuais oscila muito e investir ou negociar ativos virtuais envolve riscos elevados. **Invista com cautela.**
