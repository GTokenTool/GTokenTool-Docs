---
description: Crie um token Token-2022 com taxa de transferência sem escrever código, com taxa, teto de cobrança e endereço de retirada personalizáveis.
---

# Token SPL Token-2022 com taxa de transferência

O Token-2022 é a nova geração de padrão de token da Solana. Diferente de um token SPL comum, ele permite definir uma “taxa de transferência” no próprio contrato: a cada transferência, uma parte é descontada automaticamente conforme a alíquota que você definiu, e depois o endereço de retirada resgata esse valor, que pode ir para dividendos do projeto, recompra ou marketing. O GTokenTool transforma essas configurações em um formulário visual, sem precisar escrever código.

Se você só quer um token comum, sem taxa, veja [Emissão Solana com um clique](token-creation.md); para saber como retirar a taxa, veja [Retirar as taxas do SPL Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).

## Tutorial em vídeo

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## Preparação

1. Um computador ou celular.
2. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. A taxa de serviço da plataforma é de 0.05 SOL. Somando aluguel de conta, taxa de rede e outras despesas, a carteira precisa de mais que isso — em geral cerca de 0.07 SOL. O valor final é o que aparece na página antes de enviar.
4. Uma VPN (ou acelerador de rede) para manter a conexão estável.

## Passo a passo

### 1. Conecte a carteira Phantom

Abra a página de emissão: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Clique em “Conectar carteira”, confirme a conexão na carteira e escolha **Main** (mainnet) no seletor de rede. As imagens abaixo foram feitas na testnet; na criação real, escolha Main.

<figure><img src="../../.gitbook/assets/en-soltok-connect-modal.png" alt=""><figcaption><p>Escolher a carteira e conectar a mainnet</p></figcaption></figure>

### 2. Escolha o modo de token, preencha os dados e a taxa

Primeiro escolha “Token com taxa” em “Modo de token” e depois preencha os dados básicos:

<figure><img src="../../.gitbook/assets/en-soltok-fee-basic-info.png" alt=""><figcaption><p>Preencher as informações do token</p></figcaption></figure>

**Nome do token**: o nome completo (por exemplo, GTOKENTOOL). Aceita inglês, chinês ou a mistura dos dois, com até 32 caracteres.

**Símbolo do token**: a abreviação (por exemplo, GTOKEN). Aceita inglês, chinês ou a mistura dos dois, com até 10 caracteres.

**Decimais**: quantas casas depois da vírgula, 9 por padrão. Os decimais definem o teto da oferta total.

**Oferta total**: quanto será emitido. Com 9 decimais o máximo é 10 bilhões, com 8 é 100 bilhões, e assim por diante.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Referência de parâmetros</p></figcaption></figure>

**Descrição (opcional)**: um resumo do token.

**Logo**: a imagem do token, que aparece na carteira e em outros lugares. O arquivo não pode passar de 2 MB.

Agora preencha as configurações da taxa:

<figure><img src="../../.gitbook/assets/en-soltok-fee-rate.png" alt=""><figcaption><p>Configuração da alíquota de transferência</p></figcaption></figure>

**Alíquota de transferência**: o percentual de taxa cobrado em cada transação ou transferência.

**Taxa máxima**: o teto de taxa cobrado em uma única transferência ou transação. Se ficar em branco, o padrão é a oferta total.

**Endereço do proprietário**: o endereço que controla todas as autoridades do token. Por padrão, a carteira conectada.

**Endereço da carteira de retirada**: o endereço autorizado a retirar a taxa gerada pelo token. Por padrão, a carteira conectada.

### 3. Adicione os contatos (opcional)

Para mostrar os links do projeto, ative a chave “`Adicionar contatos`” e preencha apenas o que quiser.

<figure><img src="../../.gitbook/assets/en-soltok-fee-rate-off.png" alt=""><figcaption><p>Adicionar contatos</p></figcaption></figure>

**Site**: link do site do projeto.

**Telegram**: link do Telegram.

**Twitter**: link do Twitter (X).

**Discord**: link do Discord.

### 4. Configurações avançadas (opcional)

{% hint style="warning" %}
Se você não conhece os recursos abaixo, não preencha nem altere nada: mantenha o padrão.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltok-fee-advanced-settings.png" alt=""><figcaption><p>Configurações avançadas</p></figcaption></figure>

**Delegação de autoridade**: delega as autoridades do token a outro endereço, que passa a poder queimar ou transferir qualquer quantidade de tokens.

**Alíquota de juros % (0.00 - 100)**: define uma taxa de juros para o token, imitando ativos do mundo real, como títulos, e rendendo juros enquanto você mantém a posição. É preciso configurar antes a alíquota de transferência.

**Não transferível (token soulbound)**: desligado por padrão. Quando ativado, o token não pode ser transferido para outros endereços; costuma ser usado em projetos de comprovação de conquistas.

### 5. Opções avançadas: contrato vanity e autoridades (opcional)

**Contrato vanity**: se quiser um endereço de contrato com um padrão à sua escolha, gere um endereço vanity e use ele na criação.

<figure><img src="../../.gitbook/assets/en-soltok-vanity-panel.png" alt=""><figcaption><p>Gerar contrato vanity</p></figcaption></figure>

**Autoridades**: é aqui que você decide se abre mão destas autoridades na criação:

* **Renunciar à autoridade de atualização**: depois disso não dá mais para alterar os metadados do token (nome, símbolo, logo etc.).
* **Renunciar à autoridade de congelamento**: depois disso não dá mais para congelar os tokens que estão nas carteiras dos holders.
* **Renunciar à autoridade de mintagem**: depois disso não dá mais para mintar tokens novos e a oferta total fica travada. Renunciar à mintagem costuma deixar os investidores mais tranquilos.

<figure><img src="../../.gitbook/assets/en-soltok-fee-authority.png" alt=""><figcaption><p>Configuração de autoridades</p></figcaption></figure>

### 6. Clique em “Confirmar” para criar o token

Confira tudo e clique em “`Confirmar`”. A carteira vai pedir a confirmação da transação: clique em “`Confirm`” nela para pagar a taxa e concluir a criação.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Confirmação na carteira</p></figcaption></figure>

### 7. Veja o token

Quando a criação termina, a página mostra um aviso com o endereço do token e o hash da transação — copie e guarde.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Endereço do contrato e hash da transação</p></figcaption></figure>

Você também pode buscar esse endereço no explorador da Solana, em [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Informações do token no explorador de blocos</p></figcaption></figure>

## Resultado e cuidados

* A criação está concluída quando a página mostra o endereço do token e ele aparece na Solscan.
* A taxa gerada nas transferências não cai sozinha na sua conta: ela precisa ser retirada pelo endereço da carteira de retirada, como mostra [Retirar as taxas do SPL Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).
* Renunciar às autoridades de atualização, congelamento e mintagem é irreversível. Pense bem antes de criar.
* Se ficar alguma dúvida, entre no grupo oficial do Telegram: [https://t.me/gtokentool](https://t.me/gtokentool)

## Perguntas frequentes

### Q: Preciso abrir o código do contrato para emitir na Solana?

**A:** Não. Um token na Solana é uma conta criada a partir do contrato oficial já publicado — todos os tokens SPL usam o mesmo contrato.

### Q: Por que a carteira mostra um token desconhecido ou sem logo depois da emissão?

**A:** A Phantom às vezes demora para atualizar as informações, e o logo e o nome levam um tempo para aparecer. Enquanto isso, busque o endereço do token no explorador da Solana.

### Q: Enviar o logo é cobrado?

**A:** Não. A plataforma usa armazenamento IPFS e o upload é gratuito.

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
