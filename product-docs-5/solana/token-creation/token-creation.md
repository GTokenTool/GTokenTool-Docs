---
description: Emita um token SPL na Solana em um clique, sem escrever código, com a opção de gerar um endereço vanity para o contrato.
---

# Emissão Solana com um clique (endereço vanity)

A ferramenta de emissão do GTokenTool transforma a criação de um token SPL em um formulário visual: você preenche nome, símbolo, decimais e oferta total, envia o logo e confirma — o token vai para a Solana sem nenhuma linha de código. A ferramenta também gera endereços de contrato vanity e permite escolher, já na criação, se você abre mão das autoridades de atualização, congelamento e mintagem.

Esta página trata do token SPL padrão. Se você quer um token com taxa de transferência, veja [Token SPL Token-2022 com taxa de transferência](token-2022-creation.md).

## Tutorial em vídeo

{% embed url="https://youtu.be/mn9crkzC3vs?si=t8B6hd5b8YZ32Qix" %}

## Preparação

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. A taxa de serviço da plataforma é de 0.05 SOL. Somando aluguel de conta, taxa de rede e outras despesas, a carteira precisa de mais que isso: em geral cerca de 0.07 SOL ou mais. O valor final é o que aparece na página antes de enviar.
3. Uma VPN (ou acelerador de rede) para manter a conexão estável.
4. O logo do token e as informações dele: nome, símbolo, oferta total, descrição e links sociais.
5. Se for emitir pelo celular, use a Phantom ou a OKX Web3. Não use a carteira TP (TokenPocket): ela não consegue subir o logo.

## Passo a passo

### 1. Conecte a carteira Phantom

Abra a página de emissão: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Clique em “Conectar carteira”, confirme a conexão na carteira e escolha **Main** (mainnet) no seletor de rede. Quando a conexão dá certo, o endereço da carteira aparece no canto superior direito. As imagens abaixo foram feitas na testnet; na emissão real, escolha Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Conectar a carteira</p></figcaption></figure>

### 2. Escolha o modo de emissão, preencha os dados e envie o logo

Primeiro escolha o modo em “Modo de token” (aqui vamos criar um token SPL padrão, então selecione “Token padrão”) e depois preencha os dados:

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Preencher as informações do token</p></figcaption></figure>

**Nome do token**: o nome completo (por exemplo, GTokenTool). Aceita inglês, chinês ou a mistura dos dois, com até 32 caracteres.

**Símbolo do token**: a abreviação, ou seja, o ticker (por exemplo, GTT). Aceita inglês, chinês ou a mistura dos dois, com até 10 caracteres.

**Decimais**: definem até que fração o token pode ser dividido. Em tokens SPL o máximo é 9; o mais comum é 6 (tokens de utilidade) e 9 (aplicações de alta precisão), e 0 costuma ser usado em NFT. A tabela abaixo serve de referência:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Referência de decimais</p></figcaption></figure>

**Oferta total**: quanto será emitido. O limite depende dos decimais: com 9 decimais o máximo é 10 bilhões, com 8 é 100 bilhões, e assim por diante.

**Descrição (opcional)**: um resumo do token.

**Logo**: a imagem do token, que aparece na carteira e em outros lugares. O arquivo não pode passar de 2 MB.

### 3. Adicione os contatos (opcional)

Para mostrar os links do projeto, ative a chave “`Adicionar contatos`” e preencha apenas o que quiser — o resto pode ficar em branco.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Adicionar contatos</p></figcaption></figure>

**Site**: link do site do projeto.

**Telegram**: link do Telegram.

**Twitter**: link do Twitter (X).

**Discord**: link do Discord.

### 4. Opções avançadas (opcional)

**Contrato vanity**: se quiser um endereço de contrato com um padrão à sua escolha, gere um endereço vanity e use ele na criação.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Gerar contrato vanity</p></figcaption></figure>

**Autoridades**: é aqui que você decide se abre mão das autoridades de atualização, congelamento e mintagem, e se o token será mintado para outro endereço.

* **Renunciar à autoridade de atualização**: depois disso não dá mais para alterar os metadados do token (nome, símbolo, logo etc.).
* **Renunciar à autoridade de congelamento**: depois disso não dá mais para congelar os tokens que estão nas carteiras dos holders.
* **Renunciar à autoridade de mintagem**: depois disso não dá mais para mintar tokens novos e a oferta total fica travada. Renunciar à mintagem costuma deixar os investidores mais tranquilos.
* **Mintar para um endereço específico**: o token é mintado para o endereço que você informar, em vez da carteira que fez a emissão.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Configurações avançadas</p></figcaption></figure>

{% hint style="warning" %}
Renunciar a uma autoridade não tem volta. Se depois você pretende adicionar liquidez na Raydium, é preciso renunciar às autoridades de congelamento e de mintagem; a de atualização fica a seu critério, mas, uma vez renunciada, os metadados não mudam mais.
{% endhint %}

### 5. Clique em “Confirm” para criar o token

