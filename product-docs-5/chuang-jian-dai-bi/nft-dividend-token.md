---
description: "Token com dividendos NFT + LP: o imposto das negociações é dividido entre holders de NFT e detentores de LP. Implantação na BSC por 0.05 BNB"
---

# Token com dividendos NFT + LP

O token com dividendos NFT + LP divide o imposto de compra e venda entre dois públicos ao mesmo tempo: quem tem NFTs da coleção indicada e quem adicionou liquidez ao pool. É o tipo certo para projetos que já têm comunidade de NFT e querem amarrar NFT e token.

## Tutorial em vídeo

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

O contrato de NFT precisa ser uma coleção emitida pela plataforma e não queimável; com outro ERC-721, a varredura dos NFTs pode falhar ou os dividendos podem não sair.

## Preparação

1. Uma carteira EVM: MetaMask ou qualquer carteira de navegador que suporte a rede de destino. Passo a passo em [Instalar a carteira MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Custo: na BSC, a taxa de implantação do token com dividendos NFT + LP é de **0.05 BNB**. Nas outras redes, vale o que a página de criação mostra. O Gas on-chain é à parte.
3. Informações do token: nome, símbolo, decimais (padrão 18) e oferta total. Decimais e oferta total não mudam depois de gravados no contrato.
4. Endereço do contrato de NFT: só aceita coleções emitidas pela plataforma e não queimáveis.
5. Configuração dos dividendos: valor por NFT a cada distribuição (na moeda de dividendos, padrão 0.005), valor mínimo de liquidez, exchange / rota, moeda do pool e moeda de dividendos.

## Passo a passo

### 1. Escolha a rede e conecte a carteira

Abra a [página de criação](https://www.gtokentool.com/tokenfactory?chainId=56), escolha a rede no menu do topo, clique em “Conectar carteira” no canto superior direito e selecione **Injected** (carteira de extensão do navegador, como a MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Escolha a rede no menu do topo</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

### 2. Escolha dividendos NFT + LP e preencha os dados básicos

Em “Escolher o tipo de token”, clique em **Dividendos NFT + LP** e preencha nome, símbolo, decimais, oferta total e o endereço da carteira de marketing.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>Escolha dividendos NFT + LP e preencha os dados básicos</p></figcaption></figure>

### 3. Informe o NFT, o par e a configuração dos dividendos

Preencha na ordem:

* **Endereço do contrato de NFT**: só aceita coleções emitidas pela plataforma e não queimáveis.
* **Valor por NFT a cada distribuição**: cotado na moeda de dividendos, 0.005 por padrão; a cada compra, venda ou transferência comum, o contrato checa o saldo da rota de dividendos e paga automaticamente.
* **Valor mínimo de liquidez**: a quantidade da moeda do par que realmente vai para o Pair; operações abaixo desse valor são revertidas.
* **Exchange / rota, moeda do pool e moeda de dividendos**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>Informe o contrato de NFT, o valor dos dividendos e o par</p></figcaption></figure>

### 4. Confira a taxa e implante

Confirme se a taxa de serviço de implantação é de **0.05 BNB**; a taxa de rede da carteira é cobrada à parte. Clique em “Criar token”, confira rede, taxa da plataforma e Gas na carteira e aguarde a confirmação.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Confira a taxa da plataforma e clique em “Criar token”</p></figcaption></figure>

### 5. Depois da implantação

A página mostra o endereço do contrato e o atalho “Gestão de tokens”. Para o token poder ser comprado e vendido, adicione liquidez na ferramenta de criação de pool; os dividendos de NFT e de LP só aparecem quando houver volume.

## Resultado e cuidados

* O contrato de NFT tem de ser uma coleção emitida pela plataforma e não queimável; caso contrário, a varredura pode falhar ou os dividendos não saem.
* Os dividendos de NFT e de LP são pagos ao mesmo tempo, e as proporções de cada parte são definidas na configuração de imposto.
* Os dividendos vêm do imposto de compra e venda; com volume baixo, sobra muito pouco.
* Por padrão, o imposto incide só em compras e vendas no DEX; com o imposto de transferência ligado, transferências entre carteiras também pagam.

## Perguntas frequentes

### Q: Posso usar o meu próprio contrato de NFT?

**A:** Não recomendamos. Só aceitamos coleções emitidas pela plataforma e não queimáveis; com outro ERC-721, a varredura dos NFTs pode falhar ou os dividendos podem não ser pagos corretamente.

### Q: Como os dividendos de NFT são pagos?

**A:** A cada compra, venda ou transferência comum, o contrato checa o saldo da rota de dividendos e paga automaticamente aos holders de NFT o valor definido por NFT.

### Q: Dá para ajustar a proporção entre NFT e LP?

**A:** Sim. Em “Imposto de compra e venda” você configura separadamente a proporção dos dividendos de NFT e a dos dividendos de LP.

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

