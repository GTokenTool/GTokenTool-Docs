---
description: Criar um token na Flap e fazer a primeira compra com várias carteiras no mesmo bloco. Dá para comprar só no mercado interno ou já partir para o mercado externo, com token padrão ou com imposto, cofre e endereço vanity.
---

# Criar token na Flap e comprar em bundle

A **área Flap (borboleta) do GTokenTool** monta “criar o token na Flap” e “comprar no mercado interno com várias carteiras” num único lote, caindo no mesmo bloco sempre que possível. A página oferece dois modos de lançamento:

* **Só no mercado interno (bundle)**: criação e compras internas no mesmo bloco, sem ir para o mercado externo;
* **Criar e ir direto ao mercado externo**: depois de encher o mercado interno, a primeira compra continua no PancakeSwap (exige pelo menos 3 carteiras).

O fluxo inteiro **não precisa de carteira do navegador**: pagamento e criação saem das carteiras importadas ou geradas na página, e a chave privada só assina localmente.

## Tutorial em vídeo

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira na BSC ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Vários endereços de carteira **novos**: a primeira cria e paga; para só o mercado interno, pelo menos 1, e para ir direto ao mercado externo, pelo menos 3 (1 cria, 1 compra no interno, 1 no externo).
4. BNB suficiente na primeira carteira: taxa de serviço + custo de criação + Gas; as demais reservam cerca de 0,001 BNB de Gas cada.
5. O valor de compra de cada carteira.

{% hint style="info" %}
Os nomes, endereços e saldos das capturas deste artigo são só demonstração. Nas suas operações, use o seu token e as suas carteiras.
{% endhint %}

## Passo a passo

### 1. Abra a área Flap e escolha o modo de lançamento

Abra `https://www.gtokentool.com/flap` e confirme se a rede no canto superior direito é a **BNB Chain**.

Em “Modo de lançamento”, escolha:

* **Só no mercado interno (bundle)**: faz só a criação + as compras internas, sem ir para o mercado externo;
* **Criar e ir direto ao mercado externo**: enche o mercado interno e segue com a primeira compra no PancakeSwap; exige pelo menos 3 carteiras (1 cria, 1 no interno, 1 no externo).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Área Flap: confirme a rede e escolha o modo de lançamento</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Modo de lançamento: só no mercado interno ou direto ao mercado externo</p></figcaption></figure>

### 2. Prepare as carteiras

Em “Carteiras em lote”, clique em “Gerar carteiras” ou “Importar carteiras”:

* **Gerar carteiras**: informe a quantidade e clique em “Gerar”; as carteiras ficam criptografadas no navegador deste computador. Exporte as chaves privadas na hora, como backup.
* **Importar carteiras**: cole uma chave privada por linha.

A primeira carteira cria o token e paga toda a taxa de serviço; cada carteira reserva cerca de 0,001 BNB de Gas. Quando estiver tudo pronto, clique em “Avançar”.

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Prepare as carteiras: gere ou importe; a primeira cria e paga</p></figcaption></figure>

### 3. Preencha as informações do token

Em “Informações do token”, preencha:

* **Logo / URL da mídia**: envie a imagem ou cole o link; aceita JPG / PNG / GIF / SVG e afins, de preferência até 1 MB.
* **Nome do token / símbolo / descrição**.
* **Moeda de base**: BNB (moeda nativa) por padrão; também dá para escolher moedas comuns ou tokens de ação listados na página, ou colar o endereço do contrato.
* **Site / X / Telegram**: opcionais.

Quando estiver tudo preenchido, “Avançar” fica clicável; se faltar imagem ou nome, o topo do assistente diz o que falta.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Preencha o token: logo, nome, símbolo, descrição, moeda de base e links sociais</p></figcaption></figure>

### 4. Configure o imposto (opcional)

Se você não precisa de imposto, pode pular. Para token com imposto, marque “Ativar imposto” e preencha:

* **Imposto de compra / imposto de venda**: 1% a 10%;
* **Período de proteção contra “minerar, sacar, vender”**: 0 a 365 dias; 0 desativa;
* **Distribuição do imposto**: carteira, queima, dividendos e liquidez — a **soma tem de dar exatamente 100%**;
* **Carteira que recebe**: obrigatória quando a parte da carteira não é 0;
* **Posição mínima para dividendos**: 10.000 unidades por padrão;
* **Moeda dos dividendos**: a mesma da captação, o próprio token ou um token personalizado.

A página mostra “Total atual: x%” em tempo real, e só deixa seguir quando dá 100%.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>As quatro fatias do imposto precisam somar 100%</p></figcaption></figure>

### 5. Ative o cofre (opcional)

Se você precisa configurar o imposto pelas regras de um cofre, marque “Ativar cofre” dentro de “Mostrar mais configurações”. O cofre exige imposto ligado e moeda de base BNB.

