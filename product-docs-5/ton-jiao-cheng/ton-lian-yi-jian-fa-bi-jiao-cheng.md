---
description: Passo a passo da emissão de token na TON em um clique.
---

# Como emitir um token na TON em um clique

A **ferramenta de emissão em um clique da TON** foi feita para projetos e desenvolvedores que querem colocar um token personalizado na rede TON em poucos minutos. Com **zero código, confirmação quase instantânea on-chain e um fluxo seguro**, você define os parâmetros do token e implanta o contrato com um clique.

No site da GTokenTool para TON, basta preencher nome, símbolo, decimais, quantidade inicial, descrição e logo, conectar a carteira e assinar a transação de implantação para emitir um Jetton na TON — sem programar.

## Tutorial em vídeo

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Antes de começar

1. Uma carteira Tonkeeper ([como instalar a Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. A taxa da plataforma é de **5 TON**; o Gas da rede é à parte, conforme o valor mostrado na confirmação da carteira. Deixe 5 TON da taxa e um pouco mais para o Gas.
3. Logo do token: imagem de até 1 MB, de preferência PNG 256×256 com fundo transparente; também dá para usar o link da imagem.
4. Dados do token: nome completo, símbolo, decimais (9 por padrão), quantidade inicial e descrição (opcional).
5. A rede padrão é a mainnet da TON; para a testnet, acrescente `?testnet` ao endereço.

## Passo a passo

### 1. Conecte a carteira

Abra a página de emissão [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create) e clique em «Conectar carteira» no canto superior direito.

Na janela, escolha **Wallets** e depois **Tonkeeper**; volte à carteira para confirmar a conexão.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Clique em «Conectar carteira» no canto superior direito</p></figcaption></figure>

### 2. Preencha os dados do token

**Logo:** clique em «Enviar imagem» para escolher um arquivo local (até 1 MB) ou cole o link da imagem no campo. O ideal é PNG 256×256 com fundo transparente.

**Nome completo:** o nome do token, por exemplo `GToken Exemplo`; aceita espaços, normalmente de 1 a 3 palavras.

**Símbolo:** o código exibido no saldo da carteira, por exemplo `GTD`, normalmente de 3 a 5 letras maiúsculas.

**Decimais:** o número de casas decimais, 9 por padrão — que também é o padrão da TON.

**Quantidade inicial:** quantos tokens são mintados e enviados à carteira de criação na implantação; aceita decimais.

**Descrição:** opcional, uma frase sobre o projeto.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Preencha os dados do token</p></figcaption></figure>

### 3. Confira as taxas e implante

O «Detalhamento de taxas», no rodapé da página, mostra a taxa de serviço da plataforma de **5 TON**; o Gas da rede segue o valor exibido na confirmação da carteira.

Confira tudo e clique em «Implantar», confirmando a transação e o pagamento na Tonkeeper até a inclusão on-chain. (O título da janela da carteira pode aparecer como Keeper — é a mesma carteira. Enquanto a carteira não estiver conectada, o botão mostra «Conectar carteira» e só vira «Implantar» depois da conexão.)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>Confirme a transação na carteira</p></figcaption></figure>

### 4. Depois da implantação

Ao concluir, você é levado automaticamente à página de detalhes do token, onde pode ver o endereço do contrato, os holders e as informações do token.

* Para mintar mais, mudar nome/símbolo/descrição ou renunciar à permissão de administrador, use «Gerenciar token».
* Tokens novos não aparecem sozinhos na lista de ativos da Tonkeeper; dá para habilitá-los manualmente em «Configurações de tokens» da carteira.

## Resultado e cuidados

* A implantação terminou quando a página abre os detalhes do token e o endereço do contrato aparece no explorador da TON.
* A taxa da plataforma é de 5 TON, mais o Gas da rede; o valor final está na confirmação da carteira.
* A carteira que criou o token é a administradora: pode mudar nome, símbolo, descrição e logo, além de mintar mais. Quando não precisar mais mexer, dá para renunciar à administração (taxa de 2 TON, mais Gas, e a operação não tem volta).

## Dúvidas frequentes

### P: O que significa o erro 503?

**R:** Instabilidade na conexão; recarregue a página e tente de novo.

### P: Por que não vejo o token na Tonkeeper?

**R:** Primeiro confirme o endereço da carteira — endereços TON existem em vários formatos, então use aquele que realmente emitiu o token. Depois, veja se o token está habilitado em «Configurações de tokens».

### P: Quanto TON preciso ter na carteira?

**R:** 5 TON da taxa da plataforma, mais o Gas da rede. Deixe 5 TON e um pouco mais para o Gas.

### P: Nome e símbolo têm limite de caracteres?

**R:** Siga o que a página indica: o nome completo costuma ter de 1 a 3 palavras e o símbolo, de 3 a 5 letras maiúsculas.

### P: Dá para mudar as informações do token depois da implantação?

**R:** Dá. A carteira que criou é a administradora e pode mudar nome, símbolo, descrição e logo em «Gerenciar token», além de mintar mais. Quando não precisar mais mexer, dá para renunciar à administração (taxa de 2 TON, mais Gas, e a operação não tem volta).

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
