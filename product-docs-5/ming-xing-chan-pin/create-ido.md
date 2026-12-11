---
description: "Crie uma rodada de IDO: defina datas, limites, taxa de conversão e até 8 níveis de recompensa por indicação, e escolha o template do site do projeto."
---

# Criar IDO

A IDO é a forma de um projeto abrir a venda de tokens on-chain ao público: o usuário troca a moeda indicada por tokens do projeto a uma taxa de conversão fixa, o valor arrecadado entra em tempo real no endereço de recebimento que você informar e, depois de comprar, o usuário resgata os tokens na página da IDO.

Na criação da IDO você define o básico: datas, limites, taxa de conversão e recompensas por indicação. Nome do projeto, logo, banner, links de redes sociais e o token do projeto ficam para depois, no console. A plataforma cobra 2% sobre o valor arrecadado.

## Antes de começar

1. Uma carteira EVM ([instalar a MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), com moeda nativa para a taxa de implantação e o Gas.
2. Decidir com qual moeda o usuário participa (BNB ou algum ERC-20).
3. Se você for ativar recompensas por indicação pagas no token do projeto, separe esses tokens e deposite-os no console.
4. Dados do projeto: nome, logo, banner, site e links de redes sociais. Podem ser preenchidos no console depois da criação.
5. Opcional: um domínio próprio. Só é necessário se você quiser exibir a IDO como site oficial do projeto; não influencia na criação.

## Passo a passo

### 1. Conecte a carteira e escolha a rede

Abra [https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56), conecte a carteira e escolha a rede. A taxa de implantação e a taxa da plataforma aparecem conforme a rede atual.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Preencha os parâmetros da IDO</p></figcaption></figure>

### 2. Defina o início e o fim

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Defina quando a compra começa e termina</p></figcaption></figure>

* **Início**: os usuários só conseguem comprar quando chega esse horário.
* **Fim**: precisa ser posterior ao início.

Depois de criada, as duas datas podem ser alteradas no console.

### 3. Escolha com que o usuário paga e qual é a taxa de conversão

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Escolha a moeda de pagamento e a taxa de conversão</p></figcaption></figure>

* **Moeda que o usuário paga (moeda de captação)**: define com o que o usuário compra; pode ser BNB ou o endereço de qualquer ERC-20. Não é o token do projeto que ele recebe no fim.
* **Compra mínima / compra máxima**: o mínimo e o máximo por endereço. Em branco significa sem limite.
* **Taxa de conversão**: quantos tokens do projeto vale 1 unidade da moeda de participação. Por exemplo, digitando `10000`, 1 BNB = 10000 tokens do projeto. A taxa não pode ser alterada depois da criação.
* **Endereço de recebimento**: o valor pago pelos usuários cai aqui em tempo real.

### 4. Defina as recompensas por indicação (opcional)

Ao abrir “recompensas por indicação”, você configura até **8 níveis**, cada um com um percentual sobre o valor comprado pelo usuário, pago ao indicante daquele nível; cada nível aceita até 100%.

A moeda de pagamento tem duas opções:

* **Pagar na hora, na moeda de pagamento**: a recompensa sai direto na moeda de participação no momento da compra e cai imediatamente na carteira do indicante.
* **Pagar no token do projeto**: a recompensa é convertida em tokens do projeto e resgatada junto com a cota do próprio usuário. Para isso, primeiro vincule o token do projeto no console e deposite o saldo.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Configure os níveis de recompensa por indicação</p></figcaption></figure>

### 5. Endereço vanity (opcional)

Em “endereço vanity”, digite um sufixo hexadecimal e clique em `começar a busca`; a página procura em segundo plano um endereço de contrato que termine com esses caracteres. Você também pode criar sem buscar, e o endereço é gerado a partir do timestamp.

### 6. Escolha o template do site do projeto

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Escolha o template do site do projeto</p></figcaption></figure>

Na criação você escolhe um template de site para essa rodada de IDO, e o console usa o mesmo por padrão:

* **#1 Clássico em coluna única**: preto puro, minimalista.
* **#2 Console Deep Space**: preto e dourado, pôster à esquerda e painel de compra à direita.
* **#3 Aurora**: gradiente espacial com glassmorphism.
* **#4 Ordem Serena**: papel de arroz, clima zen, pôster em tela cheia com o card de compra à direita.
* **#5 Horizonte**: papel creme, com imagens que se abrem no scroll e o painel de compra à direita.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Escolha o template do site do projeto</p></figcaption></figure>

### 7. Confira as taxas e crie

Na parte de baixo da página aparecem a taxa de implantação e o aviso de “2% da plataforma sobre o valor arrecadado”. Depois de conferir os parâmetros, clique em `confirmar criação da IDO` e pague a taxa de implantação e o Gas na carteira.

Criada a IDO, a página atribui um domínio temporário a ela, que você já pode abrir para ver o site do projeto.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Confira as taxas e crie a IDO</p></figcaption></figure>

## Resultado e cuidados

Em [Minhas IDOs](https://www.gtokentool.com/idov2/list?chainId=56), selecione a rodada e abra o console para continuar:

* **Completar os dados do projeto**: nome, descrição, logo, banner, site, Telegram, Twitter e outros, que aparecem no site do projeto.
* **Ajustar datas e limites**: início e fim, compra mínima e máxima por endereço e endereço de recebimento podem ser alterados.
* **Vincular o token do projeto e depositar**: defina o endereço do token que o usuário vai receber e deposite os tokens no pool de recompensas; também dá para definir se o usuário pode resgatar na hora.
* **Ligar as opções**: permitir compras repetidas, modo “sem participar” (receber recompensa por indicação sem entrar na IDO), exibir o total arrecadado, valor de pré-venda virtual e outras.
* **Alterar as recompensas por indicação**: os níveis podem ser ajustados a qualquer momento.
* **Vincular o seu domínio**: compre o domínio no registrador e crie a resolução conforme as instruções do console; depois de vinculado, o site do projeto abre no seu domínio. Se tiver dúvida na resolução, fale com o administrador.

## Perguntas frequentes

### P: O dinheiro que o usuário investe passa primeiro pela plataforma?

**R:** Não. No momento do pagamento o valor entra direto no endereço de recebimento que você informou, e a plataforma cobra 2% sobre o valor arrecadado.

### P: Dá para alterar a taxa de conversão depois de criada?

**R:** Não. A taxa é definida na criação; para mudar, é preciso criar outra rodada de IDO. Datas, limites e endereço de recebimento podem ser ajustados no console.

### P: Quando o usuário recebe os tokens do projeto?

**R:** É preciso primeiro vincular o token do projeto no console e depositar o saldo no pool de recompensas; a entrega segue a opção “resgate imediato”. Sem vínculo ou com o pool sem saldo, o usuário não consegue resgatar.

### P: Quantos níveis de recompensa por indicação existem? Como são pagos?

**R:** Até 8 níveis. Você pode pagar na hora, na moeda de pagamento, ou converter em tokens do projeto e pagar junto com o resgate do usuário.

### P: Posso trocar o domínio da IDO?

**R:** Pode. Depois da criação vem um domínio temporário; ao vincular o seu, o site do projeto passa a abrir nele. O domínio precisa ser comprado e resolvido por você no registrador.

### P: Por que a criação da IDO falha?

**R:** Os motivos mais comuns são data de fim anterior à de início, endereço da moeda de participação que não pode ser lido, formato de taxa ou limite inválido, endereço de recebimento errado ou saldo de moeda nativa insuficiente para as taxas. A página lista o motivo antes de você enviar.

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
