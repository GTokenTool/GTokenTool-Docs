---
description: Emita uma pré-venda com preço fixo por unidade, com transferência que já cunha, ou aberta só a carteiras com Binance Agent ID.
---

# Criar pré-venda (rune / inscription)

A pré-venda (também chamada de rune ou inscription) é uma forma de emitir em que “transferir já cunha”: o usuário manda uma quantia da moeda nativa para o endereço do contrato e o contrato entrega os tokens na hora, calculando “preço unitário × quantidade”, sem aprovação e sem uma segunda transação.

A ferramenta da GTokenTool transforma esse processo em um formulário: basta informar o endereço do token, o preço unitário, a quantidade por unidade e o endereço de recebimento para implantar. Há dois modos de participação, **pré-venda comum** e **exclusiva do Binance AI**, e você pode definir opcionalmente o total a ser cunhado e o limite por endereço.

Os dois modos: na **pré-venda comum** qualquer carteira participa; na **exclusiva do Binance AI** só entram carteiras que tenham um Binance Agent ID, e a página apenas entrega o comando para copiar no Binance AI. Hoje isso existe só na mainnet e na testnet da BNB Chain.

## Antes de começar

1. Uma carteira EVM ([instalar a MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), com um pouco de moeda nativa para a taxa de implantação e o Gas.
2. O token ERC-20 que vai ser vendido, com quantidade suficiente na carteira do criador:
   * A pré-venda entrega os tokens conforme as unidades que cada usuário cunhar, então o criador precisa autorizar o token para o contrato que vai ser implantado.
   * O ideal é separar “total a cunhar × quantidade por unidade”; se você não definir o total, separe pelo menos o suficiente para cobrir o que for realmente vendido.
3. A negociação do token precisa estar desativada. Caso contrário, o usuário pode comprar o token na pool, arbitrar contra o preço da pré-venda e depois voltar para participar.
4. A propriedade do token não pode ser renunciada, senão o contrato pode não conseguir distribuir os tokens.

## Passo a passo

### 1. Conecte a carteira e escolha a rede

Abra [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56) e conecte a carteira no canto superior direito. A rede mostrada no topo é a que vai ser usada na implantação; ao trocar de rede, a taxa de serviço e os recursos disponíveis mudam.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Preencha os parâmetros da pré-venda</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Escolha o modo exclusivo do Binance AI</p></figcaption></figure>

### 2. Preencha os parâmetros da pré-venda

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Informe o endereço do token, o preço unitário, a quantidade por unidade e o endereço de recebimento</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Pré-venda comum ou exclusiva do Binance AI</p></figcaption></figure>

No caso da BNB Chain, preencha:

* **Endereço do token (cotado em BNB)**: o contrato ERC-20 que vai ser vendido. Ao preencher, a página lê sozinha o nome, o símbolo e as casas decimais.
* **Preço unitário**: quanto de BNB o usuário paga por uma unidade.
* **Quantidade por unidade**: quantos tokens vêm em uma unidade. O valor segue as casas decimais do token: com 18 casas, digitar `10000` significa 10 mil tokens por unidade.
* **Endereço de recebimento**: o BNB pago pelos usuários entra nesse endereço em tempo real.

### 3. Configurações avançadas (opcional)

Ao abrir “avançado: definir total a cunhar e limite por endereço”, você pode limitar:

* **Total a cunhar (unidades)**: quantas unidades podem ser cunhadas no total.
* **Limite por endereço (unidades)**: quantas unidades cada endereço pode cunhar, para um só endereço não levar tudo.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Defina o total e o limite por endereço</p></figcaption></figure>

### 4. Confira as taxas e crie

Na parte de baixo da página aparecem:

* **Taxa de implantação**: cotada na rede atual, vale o que a página mostra.
* **Taxa da plataforma**: 2% sobre o valor vendido na pré-venda.
* **Tokens que você precisa separar**: calculado pelo total e pela quantidade por unidade atuais.

Se estiver tudo certo, clique em `confirmar criação` e pague a taxa de implantação e o Gas na carteira. Assim que a implantação termina, a pré-venda já abre para cunhagem.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Confira a taxa de implantação, envie e confirme na carteira</p></figcaption></figure>

## Resultado e cuidados

* Cada pré-venda tem a sua própria página de detalhes, e você pode mandar o link direto para os usuários participarem.
* Em [Minhas pré-vendas](https://www.gtokentool.com/createInscription/list?chainId=56) você acompanha o progresso das vendas e pode `fechar a cunhagem` ou `abrir a cunhagem` a qualquer momento. Fechada, não entram novas cunhagens, e os tokens já distribuídos não são afetados.
* Todos os projetos aparecem na [lista de pré-vendas](https://www.gtokentool.com/fwlist), onde o usuário pode buscar pelo endereço do token.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>Controle o status da cunhagem em “Minhas pré-vendas”</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>Lista de pré-vendas</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>A página de detalhes que o usuário vê</p></figcaption></figure>

## Perguntas frequentes

### P: Pré-venda, rune e inscription são a mesma coisa?

**R:** Aqui na plataforma, sim: é o mesmo tipo de produto, preço fixo e transferência que já cunha. A página chama de “pré-venda”, e os usuários mais antigos costumam chamar de “rune” ou “inscription”.

### P: O dinheiro que o usuário paga passa pela plataforma?

**R:** Não. A moeda nativa paga na cunhagem entra direto no endereço de recebimento que você informou, e a plataforma cobra apenas 2% sobre o valor vendido.

### P: Depois de criada, dá para mudar o preço unitário, a quantidade por unidade ou o total?

**R:** Não. Esses parâmetros ficam no contrato; depois de criar, só é possível abrir e fechar a cunhagem. Para mudar parâmetros, é preciso criar outra pré-venda.

### P: Por que é obrigatório desativar a negociação do token?

**R:** O contrato da pré-venda distribui tokens a preço fixo. Se o token já estiver sendo negociado numa pool, o usuário pode comprar na pool antes de participar, ou vender de volta na pool os tokens que acabou de receber, e o preço da pré-venda perde o sentido.

### P: Qual é a diferença entre pré-venda comum e exclusiva do Binance AI?

**R:** Na comum, qualquer carteira participa transferindo direto. A exclusiva do Binance AI, no nível do contrato, só aceita carteiras com Binance Agent ID; a página apenas entrega o comando para copiar no Binance AI e não mostra um botão de cunhagem direta.

### P: Por que a criação falha?

**R:** Os motivos mais comuns são saldo de moeda nativa insuficiente para a taxa de implantação, saldo ou autorização do token insuficientes, token ainda negociável ou endereço informado que não é um contrato ERC-20. A página lista o motivo antes de você enviar.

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
