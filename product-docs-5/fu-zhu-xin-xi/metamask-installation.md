---
description: Instale a carteira MetaMask pelo site oficial, crie ou importe a carteira, faça o backup da frase de recuperação e adicione a rede BNB Chain.
---

# Como instalar a carteira MetaMask

A MetaMask é uma carteira em extensão de navegador, compatível com Chrome, Edge, Brave e Firefox, e também tem app para celular. A chave privada e a frase de recuperação ficam só no seu dispositivo — o GTokenTool não guarda e não tem como guardar isso para você.

Este tutorial mostra a instalação do zero no navegador do computador e, no final, como adicionar a rede **BNB Chain**. As observações sobre o app de celular ficam no fim da página.

## Tutorial em vídeo

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## Antes de começar

1. Um computador com Chrome, Edge, Brave ou Firefox instalado.
2. Uns 10 minutos e um lugar **offline** para anotar a frase de recuperação (papel e caneta servem).
3. Um pouco de BNB para o Gas das operações on-chain seguintes (instalar a carteira em si é grátis).

{% hint style="warning" %}
Instale apenas pelo site oficial `metamask.io` ou pela loja oficial de extensões do navegador. Resultados de busca podem incluir extensões falsas com o mesmo nome; antes de instalar, confirme que o publisher é **metamask.io**.
{% endhint %}

## Passo a passo

### 1. Instale a extensão do navegador

Abra a [página de download do site da MetaMask](https://metamask.io/download/) e escolha o seu navegador. Também dá para buscar **MetaMask** direto na Chrome Web Store.

Confira o ícone da raposinha e o publisher `metamask.io`, clique em "Add to Chrome" → "Adicionar extensão" e, ao terminar, fixe o ícone na barra de ferramentas para abrir mais rápido depois.

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Busque MetaMask na Chrome Web Store e confirme o publisher metamask.io</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>Clique em "Add to Chrome" para instalar a extensão</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>No pop-up do navegador, clique em "Adicionar extensão"</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>Depois de instalar, fixe o ícone da MetaMask na barra de ferramentas</p></figcaption></figure>

### 2. Crie uma carteira nova ou importe a que já existe

Na primeira abertura da MetaMask, escolha:

* **Criar nova carteira**: gera uma carteira totalmente nova, ideal para o primeiro uso.
* **Importar carteira**: para quem já tem frase de recuperação ou chave privada. Digite as 12 palavras conforme o indicado e a carteira original é restaurada.

Ao criar uma carteira nova, você define uma **senha de login**. Ela serve apenas para desbloquear a MetaMask neste computador: não é a frase de recuperação nem uma senha on-chain. Se esquecer a senha, dá para reimportar a carteira com a frase de recuperação.

### 3. Faça o backup da frase de recuperação

Depois de criar a carteira, a MetaMask mostra 12 palavras em inglês: é a **frase de recuperação (Secret Recovery Phrase)**. Ela é a única credencial da carteira:

* copie em ordem no papel e guarde onde só você tenha acesso;
* não tire print, não salve em nuvem e não envie por aplicativo de mensagem;
* qualquer pessoa com essas 12 palavras consegue levar todos os ativos da carteira;
* siga a confirmação clicando nas palavras na ordem pedida e então entre na tela inicial da carteira.

{% hint style="danger" %}
Se a frase de recuperação for perdida, a carteira e os ativos não podem ser recuperados; se vazar, é como entregar a carteira para outra pessoa. O suporte do GTokenTool nunca pede sua frase de recuperação ou chave privada.
{% endhint %}

### 4. Adicione a rede BNB Chain

A MetaMask abre por padrão na rede Ethereum. Clique no seletor de rede no topo da carteira e procure **Binance Smart Chain / BNB Chain** na lista:

* se aparecer "Adicionar", clique e depois confirme em "Aprovar" no pop-up da carteira;
* se já estiver habilitada, basta selecionar.

Depois de adicionar, mude para a BNB Chain: o endereço continua o mesmo e o saldo passa a ser mostrado em BNB.

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>Clique no seletor de rede no topo da carteira</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>Encontre Binance Smart Chain na lista e clique em "Adicionar"</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>Confira os dados da rede no pop-up e clique em "Aprovar"</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Mude para a Binance Smart Chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>Depois da troca, o endereço não muda e o saldo aparece em BNB</p></figcaption></figure>

{% hint style="info" %}
Se a BNB Chain não estiver na lista de redes, clique em "Adicionar rede personalizada" e preencha:

* Nome da rede: BNB Chain
* URL do RPC: `https://bsc-dataseed.binance.org/`
* ID da chain: `56`
* Símbolo da moeda: `BNB`
* Explorador de blocos: `https://bscscan.com`

Salve e mude para essa rede.
{% endhint %}

### 5. App de celular (opcional)

No celular, busque **MetaMask** na App Store ou no Google Play, confirmando o desenvolvedor; também dá para escanear o código na página de download do site.

Celular e computador podem usar a mesma carteira: no app, escolha "Importar carteira" e digite a mesma frase de 12 palavras para ver o mesmo endereço e os mesmos ativos. Não importe a frase de recuperação no celular de outra pessoa nem em dispositivo em que você não confia.

## Resultado e cuidados

* O ícone da raposinha aparece na barra do navegador, a rede está em **BNB Chain** e o endereço começa com `0x`.
* Ao sacar BNB de uma exchange para esse endereço, escolha a rede **BNB Chain (BEP-20)**. Rede errada pode fazer o ativo não chegar.
* Mantenha a frase de recuperação só offline; se suspeitar de vazamento, crie uma carteira nova na hora e transfira os ativos.
* Instalar a carteira é grátis; só as operações on-chain exigem BNB como Gas.

## Perguntas frequentes

### Q: Instalei e não encontro o ícone da MetaMask. E agora?

**A:** Clique no ícone de extensões no canto superior direito do navegador, encontre a MetaMask na lista e clique no botão de fixar ao lado. Você também pode abrir `chrome://extensions` para confirmar que a extensão está ativa.

### Q: Esqueci a senha de login. O que fazer?

**A:** A senha de login serve apenas para desbloquear neste computador. Na tela de login da MetaMask, escolha "Esqueci a senha", reimporte a carteira com a frase de recuperação e defina uma nova senha.

### Q: Se eu perder a frase de recuperação, consigo recuperar?

**A:** Não. A frase de recuperação é a única credencial da carteira; nem a MetaMask nem o GTokenTool conseguem recuperá-la. Faça o backup offline no momento da criação.

### Q: Por que a carteira mostra 0 BNB?

**A:** Carteira nova sem saldo é normal. O valor só aparece depois de receber BNB de uma exchange ou de outra carteira; na transferência, escolha a rede BNB Chain.

### Q: Preciso mesmo adicionar a BNB Chain?

**A:** Sim, para usar as ferramentas de BSC do GTokenTool. As versões novas da MetaMask podem já trazer a BNB Chain na lista de redes: basta selecionar ou clicar em "Adicionar".

### Q: Computador e celular são a mesma carteira?

**A:** Se importar a mesma frase de recuperação, é a mesma carteira e o mesmo endereço; se não importar, são duas carteiras independentes.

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