Confira tudo e clique em “`Confirm`”. A carteira vai pedir a confirmação da transação: clique em “`Confirm`” nela para pagar a taxa e concluir a criação.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Confirmação na carteira</p></figcaption></figure>

### 6. Veja as informações do token

Quando a criação termina, a página mostra um aviso com o endereço do token — copie e guarde. Você também pode buscar esse endereço no explorador da Solana, em [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Informações do token no explorador de blocos</p></figcaption></figure>

## Resultado e cuidados

* A criação está concluída quando a página mostra o endereço do token e ele aparece na Solscan. Depois é só criar o pool de liquidez para o token poder ser negociado.
* É normal a carteira mostrar “token desconhecido” ou ficar sem logo por um tempo: em geral é só atraso na atualização das informações da carteira, como explicado nas perguntas abaixo.
* Renunciar às autoridades de atualização, congelamento e mintagem é irreversível. Se você ainda pretende mintar mais tokens, mantenha a autoridade de mintagem na criação.

## Perguntas frequentes

### Q: Preciso abrir o código do contrato para emitir na Solana?

**A:** Não. Um token na Solana é uma conta criada a partir do contrato oficial já publicado — todos os tokens SPL usam o mesmo contrato.

### Q: Por que a carteira mostra um token desconhecido ou sem logo depois da emissão?

**A:** A Phantom às vezes demora para atualizar as informações, e o logo e o nome levam um tempo para aparecer. Enquanto isso, busque o endereço do token no explorador da Solana.

### Q: Quando faz sentido renunciar às autoridades?

**A:** Tokens que vão receber liquidez na Raydium precisam renunciar às autoridades de congelamento e de mintagem. Já a autoridade de atualização dos metadados é opcional — renunciando, os metadados não mudam mais.

### Q: Enviar o logo é cobrado?

**A:** Não. A plataforma usa armazenamento IPFS e o upload é gratuito.

### Q: O logo do token sumiu. O que fazer?

**A:** Pode ser que o token não atenda aos requisitos de exibição da carteira. Para o logo aparecer para os usuários, o token precisa estar listado no CoinGecko ou na Birdeye.so. Por uma questão de eficiência e de recursos, a Phantom não exibe o logo de todos os tokens — tokens novos, com TVL baixo ou market cap baixo são os casos mais comuns.

### Q: O que é o símbolo do token?

**A:** É a identificação curta do token, normalmente algumas letras maiúsculas, como SOL ou USDC. Corresponde ao campo “Símbolo do token” na página de criação.

### Q: O que são os decimais e o que eu preencho?

**A:** Os decimais definem até que fração o token pode ser dividido. Em tokens SPL o máximo é 9; o mais comum é 6 (tokens de utilidade) e 9 (aplicações de alta precisão), e 0 costuma ser usado em NFT.

### Q: Por que renunciar à autoridade de atualização dos metadados?

**A:** Com a renúncia, as características básicas do token (nome, símbolo, imagem etc.) não podem mais ser alteradas. É uma forma de dar transparência ao projeto e mostrar que as informações do token não serão mexidas.

### Q: O que é renunciar à autoridade de congelamento?

**A:** Depois da renúncia, o criador não consegue mais congelar nem descongelar os tokens de nenhum holder, o que aumenta a confiança no token.

### Q: O que é renunciar à autoridade de mintagem?

**A:** Depois da renúncia, não há mais emissão: a oferta fica travada, o que evita inflação.

### Q: Como garantir a segurança do token que criei?

**A:** A ferramenta de criação do GTokenTool segue as práticas de segurança padrão da rede Solana. O ponto principal é proteger a sua chave privada e nunca compartilhá-la com terceiros em quem você não confia.

### Q: Quanto tempo leva para criar o token?

**A:** Normalmente alguns minutos. Depois de enviar as informações e pagar a taxa, o token entra em vigor na rede Solana quase na hora.

### Q: Dá para mintar mais tokens SPL depois?

**A:** Dá, desde que você tenha mantido a autoridade de mintagem na criação. Se renunciou a ela, não há mais como mintar.

### Q: E se faltar SOL para o Gas?

**A:** A taxa de serviço da plataforma é de 0.05 SOL. A criação do token e das contas relacionadas ainda cobra aluguel de conta e taxa de rede, o que pode somar cerca de 0.13 SOL. Garanta saldo suficiente na carteira — não é um preço fechado, o valor final é o que aparece antes de enviar.

### Q: Por que não consigo transferir o token?

**A:** O destinatário precisa criar antes a Token Account associada (com `spl-token create-account`, por exemplo).

### Q: Renunciei a uma autoridade sem querer. Tem como voltar?

**A:** Não. A renúncia é definitiva. Se você destruir a autoridade de mintagem (mint authority) por engano, por exemplo, não há mais como mintar — então planeje bem antes de operar.

### Q: Quero ver o ícone e as informações do token no CoinMarketCap. O que fazer?

**A:** É preciso subir os metadados do token via Metaplex.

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
