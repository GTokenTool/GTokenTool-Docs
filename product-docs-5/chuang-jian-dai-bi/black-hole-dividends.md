---
description: "Token com dividendos do buraco negro: parte do imposto é queimada e parte premia quem queima. Implantação na BSC por 0.01 BNB"
---

# Como criar um token com dividendos do buraco negro

O token com dividendos do buraco negro cobra uma taxa nas compras e vendas: parte vai para o endereço do buraco negro e é queimada, parte premia os holders que transferem tokens para lá por conta própria. A moeda de dividendos e a divisão das alíquotas são definidas na implantação, e a moeda de dividendos não muda depois disso.

Os dividendos dependem de volume real de negociação e de gente queimando de verdade — não surgem do nada. Como a lógica do contrato é complexa, o Gas por transação é mais alto, e por isso não recomendamos usar em chains caras como a Ethereum.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## Preparação

1. Uma carteira EVM: MetaMask ou qualquer carteira de navegador que suporte a rede de destino. Passo a passo em [Instalar a carteira MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Custo: na BSC, a taxa de implantação do token com dividendos do buraco negro é de **0.01 BNB**. Nas outras redes, vale o que a página de criação mostra. O Gas on-chain é à parte.
3. Informações do token: nome, símbolo, decimais (padrão 18) e oferta total. Decimais e oferta total não mudam depois de gravados no contrato.
4. Carteira de marketing: o endereço que recebe o imposto de marketing. Dá para clicar em “Usar carteira atual” e preencher na hora.
5. Configuração dos dividendos: exchange / rota, moeda do pool e moeda de dividendos. Use ERC-20 padrão, sem imposto, nas duas. A moeda de dividendos não pode ser alterada depois da implantação.

## Passo a passo

### 1. Escolha a rede e conecte a carteira

Abra a [página de criação](https://www.gtokentool.com/tokenfactory?chainId=56), escolha a rede no menu do topo, clique em “Conectar carteira” no canto superior direito e selecione **Injected** (carteira de extensão do navegador, como a MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Escolha a rede no menu do topo</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

### 2. Escolha dividendos do buraco negro e preencha os dados básicos

Em “Escolher o tipo de token”, clique em **Dividendos do buraco negro** e preencha nome, símbolo, decimais, oferta total e o endereço da carteira de marketing.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Escolha dividendos do buraco negro e preencha os dados básicos</p></figcaption></figure>

### 3. Defina o par e os dividendos

Em “Par e dividendos”, escolha a exchange / rota, a moeda do pool e a moeda de dividendos — por exemplo, PancakeSwap V2 + BNB + BNB.

Em “Opções de função”, ligue o que o projeto precisar. Cada chave abre as próprias configurações:

* **Configuração de abertura**: abre na hora ou em horário agendado; sem abertura, as negociações ficam bloqueadas depois da emissão e podem ser liberadas depois no painel.
* **Imposto de compra e venda**: alíquotas separadas para compra e venda, divididas por proporção entre carteira de marketing, buraco negro, pool de liquidez e dividendos.
* **Bloqueio de bots**: endereços que negociarem dentro dos segundos definidos após a abertura entram na blacklist.
* **Aumentar holders**: cada negociação distribui a menor unidade do token para alguns endereços aleatórios.
* **Limite de compra**: limita o valor por compra e venda e a posição máxima por endereço.
* **Imposto de transferência**: transfere entre carteiras também passa a ter imposto (por padrão, só compras e vendas no DEX).
* **Comissão de indicação**: o usuário envia 1 unidade do token para registrar um superior e recebe comissão por nível.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>Escolha o par e a moeda de dividendos e ligue as opções de função que precisar</p></figcaption></figure>

### 4. Confira a taxa e implante

Role até a área “Implantar” e confirme se a taxa de serviço de implantação é de **0.01 BNB**; a taxa de rede da carteira é cobrada à parte. Clique em “Criar token”, confira rede, taxa da plataforma e Gas na carteira e aguarde a confirmação.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Confira a taxa da plataforma e clique em “Criar token”</p></figcaption></figure>

### 5. Depois da implantação

A página mostra o endereço do contrato e o atalho “Gestão de tokens”. Depois de criado, o token só pode ser transferido — ainda não é negociável. Para comprar e vender, adicione liquidez na ferramenta de criação de pool.

## Resultado e cuidados

* A moeda de dividendos é fixada na implantação e não muda depois.
* O endereço do buraco negro não tem chave privada (`0x000000000000000000000000000000000000dEaD`), então a queima é irreversível.
* Por padrão, só compras e vendas no DEX pagam imposto; com o imposto de transferência ligado, transferências entre carteiras também pagam.
* Os dividendos dependem de volume real e de queima efetiva; com pouco volume, sobra muito pouco.
* A lógica é complexa e o Gas por transação é maior que no token padrão; evite chains com Gas caro.

## Perguntas frequentes

### Q: Como os dividendos são calculados?

**A:** A distribuição é proporcional à fatia do usuário no total queimado na rede: quanto mais queima, maior a fatia. A moeda de dividendos e as proporções de distribuição são definidas na implantação.

### Q: Dá para trocar a moeda de dividendos?

**A:** Não. A moeda de dividendos é gravada no contrato na implantação e não pode ser alterada depois.

### Q: Transferir também paga imposto?

**A:** Por padrão, o imposto incide só em compras e vendas no DEX; transferências entre carteiras não pagam. Se você ligar “Imposto de transferência”, elas também passam a pagar.

### Q: Já dá para negociar logo depois de emitir?

**A:** Não. Antes é preciso adicionar liquidez na ferramenta de criação de pool para o token poder ser comprado e vendido.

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
