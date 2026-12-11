---
description: "Passo a passo na ordem da tela para criar um NFT na Solana: conectar a carteira, enviar a imagem, preencher os dados, definir autoridades e confirmar."
hidden: true
---

# Como criar NFT na Solana

Esta página segue a ordem da tela de criação para mostrar como criar um NFT na Solana com o GTokenTool: conectar a carteira, escolher o modo NFT, enviar a imagem, preencher os dados, definir as autoridades e confirmar. Cada etapa vem com captura de tela, para quem está fazendo isso pela primeira vez.

O recurso é o mesmo de [Criar NFT Solana](mint-nft.md), que tem vídeo de demonstração.

## Preparação

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. A taxa de serviço da plataforma é de 0.05 SOL. Somando aluguel de conta, taxa de rede e outras despesas, a carteira precisa de mais que isso. O valor final é o que aparece na página antes de enviar.
3. Uma VPN (ou acelerador de rede) para manter a conexão estável.
4. A imagem do NFT (que vai como logo) e as informações dele.
5. Se for operar pelo celular, use a Phantom ou a OKX Web3. Não use a carteira TP (TokenPocket): ela não consegue subir o logo.

## Passo a passo

### 1. Conecte a Phantom

Abra a página de emissão em [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken), clique em “Conectar carteira” e escolha **Main** (mainnet) no seletor de rede. As imagens abaixo foram feitas na testnet; na criação real, escolha Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>Clicar em conectar carteira e escolher a rede</p></figcaption></figure>

Ao clicar em “Conectar carteira”, abre uma janela para escolher a carteira. Selecione a Phantom e confirme a conexão nela. A carteira precisa ter SOL suficiente para a taxa de 0.05 SOL e para aluguel de conta, taxa de rede e outras despesas; o valor exato aparece na página antes de enviar.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Escolher a Phantom</p></figcaption></figure>

Quando a conexão dá certo, o endereço da carteira aparece no canto superior direito.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>Endereço da carteira no canto superior direito</p></figcaption></figure>

### 2. Escolha o modo NFT

Abra a lista “Modo de token” e escolha “NFT”. A página passa a mostrar os campos de NFT.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>Escolher o modo NFT</p></figcaption></figure>

### 3. Envie a imagem do NFT

Clique na área do logo e escolha a imagem que será o NFT. A página recomenda 1000×1000 pixels e aceita png, jpg e gif. Se o upload não funcionar, troque de rede e tente de novo. Quando o envio termina, a imagem e o nome do arquivo aparecem na área de upload.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>Enviar a imagem do NFT</p></figcaption></figure>

### 4. Preencha as informações do NFT

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>Preencher as informações do NFT</p></figcaption></figure>

**Nome do NFT**: o nome, com até 32 caracteres.

**Símbolo do NFT**: a abreviação, com até 10 caracteres.

**Descrição do NFT**: uma apresentação do NFT.

### 5. Preencha os dados opcionais

Tudo aqui é opcional; o que não for usado pode ficar em branco:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>Preencher os dados opcionais</p></figcaption></figure>

**Site**: link do site do projeto.

**Telegram**: link do Telegram.

**Twitter**: link do Twitter (X).

**Discord**: link do Discord.

**Tags**: até 5. Digite o conteúdo e clique em “Adicionar”; as tags que não servirem podem ser removidas.

### 6. Configure as opções avançadas (opcional)

Com a chave “Opções avançadas” ligada, você decide se abre mão destas autoridades na criação:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>Opções avançadas</p></figcaption></figure>

**Renunciar à autoridade de atualização**: depois disso não dá mais para alterar os metadados do NFT (nome, símbolo, imagem etc.).

**Renunciar à autoridade de congelamento**: depois disso não dá mais para congelar os tokens que estão nas carteiras dos holders.

### 7. Clique em “Confirmar” para concluir

Confira tudo, clique em “Confirmar” e confirme o pagamento na janela da carteira. Quando a criação termina, a página abre o aviso “Token criado com sucesso” com o endereço do contrato, que pode ser copiado.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>Criação concluída, com o endereço do contrato em exibição</p></figcaption></figure>

## Resultado e cuidados

* O NFT está criado quando o aviso “Token criado com sucesso” aparece com o endereço do contrato. Dá para buscar esse endereço no explorador da Solana, em [https://solscan.io](https://solscan.io).
* Renunciar a uma autoridade não tem volta; pense bem antes de criar.
* Se a imagem ou o nome ainda não aparecerem na carteira, normalmente é atraso da atualização das informações: confira primeiro no explorador de blocos.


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
