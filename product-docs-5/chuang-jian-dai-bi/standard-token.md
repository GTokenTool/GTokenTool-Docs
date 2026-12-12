---
description: "Como criar um token padrão: escolher a rede, conectar a carteira, preencher nome e oferta total e implantar. O contrato não tem imposto de negociação"
---

# Token padrão

O token padrão é o tipo mais usado: contrato limpo, sem imposto de negociação e sem mecânica extra. Terminada a implantação, ele já funciona na carteira, nos DEXs e nos exploradores de blocos. Está disponível em 14 redes EVM, com formulário e passo a passo idênticos em todas — o que muda é o padrão do token e a taxa de implantação da plataforma.

## Tutorial em vídeo

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

Se você precisa de imposto de negociação ou de dividendos, comece por [Comparar tipos de token](dai-bi-lei-xing.md). A lista de redes e seus custos está em [Suporte a múltiplas redes](../evm/start/duo-lian-zhi-chi.md).

## Preparação

1. Uma carteira EVM: MetaMask (a raposinha) ou qualquer carteira de navegador que suporte a rede de destino. Passo a passo em [Instalar a carteira MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. A moeda nativa da rede de destino, para pagar a taxa de implantação da plataforma e o Gas on-chain. Na BSC é BNB; em Ethereum / Base / Arbitrum é ETH; nas demais, a moeda nativa de cada uma.
3. Informações do token: nome, símbolo, decimais (0 a 18, padrão 18) e oferta total. Decimais e oferta total não mudam depois de gravados no contrato.
4. Endereço do proprietário: por padrão, a carteira conectada; você pode informar outro endereço, que será o dono do token.
5. Endereço do contrato: a página já mostra um endereço padrão antes da implantação. Se quiser um endereço mais fácil de memorizar, troque por um endereço vanity antes de implantar.

## Passo a passo

### 1. Escolha a rede e conecte a carteira

Abra a [página de criação de token](https://www.gtokentool.com/tokenfactory?chainId=56) e escolha a rede no menu do topo. Você também pode abrir a rede direto pela barra de endereços, com `?chainId=`.

Clique em “Conectar carteira” no canto superior direito, escolha **Injected** na janela (carteira de extensão do navegador, como a MetaMask) e confirme que a rede da carteira é a mesma da página.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Escolha a rede no menu do topo</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

### 2. Escolha o token padrão e preencha as informações

Em “Escolher o tipo de token”, clique em **Token padrão** e preencha os dados básicos:

* **Nome do token**: o nome completo, que aparece na carteira e nos sites de cotação, por exemplo `GToken Exemplo`.
* **Símbolo**: a abreviação, por exemplo `GTD`, normalmente de 3 a 5 letras maiúsculas.
* **Decimais**: quantas casas depois da vírgula, 18 por padrão; 18 é o valor de melhor compatibilidade.
* **Oferta total**: quanto será cunhado de uma vez para o endereço do proprietário na implantação.
* **Endereço do proprietário**: por padrão, a carteira conectada; aceita outro endereço.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Preencha as informações do token</p></figcaption></figure>

### 3. Confira a taxa e implante

Role a página até a área “Implantar”:

* O **endereço do contrato** já vem gerado e pode ser usado como está. Se quiser algo mais fácil de lembrar, clique em “Quer um endereço vanity?” e troque.
* Confirme se “Taxa de serviço de implantação” corresponde à rede escolhida. A taxa de rede da carteira é cobrada à parte e vale o que aparecer na hora de assinar.

Clique em “Criar token”, confira rede, taxa da plataforma e Gas na sua carteira e confirme a transação. Aguarde a confirmação on-chain. Se a carteira ainda não estiver conectada, o botão pede a conexão antes.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Confira a taxa da plataforma e clique em “Criar token”</p></figcaption></figure>

### 4. Depois da implantação

Confirmada a transação, a página mostra o endereço do novo contrato e o atalho “Gestão de tokens”, onde ficam as operações seguintes, como renomear e cunhar mais.

Copie o endereço do contrato e busque no explorador de blocos da rede para ver o token e a transação de implantação. O token novo não aparece sozinho na lista de ativos da carteira: use “Adicionar token / Importar token” e cole o endereço do contrato.

## Resultado e cuidados

* A implantação está concluída quando a página mostra o endereço do contrato e ele aparece no explorador de blocos da rede certa.
* A taxa de implantação da plataforma depende da rede e do tipo de token; o Gas on-chain é à parte. O valor final é o da tela de confirmação da carteira.
* Nome, símbolo, decimais, oferta total e endereço do contrato não mudam depois de gravados no contrato — confira antes de preencher.
* Implantação que falha não gera cobrança: se algum parâmetro estiver errado, o aviso aparece antes da assinatura e a transação nem é enviada.
* Emitir é só o primeiro passo. Para o token poder ser comprado e vendido, você ainda precisa criar o pool e adicionar liquidez.

## Perguntas frequentes

### Q: Quanto custa emitir um token padrão na BSC?

**A:** A taxa de implantação da plataforma é de 0.05 BNB, e o Gas on-chain é cobrado à parte; o total aparece na tela de confirmação da carteira. Os custos das outras redes estão em [Suporte a múltiplas redes](../evm/start/duo-lian-zhi-chi.md).

### Q: Como preencher decimais e oferta total?

**A:** Na grande maioria dos tokens, use 18 decimais, que é o que carteiras, DEXs e exchanges esperam. A oferta total segue o seu plano. Nenhum dos dois muda depois da implantação.

### Q: Se a implantação falhar, a plataforma cobra?

**A:** Não. Parâmetros com problema são avisados antes da assinatura e a transação não é enviada.

### Q: Já dá para negociar logo depois de criar?

**A:** Não. O token padrão apenas fica implantado; para negociar, é preciso criar um pool de liquidez no DEX.

### Q: Como colocar foto e logo, ou abrir o código-fonte?

**A:** Para a foto, veja [Adicionar logo ao token](../dai-bi-zen-me-shang-tou-xiang-logo.md); para a verificação do código, veja [Código-fonte aberto do contrato](open-source.md).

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

