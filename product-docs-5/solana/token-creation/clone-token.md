---
description: Informe o contrato de um token existente, deixe a ferramenta ler os dados, ajuste o que quiser e crie um token novo e independente em um clique.
---

# Clonar token Solana

A ferramenta de clone do GTokenTool lê os parâmetros de um token Solana existente (nome, símbolo, decimais, oferta total, descrição, logo etc.) e preenche o formulário de criação com eles. Você ajusta o que quiser, cria um token novo em um clique, sem escrever código e sem o risco de errar campo por campo na mão.

O resultado é um token novo e independente: o contrato é diferente do original e os dois não têm nenhuma ligação on-chain. É útil para projetos e desenvolvedores que querem lançar rápido um token do mesmo tipo ou fazer protótipo e testes.

## Tutorial em vídeo

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Preparação

1. Um computador ou celular.
2. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. A taxa de serviço da plataforma é de 0.05 SOL. Somando aluguel de conta, taxa de rede e outras despesas, a carteira precisa de mais que isso — em geral cerca de 0.15 SOL. O valor final é o que aparece na página antes de enviar.
4. O endereço do contrato do token a clonar (um endereço de token Solana válido).
5. Conexão estável. Se a operação falhar, tente uma rede melhor ou ligue a VPN no modo global.

## Passo a passo

### 1. Conecte a carteira

Abra a página de clone: [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

No canto superior direito dá para trocar o idioma. Escolha a rede **Main**, clique em conectar carteira e confirme na carteira. As imagens abaixo foram feitas na testnet; na operação real, escolha Main.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>Conectar a carteira e escolher a rede</p></figcaption></figure>

### 2. Informe o contrato do token a clonar

Cole o endereço do contrato no campo.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>Informar o endereço do token</p></figcaption></figure>

Se você ainda não tem o endereço, dá para encontrá-lo em plataformas de cotação ou direto on-chain. Veja onde ele aparece em algumas das mais usadas:

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>Página da AVE</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Página da Dexscreener</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>Página da GMGN</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>Página da PUMP</p></figcaption></figure>

### 3. Veja os dados lidos

Depois de informar o endereço, a ferramenta lê o token original e preenche o formulário automaticamente: nome, símbolo, decimais, oferta total, descrição e logo. Antes de seguir, confirme que é o token que você quer clonar.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Conferir as informações do token</p></figcaption></figure>

### 4. Ajuste os dados do clone e as autoridades

Altere o que precisar — por exemplo, trocar o nome ou enviar um logo novo (recomendado 1000×1000 pixels, em png, jpg ou gif; se o upload não funcionar, troque de rede). O que não precisa mudar fica como está.

Depois, defina nas autoridades se você abre mão das autoridades de atualização, congelamento e mintagem. O significado de cada uma é o mesmo da emissão comum; veja “Opções avançadas” em [Emissão Solana com um clique](token-creation.md).

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Alterar as informações do token</p></figcaption></figure>

### 5. Envie e conclua o clone

Confira tudo e envie. Quando a carteira pedir a confirmação, clique em “`Confirm`”. No fim, a página mostra um aviso com o endereço do token novo.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Confirmação na carteira</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>Endereço do contrato do token</p></figcaption></figure>

## Resultado e cuidados

* O clone está pronto quando o aviso mostra o endereço do token novo e ele aparece em “Gerenciar tokens”.
* O contrato do token novo é diferente do original: é um token totalmente independente.
* Renunciar a uma autoridade não tem volta; confira as autoridades antes de enviar.

## Perguntas frequentes

### Q: O contrato (CA) do token clonado é o mesmo?

**A:** Não. Na Solana, o contrato de cada token (Mint Address) é gerado a partir de um par de chaves específico e é único. Mesmo com metadados idênticos, o clone tem um endereço novo e é um projeto independente, sem qualquer vínculo de ativos on-chain com o original.

### Q: Quanto custa clonar um token?

**A:** A cobrança é a mesma da criação comum: 0.05 SOL de taxa de serviço. Além disso há a taxa de rede da Solana e o aluguel de conta, então a carteira precisa de mais que 0.05 SOL. O valor final é o que aparece na página antes de enviar.

### Q: Dá para clonar um token Token-2022?

**A:** Dá. A ferramenta copia principalmente os metadados do token SPL, e tokens Token-2022 também são aceitos.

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
