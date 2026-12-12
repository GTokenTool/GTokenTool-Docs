---
description: "Token com juros compostos: o saldo em carteira cresce com juros compostos diários. Implantação na BSC por 0.05 BNB"
---

# Token com juros compostos

O token com juros compostos faz o saldo que você segura crescer continuamente a uma taxa diária, durante o período configurado: o saldo aumenta sozinho com o tempo, para no fim do prazo e fica no valor final, sem voltar ao principal.

## Tutorial em vídeo

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

É o tipo certo para projetos com incentivo claro ao holding de longo prazo. Os parâmetros de juros podem ser definidos já na implantação ou ativados depois, no painel do token; a partir do momento em que os juros começam, os parâmetros ficam travados.

## Preparação

1. Uma carteira EVM: MetaMask ou qualquer carteira de navegador que suporte a rede de destino. Passo a passo em [Instalar a carteira MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Custo: na BSC, a taxa de implantação do token com juros compostos é de **0.05 BNB**. Nas outras redes, vale o que a página de criação mostra. O Gas on-chain é à parte.
3. Informações do token: nome, símbolo, decimais (padrão 18) e oferta total. Decimais e oferta total não mudam depois de gravados no contrato.
4. Carteira de marketing: o endereço que recebe o imposto de marketing. Dá para clicar em “Usar carteira atual” e preencher na hora.
5. Parâmetros dos juros: taxa diária, data de início da vigência e número de dias. Sem ativar, o token não rende nada depois da implantação.

## Passo a passo

### 1. Escolha a rede e conecte a carteira

Abra a [página de criação](https://www.gtokentool.com/tokenfactory?chainId=56), escolha a rede no menu do topo, clique em “Conectar carteira” no canto superior direito e selecione **Injected** (carteira de extensão do navegador, como a MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Escolha a rede no menu do topo</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Na conexão, escolha Injected</p></figcaption></figure>

### 2. Escolha juros compostos e preencha os dados básicos

Em “Escolher o tipo de token”, clique em **Com juros compostos** e preencha nome, símbolo, decimais, oferta total e o endereço da carteira de marketing.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Escolha juros compostos e preencha os dados básicos</p></figcaption></figure>

### 3. Configure os juros e os impostos

Em “Opções de função”, ligue “Configuração de juros”: informe a taxa diária, a data de início da vigência e o número de dias. Ao fim do prazo, o saldo para de crescer e permanece no valor final.

Depois configure, se quiser, imposto de compra e venda, retorno de marketing e os demais parâmetros. Tokens com juros têm uma lógica de negociação mais complexa, e o Gas também é maior que no token padrão.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Configure os parâmetros dos juros e os impostos</p></figcaption></figure>

### 4. Confira a taxa e implante

Confirme se a taxa de serviço de implantação é de **0.05 BNB**; a taxa de rede da carteira é cobrada à parte. Clique em “Criar token”, confira rede, taxa da plataforma e Gas na carteira e aguarde a confirmação.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Confira a taxa da plataforma e clique em “Criar token”</p></figcaption></figure>

### 5. Depois da implantação

A página mostra o endereço do contrato e o atalho “Gestão de tokens”. Para o token poder ser comprado e vendido, ainda é preciso adicionar liquidez na ferramenta de criação de pool.

## Resultado e cuidados

* Antes de iniciar os juros, os parâmetros podem ser alterados; depois de iniciados, ficam travados e não mudam mais.
* Desligar os juros apenas interrompe o rendimento; é possível religar depois.
* Ao fim do prazo, o saldo para de crescer e fica no valor final, sem voltar ao principal.
* Se você não ativar os juros na implantação, dá para configurá-los depois no painel do token.
* Contratos com juros têm Gas mais alto e não combinam com negociação frequente em chains caras.

## Perguntas frequentes

### Q: Dá para mudar a taxa depois que os juros começam?

**A:** Não. Antes de iniciar, dá para alterar; depois de iniciados, os parâmetros ficam travados.

### Q: O que acontece se eu desligar os juros?

**A:** Só o rendimento para; o saldo fica no valor atual e dá para religar depois.

### Q: O que acontece ao fim do prazo?

**A:** O crescimento para, o saldo permanece no valor final e não volta ao principal.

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

