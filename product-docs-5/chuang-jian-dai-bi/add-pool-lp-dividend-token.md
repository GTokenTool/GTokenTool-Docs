---
description: "Token com pool (dividendos de LP): o imposto das negociações é distribuído aos provedores de liquidez conforme o LP. Implantação na BSC por 0.05 BNB"
---

# Token com pool (dividendos de LP)

O token com pool (dividendos de LP) distribui parte do imposto de compra e venda aos provedores de liquidez de verdade, conforme o peso de cada LP: quem adicionou liquidez ao pool e detém LP recebe dividendos na proporção da fatia. É o tipo certo para projetos que querem aprofundar o pool, reduzir o slippage e incentivar a formação de mercado no longo prazo.

## Tutorial em vídeo

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

Os dividendos vão só para quem tem LP, então é preciso haver liquidez antes. O “Valor mínimo de liquidez” na página serve justamente para barrar operações abaixo do piso.

## Preparação

1. Uma carteira EVM: MetaMask ou qualquer carteira de navegador que suporte a rede de destino. Passo a passo em [Instalar a carteira MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Custo: na BSC, a taxa de implantação do token com pool (dividendos de LP) é de **0.05 BNB**. Nas outras redes, vale o que a página de criação mostra. O Gas on-chain é à parte.
3. Informações do token: nome, símbolo, decimais (padrão 18) e oferta total. Decimais e oferta total não mudam depois de gravados no contrato.
4. Carteira de marketing: o endereço que recebe o imposto de marketing. Dá para clicar em “Usar carteira atual” e preencher na hora.
5. Configuração dos dividendos: valor mínimo de liquidez, exchange / rota, moeda do pool e moeda de dividendos.

## Passo a passo

### 1. Escolha a rede e conecte a carteira

Abra a [página de criação](https://www.gtokentool.com/tokenfactory?chainId=56), escolha a rede no menu do topo, clique em “Conectar carteira” no canto superior direito e selecione **Injected** (carteira de extensão do navegador, como a MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Escolha a rede no menu do topo</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

### 2. Escolha com pool (dividendos de LP) e preencha os dados básicos

Em “Escolher o tipo de token”, clique em **Com pool (dividendos de LP)** e preencha nome, símbolo, decimais, oferta total e o endereço da carteira de marketing.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Escolha com pool (dividendos de LP) e preencha os dados básicos</p></figcaption></figure>

### 3. Defina o par e a configuração dos dividendos

Preencha “Valor mínimo de liquidez” com a quantidade da moeda do par que realmente vai para o Pair — por exemplo, 5 se for USDT, ou o equivalente em BNB. Operações abaixo desse valor são revertidas na hora.

Depois escolha a exchange / rota, a moeda do pool e a moeda de dividendos. Ligue “Imposto de compra e venda” e defina as alíquotas de compra e de venda e a proporção destinada aos dividendos de LP.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Preencha o valor mínimo de liquidez e escolha o par</p></figcaption></figure>

### 4. Confira a taxa e implante

Confirme se a taxa de serviço de implantação é de **0.05 BNB**; a taxa de rede da carteira é cobrada à parte. Clique em “Criar token”, confira rede, taxa da plataforma e Gas na carteira e aguarde a confirmação.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Confira a taxa da plataforma e clique em “Criar token”</p></figcaption></figure>

### 5. Depois da implantação

A página mostra o endereço do contrato e o atalho “Gestão de tokens”. Para o token poder ser comprado e vendido, crie você mesmo o pool e adicione liquidez; os dividendos só aparecem quando houver LP e volume.

## Resultado e cuidados

* Os dividendos vão apenas para os detentores de LP: quem não entrou no pool não recebe.
* Operações abaixo do valor mínimo de liquidez são revertidas — confira o valor real na moeda do par antes de preencher.
* Os dividendos vêm do imposto de compra e venda; com volume baixo, sobra muito pouco.
* Por padrão, o imposto incide só em compras e vendas no DEX; com o imposto de transferência ligado, transferências entre carteiras também pagam.

## Perguntas frequentes

### Q: O que significa o valor mínimo de liquidez?

**A:** É medido pela quantidade da moeda do par efetivamente enviada ao Pair. Operações de liquidez abaixo desse valor falham e são revertidas.

### Q: Quem recebe os dividendos de LP?

**A:** Os endereços que adicionaram liquidez ao pool correspondente e detêm LP, na proporção do LP que cada um tem.

### Q: Quem não entrou no pool recebe alguma coisa?

**A:** Não. Os dividendos de LP são exclusivos dos provedores de liquidez.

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

