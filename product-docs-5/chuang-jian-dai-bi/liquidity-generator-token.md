---
description: "Token com retorno de marketing: o imposto das negociações entra na carteira de marketing e volta como liquidez. Implantação na BSC por 0.05 BNB"
---

# Token com retorno de marketing

O token com retorno de marketing cobra uma taxa nas compras e vendas e leva o valor para a carteira de marketing, devolve parte como liquidez para o pool e, se você quiser, queima uma parte. O caixa de divulgação cresce junto com o volume real, sem depender de cobrança manual — o que cai bem em projetos com verba de marketing de longo prazo.

## Tutorial em vídeo

{% embed url="https://youtu.be/St1s7sSG4ug" %}

As alíquotas de compra e de venda são configuradas separadamente, e a parte devolvida engorda o pool conforme o volume aumenta.

## Preparação

1. Uma carteira EVM: MetaMask ou qualquer carteira de navegador que suporte a rede de destino. Passo a passo em [Instalar a carteira MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Custo: na BSC, a taxa de implantação do token com retorno de marketing é de **0.05 BNB**. Nas outras redes, vale o que a página de criação mostra. O Gas on-chain é à parte.
3. Informações do token: nome, símbolo, decimais (padrão 18) e oferta total. Decimais e oferta total não mudam depois de gravados no contrato.
4. Carteira de marketing: o endereço que recebe o imposto de marketing. Dá para clicar em “Usar carteira atual” e preencher na hora.
5. Par de negociação: exchange / rota e moeda do pool. Recomendamos ERC-20 padrão, sem imposto.

## Passo a passo

### 1. Escolha a rede e conecte a carteira

Abra a [página de criação](https://www.gtokentool.com/tokenfactory?chainId=56), escolha a rede no menu do topo, clique em “Conectar carteira” no canto superior direito e selecione **Injected** (carteira de extensão do navegador, como a MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Escolha a rede no menu do topo</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

### 2. Escolha o retorno de marketing e preencha os dados básicos

Em “Escolher o tipo de token”, clique em **Token com retorno de marketing** e preencha nome, símbolo, decimais, oferta total e o endereço da carteira de marketing.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Escolha o retorno de marketing e preencha os dados básicos</p></figcaption></figure>

### 3. Defina o par e as opções de função

Em “Par e dividendos”, escolha a exchange / rota e a moeda do pool — por exemplo, PancakeSwap V2 + BNB. O imposto de retorno é adicionado de volta a esse mesmo pool.

Em “Opções de função”, ligue o que precisar: configuração de abertura, imposto de compra e venda (proporções de marketing, retorno e queima), bloqueio de bots, aumentar holders, limite de compra, imposto de transferência e comissão de indicação. Sem “Imposto de compra e venda” ligado, não há imposto de negociação, e o limite de compra e as demais opções também não fazem efeito.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>Escolha o par e configure os impostos e as funções que quiser</p></figcaption></figure>

### 4. Confira a taxa e implante

Confirme se a taxa de serviço de implantação é de **0.05 BNB**; a taxa de rede da carteira é cobrada à parte. Clique em “Criar token”, confira rede, taxa da plataforma e Gas na carteira e aguarde a confirmação.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Confira a taxa da plataforma e clique em “Criar token”</p></figcaption></figure>

### 5. Depois da implantação

A página mostra o endereço do contrato e o atalho “Gestão de tokens”. Para o token poder ser comprado e vendido, ainda é preciso adicionar liquidez na ferramenta de criação de pool.

## Resultado e cuidados

* O imposto das vendas entra na carteira de marketing; a parte de retorno abastece a liquidez automaticamente, e a proporção de queima você define no imposto.
* As alíquotas de compra e de venda podem ser diferentes; cada uma é preenchida na configuração de imposto de compra e venda.
* Por padrão, o imposto incide só em compras e vendas no DEX; com o imposto de transferência ligado, transferências entre carteiras também pagam.
* Quais parâmetros podem ser alterados depois da implantação é o painel do token que informa.

## Perguntas frequentes

### Q: Como o imposto de marketing é dividido?

**A:** Na “Configuração de imposto de compra e venda” você define as proporções de marketing, retorno e queima. A parte de marketing vai para a carteira de marketing, a de retorno volta ao pool e a de queima vai para o endereço do buraco negro.

### Q: O que acontece se eu não ligar o imposto de compra e venda?

**A:** Não há imposto de compra nem de venda, e também não há retorno de marketing; o limite de compra por operação e as demais opções também não fazem efeito.

### Q: Transferir também paga imposto?

**A:** Por padrão, o imposto incide só em compras e vendas no DEX; com “Imposto de transferência” ligado, transferências entre carteiras também pagam.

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

