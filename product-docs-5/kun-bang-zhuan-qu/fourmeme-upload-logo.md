---
description: Envie o logo primeiro no Four.meme, que devolve um link static, e cole esse link na área Four do GTokenTool.
---

# Upload de logo FOURMEME

A área FOUR do GTokenTool não armazena imagens. O logo precisa subir antes no Four.meme (ou em outro serviço de imagens público), de onde sai um link como `https://static.four.meme/...`; esse link é o que você cola na URL do logo na área FOUR.

## Antes de começar

1. Um arquivo de logo: JPG / PNG / GIF / SVG, de preferência até 1 MB.
2. Um navegador com acesso à página de criação do Four.meme.
3. Uma carteira na BSC ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
4. A área FOUR do GTokenTool: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Passo a passo

### 1. Envie a imagem no Four.meme e copie o link static

Abra a página de criação do Four.meme e envie o logo. Depois aperte F12 para abrir as ferramentas de desenvolvedor do navegador, vá à aba Network (Rede), filtre por `static.four.meme` e copie o endereço da imagem que volta do upload.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Depois do upload no Four.meme, o link static.four.meme aparece na aba Network</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>Copie o link da imagem</p></figcaption></figure>

A página do Four.meme pode mudar de layout; o que importa é ter um link de imagem que abra direto numa janela anônima.

### 2. Cole o link na área FOUR e siga com a criação

Abra a [área FOUR](https://www.gtokentool.com/bundle) e, em “Informações do token → URL do logo”, cole o link na caixa “Colar link da imagem”.

Confirme que a prévia à esquerda carrega, preencha nome, símbolo e descrição, e siga o [tutorial de criar token na FOUR e comprar em bundle](four-create-and-buy.md) para concluir a criação.

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>Cole o link static.four.meme na URL do logo da área FOUR</p></figcaption></figure>

## Resultado e cuidados

* A imagem fica no Four.meme ou no serviço de imagens que você escolher, não no GTokenTool; o GTokenTool só leva o link para os parâmetros de criação.
* O link precisa ser um endereço `https://` acessível publicamente. `blob:`, caminho de arquivo local e link que exige login não funcionam.
* Links `static.four.meme` são os mais confiáveis; com outro serviço de imagens, confira antes se a janela anônima abre o link direto.
* De preferência, imagens de até 1 MB, nos formatos JPG / PNG / GIF / SVG.
* Confira a prévia mais uma vez antes de enviar; depois da criação, trocar o logo pode esbarrar nas regras do Four.meme.

## Perguntas frequentes

### P: Onde envio o logo?

**R:** Envie na página de criação do Four.meme e pegue o link `static.four.meme` como no passo 1. Também dá para usar outro serviço de imagens público, desde que o link abra direto.

### P: Qual formato o link precisa ter?

**R:** O recomendado é `https://static.four.meme/...`; outros links `https://` de imagem também servem, mas precisam ser públicos.

### P: Colei o link e a prévia não aparece?

**R:** Confirme se o link abre numa janela anônima e se não é `blob:` nem caminho local. Se não abrir, envie a imagem de novo e copie o novo link.

### P: Qual o tamanho ideal da imagem?

**R:** De preferência até 1 MB. Imagem quadrada dá o melhor resultado visual; os formatos aceitos são JPG / PNG / GIF / SVG.

### P: Dá para trocar o logo depois de criar?

**R:** Depende das regras do Four.meme e de o contrato do token permitir atualizar metadados. Confira a prévia antes de enviar para não precisar mudar depois.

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