Ordem: escolha a fábrica de cofres (ou cole o endereço) → clique em “Ler parâmetros do cofre” → preencha os campos que o cofre pede → siga para o próximo passo. Se não precisa de cofre, deixe desmarcado.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>O cofre (Vault) é opcional e exige imposto ligado com moeda de base BNB</p></figcaption></figure>

### 6. Configure as compras

Em “Configurar compras”, a página separa as carteiras em dois grupos, interno e externo (com “Só no mercado interno”, só existe o interno):

* Toda carteira participante precisa de um **valor de compra maior que 0**;
* Se o valor for igual, use “Valor de compra unificado” + “Aplicar a todas”;
* Para comprar com todo o saldo, clique em “Máx. por saldo em todas”;
* Token padrão tem **limite de posição por carteira (cerca de 2% do total)**. Se você quer encher o mercado interno de uma vez, a página diz quantas carteiras ainda faltam e pode gerá-las automaticamente;
* Token com imposto não tem limite por carteira, e a última compra fecha o mercado interno.

A primeira carteira cria o token e paga toda a taxa de serviço, e também pode participar das compras; as demais se dividem entre as compras do interno e do externo.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Configure as compras: valor linha por linha; a página soma as taxas</p></figcaption></figure>

### 7. Confira e crie

Em “Conferir e criar”, clique primeiro em **Conferir configuração**:

* A conferência gera o endereço vanity desta criação (sufixo 7777 para token com imposto e 8888 para token padrão, minerado pela ferramenta);
* O lote inteiro é simulado transação por transação, e **passar na conferência não envia nada nem cobra taxa**;
* Só depois de passar é que “Confirmar criação” fica clicável.

Ao clicar em **Confirmar criação**, a página assina localmente e envia: taxa de serviço da plataforma, criação do token e compras de cada carteira entram juntas no bundle. Quando dá certo, aparece “x transações enviadas” e o endereço do contrato criado.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Confira e crie: confira a configuração e depois confirme a criação</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Conferência aprovada: nada foi enviado nem cobrado</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Criação concluída: endereço do token e etapas realizadas</p></figcaption></figure>

## Resultado e cuidados

* “Só no mercado interno (bundle)” faz criação + compras internas; “Criar e ir direto ao mercado externo” continua com a primeira compra no PancakeSwap e exige pelo menos 3 carteiras.
* Token padrão tem limite de cerca de 2% do total por carteira, então encher o mercado interno exige dividir entre várias carteiras; token com imposto não tem esse limite.
* O sufixo vanity é gerado pela ferramenta: 7777 para token com imposto e 8888 para token padrão. A conferência só calcula e simula — não envia transação nem cobra taxa.
* A taxa de serviço é de 0,03 BNB por endereço até 10 endereços e 0,005 BNB por endereço acima de 10, paga pela primeira carteira; Gas e valores de compra são à parte.
* A chave privada só assina localmente. Use carteiras novas e troque depois da criação.

## Perguntas frequentes

### P: Qual dos dois modos de lançamento escolher?

**R:** Se você só quer criar e fazer as primeiras compras no mercado interno, use “Só no mercado interno (bundle)”. Se quer que o token, depois de encher o mercado interno, já tenha a primeira compra no mercado externo do PancakeSwap, use “Criar e ir direto ao mercado externo” e prepare pelo menos 3 carteiras.

### P: Por que aparece “faltam algumas carteiras” para token padrão?

**R:** Cada carteira de token padrão pode ter no máximo cerca de 2% do total. Para encher o mercado interno de uma vez é preciso dividir entre carteiras suficientes; a página diz quantas faltam e pode gerá-las automaticamente. Token com imposto não tem esse limite por carteira.

### P: Quanto custa esse recurso?

**R:** A taxa é escalonada: até 10 endereços, **0,03 BNB por endereço**; acima de 10, todos passam a **0,005 BNB por endereço**. A primeira carteira paga tudo. O custo de criação, os valores de compra e o Gas de cada carteira são à parte.

### P: “Conferir configuração” cobra algo?

**R:** Não. A conferência só calcula o endereço vanity e simula o lote; não envia transação nem cobra taxa. A submissão real acontece quando você clica em “Confirmar criação” depois de passar na conferência.

### P: O que é o endereço vanity?

**R:** A Flap exige que o endereço do token criado tenha um sufixo fixo: 7777 para token com imposto e 8888 para token padrão. A ferramenta minera o salt sozinha em “Conferir configuração”, você não precisa fazer nada.

### P: O cofre é obrigatório?

**R:** Não. O cofre é um recurso avançado para configurar o imposto pelas regras do cofre escolhido e exige imposto ligado e moeda de base BNB. Para uma emissão comum, deixe desmarcado.

### P: A chave privada fica segura?

**R:** A chave privada só assina no navegador, localmente, e não é enviada a servidor. Use carteiras novas, feitas para isso, e troque depois da criação.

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
