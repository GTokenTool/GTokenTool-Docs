---
description: "Crie um NFT na Solana: escolha o modo NFT, envie a imagem, preencha nome e descrição e defina as autoridades."
---

# Criar NFT Solana

A criação de NFT do GTokenTool serve para cunhar NFTs na Solana: envie a imagem, preencha nome, símbolo e descrição e confirme — o resultado é um item digital único on-chain. A ferramenta segue o padrão oficial Metaplex, então você não precisa entender os detalhes do protocolo nem escrever código.

Serve para artistas digitais publicarem obras, projetos criarem ingressos ou cartões de membro em NFT e usuários comuns cunharem sua própria lembrança on-chain. Se você prefere um passo a passo com capturas de cada tela, veja [Como criar NFT na Solana](solana-mint-nft.md).

## Tutorial em vídeo

{% embed url="https://youtu.be/Ld5lywJEUQw?si=qwP-sdUb3izH-Psy" %}

## Preparação

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. A taxa de serviço da plataforma é de 0.05 SOL. Somando aluguel de conta, taxa de rede e outras despesas, a carteira precisa de mais que isso — em geral cerca de 0.07 SOL. O valor final é o que aparece na página antes de enviar.
3. Uma VPN (ou acelerador de rede) para manter a conexão estável.
4. A imagem do NFT (que vai como logo) e as informações dele.
5. Se for operar pelo celular, use a Phantom ou a OKX Web3. Não use a carteira TP (TokenPocket): ela não consegue subir o logo.

## Passo a passo

### 1. Conecte a Phantom

Abra a página de emissão: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Clique em “Conectar carteira”, confirme a conexão na carteira e escolha **Main** (mainnet) no seletor de rede. As imagens abaixo foram feitas na testnet; na criação real, escolha Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Conectar a carteira e escolher a mainnet</p></figcaption></figure>

### 2. Escolha o modo NFT e preencha os dados

Em “Modo de token”, escolha “NFT” e a página passa a mostrar os campos de NFT. Envie a imagem e preencha:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>Escolher o modo NFT</p></figcaption></figure>

**Nome do NFT**: o nome, com até 32 caracteres.

**Símbolo do NFT**: a abreviação, com até 10 caracteres.

**Descrição do NFT**: uma apresentação do NFT.

### 3. Adicione os contatos (opcional)

Para mostrar os links do projeto, ative a chave “`Adicionar contatos`” e preencha apenas o que quiser.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>Adicionar contatos</p></figcaption></figure>

**Site**: link do site do projeto.

**Telegram**: link do Telegram.

**Twitter**: link do Twitter (X).

**Discord**: link do Discord.

### 4. Configure as opções avançadas (opcional)

Com as opções avançadas abertas, você decide se abre mão destas autoridades na criação:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Configuração de autoridades</p></figcaption></figure>

* **Renunciar à autoridade de atualização**: depois disso não dá mais para alterar os metadados do NFT (nome, símbolo, imagem etc.).
* **Renunciar à autoridade de congelamento**: depois disso não dá mais para congelar os tokens que estão nas carteiras dos holders.
* **Renunciar à autoridade de mintagem**: depois disso não dá mais para cunhar novas unidades.

### 5. Clique em “Confirm” para criar o NFT

Confira tudo e clique em “`Confirm`”. A carteira vai pedir a confirmação da transação: clique em “`Confirm`” nela para pagar a taxa e concluir a criação.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Confirmação na carteira</p></figcaption></figure>

### 6. Veja as informações do NFT

Quando a criação termina, a página mostra o endereço do contrato do NFT, que pode ser copiado.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Endereço do contrato em exibição</p></figcaption></figure>

Depois, você pode ir em “`Gerenciar tokens`” e encontrar o NFT recém-criado na lista de NFT para seguir com a gestão; também dá para buscar pelo endereço do contrato na barra de pesquisa no topo. E pode buscar o endereço no explorador da Solana, em [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>Informações do token no explorador de blocos</p></figcaption></figure>

## Resultado e cuidados

* A criação está concluída quando a página mostra o endereço do contrato e ele aparece na lista de NFT em “Gerenciar tokens” ou na Solscan.
* Renunciar a uma autoridade não tem volta; pense bem antes de criar.

## Perguntas frequentes

### Q: Preciso abrir o código do contrato para criar um NFT na Solana?

**A:** Não. Um token na Solana é uma conta criada a partir do contrato oficial já publicado — todos os tokens SPL usam o mesmo contrato.

### Q: Por que a carteira mostra um token desconhecido ou sem imagem depois da criação?

**A:** A Phantom às vezes demora para atualizar as informações, e o logo e o nome levam um tempo para aparecer. Enquanto isso, busque o endereço do contrato no explorador da Solana.

### Q: Enviar a imagem é cobrado?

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
