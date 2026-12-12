---
description: "Token com dividendos para holders: o imposto das negociações é convertido na moeda de dividendos e pago conforme a posição. Implantação na BSC por 0.05 BNB"
---

# Token com dividendos para holders

O token com dividendos para holders converte parte do imposto de compra e venda na moeda de dividendos escolhida e distribui aos holders que atingem a posição mínima, proporcionalmente ao que cada um segura. Quanto mais tokens e quanto mais tempo segurando, maior a fatia.

## Tutorial em vídeo

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

Os dividendos saem de negociações reais, então o volume define quanto há para distribuir. A lógica do contrato é mais complexa que a do token padrão e o Gas por transação é mais alto.

## Preparação

1. Uma carteira EVM: MetaMask ou qualquer carteira de navegador que suporte a rede de destino. Passo a passo em [Instalar a carteira MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Custo: na BSC, a taxa de implantação do token com dividendos para holders é de **0.05 BNB**. Nas outras redes, vale o que a página de criação mostra. O Gas on-chain é à parte.
3. Informações do token: nome, símbolo, decimais (padrão 18) e oferta total. Decimais e oferta total não mudam depois de gravados no contrato.
4. Carteira de marketing: o endereço que recebe o imposto de marketing. Dá para clicar em “Usar carteira atual” e preencher na hora.
5. Configuração dos dividendos: exchange / rota, moeda do pool e moeda de dividendos. Use ERC-20 padrão, sem imposto, na moeda do pool e na de dividendos.

## Passo a passo

### 1. Escolha a rede e conecte a carteira

Abra a [página de criação](https://www.gtokentool.com/tokenfactory?chainId=56), escolha a rede no menu do topo, clique em “Conectar carteira” no canto superior direito e selecione **Injected** (carteira de extensão do navegador, como a MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Escolha a rede no menu do topo</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

### 2. Escolha dividendos para holders e preencha os dados básicos

Em “Escolher o tipo de token”, clique em **Dividendos para holders** e preencha nome, símbolo, decimais, oferta total e o endereço da carteira de marketing.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Escolha dividendos para holders e preencha os dados básicos</p></figcaption></figure>

### 3. Defina o par e a configuração dos dividendos

Em “Par e dividendos”, escolha a exchange / rota, a moeda do pool e a moeda de dividendos. A moeda de dividendos é o que será pago aos holders, por exemplo BNB ou uma stablecoin.

Em “Opções de função”, ligue “Imposto de compra e venda” e defina as alíquotas de compra e de venda e a proporção destinada aos dividendos; os detalhes, como o valor mínimo por pagamento, ficam nas configurações que se abrem aí. Em tokens com dividendos, com o imposto ligado, o imposto de dividendos de compra e o de venda não podem ser zero ao mesmo tempo — se forem, não há dividendos.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Escolha a moeda de dividendos e configure o imposto</p></figcaption></figure>

### 4. Confira a taxa e implante

Confirme se a taxa de serviço de implantação é de **0.05 BNB**; a taxa de rede da carteira é cobrada à parte. Clique em “Criar token”, confira rede, taxa da plataforma e Gas na carteira e aguarde a confirmação.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Confira a taxa da plataforma e clique em “Criar token”</p></figcaption></figure>

### 5. Depois da implantação

A página mostra o endereço do contrato e o atalho “Gestão de tokens”. Para o token poder ser comprado e vendido, adicione liquidez na ferramenta de criação de pool; os dividendos só começam quando houver volume.

## Resultado e cuidados

* Os dividendos são distribuídos conforme a posição: endereços que não atingem a posição mínima não recebem.
* Os dividendos vêm do imposto de compra e venda; com volume baixo, sobra muito pouco.
* O imposto que não foi distribuído ou cuja conversão falhou volta para a carteira de marketing.
* Por padrão, o imposto incide só em compras e vendas no DEX; com o imposto de transferência ligado, transferências entre carteiras também pagam.
* Contratos com dividendos têm Gas mais alto e não combinam com negociação frequente em chains caras.

## Perguntas frequentes

### Q: O que preciso para receber dividendos?

**A:** Segurar o token acima da posição mínima definida na página. Quando as negociações geram imposto, a distribuição é automática e proporcional à posição.

### Q: Dá para trocar a moeda de dividendos?

**A:** A moeda de dividendos é escolhida na implantação. Depois dela, valem os itens que o contrato e o painel mostram como alteráveis.

### Q: Por que não estou recebendo dividendos?

**A:** Verifique se o token tem volume real, se o imposto de dividendos não está zerado e se a sua posição atinge o mínimo exigido.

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

