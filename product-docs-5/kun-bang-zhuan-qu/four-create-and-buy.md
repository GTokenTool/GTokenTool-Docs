---
description: Criar um token no Four.meme e fazer a primeira compra de várias carteiras no mesmo bloco. Aceita upload de logo, imposto personalizado e valor de compra diferente por carteira.
---

# Criar token na FOUR e comprar em bundle

A **área FOUR do GTokenTool** monta “criar o token no Four.meme” e “primeira compra de várias carteiras” num único lote: a criação e as compras de cada carteira caem no mesmo bloco sempre que possível, o que encurta a janela de front-running entre a emissão e a primeira compra.

O processo **não precisa de carteira do navegador**: pagamento e criação saem das carteiras que você importa ou gera na própria página, e a chave privada só assina localmente.

## Tutorial em vídeo

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira na BSC ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Vários endereços de carteira **novos**: pelo menos 1 (cria e paga); para várias carteiras na primeira compra, prepare uma para cada.
4. BNB suficiente na primeira carteira: taxa de serviço + custo de criação + Gas; as demais reservam cerca de 0,001 BNB de Gas cada.
5. O valor de compra de cada carteira (em BNB ou na moeda de base escolhida).

{% hint style="info" %}
Os nomes, endereços e saldos das capturas deste artigo são só demonstração. Nas suas operações, use o seu token e as suas carteiras.
{% endhint %}

## Passo a passo

### 1. Abra a área FOUR e confirme a rede

Abra `https://www.gtokentool.com/bundle` e confirme se a rede no canto superior direito é a **BNB Chain**.

A área FOUR só funciona na mainnet da BNB Chain; se aparecer o aviso “Só na BNB Chain” no topo da página, troque a rede primeiro.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>Área FOUR: criar token no Four.meme e fazer a primeira compra com várias carteiras no mesmo bloco</p></figcaption></figure>

### 2. Preencha as informações do token e envie o logo

Em “Informações do token”, preencha:

* **URL do logo**: cole o link `static.four.meme` que você recebe depois de enviar a imagem no Four.meme, como mostra o [tutorial de upload de logo da FOURMEME](fourmeme-upload-logo.md). Aceita JPG / PNG / GIF / SVG; de preferência, até 1 MB.
* **Nome do token**: por exemplo, `Four Demo`.
* **Símbolo**: por exemplo, `FOURDEMO`.
* **Descrição**: uma frase sobre o token.
* **Site / X / Telegram**: opcionais; se preencher, vão para os parâmetros de criação.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Preencha as informações, envie o logo e, se quiser, os links sociais</p></figcaption></figure>

### 3. Escolha a moeda de base

“Moeda de base” vem como **BNB** por padrão, e a compra é feita em BNB. Você também pode escolher na lista USDT, USD1, BUSD, U, DOGE ou FIST, ou colar o endereço do contrato do token.

À direita aparecem a captação total, o valor da primeira faixa e a escada de preços desse pool; cada pool tem parâmetros próprios, então vale o que a página mostrar.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Escolha a moeda de base; à direita aparecem a captação total e a escada de preços</p></figcaption></figure>

### 4. Configure o imposto (opcional)

Sem imposto, o token é padrão e não desconta nada na compra nem na venda. Para um token com imposto, marque “Ativar imposto” e preencha:

* **Imposto de compra / imposto de venda**: 1% a 10%.
* **Destino do imposto**: carteira (marketing/doação), queima, dividendos e retorno (adicionar liquidez) — a **soma tem de dar exatamente 100%**.
* **Endereço que recebe a parte da carteira**: obrigatório quando a parte da carteira não é 0.
* **Posição mínima para dividendos**: só recebe dividendos quem tiver mais que essa quantidade; o mínimo é 10.000 unidades.

A página mostra “Total atual: x%” em tempo real, e só libera o envio quando dá 100%.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>Com o imposto ativado, a soma das quatro fatias tem de dar 100%</p></figcaption></figure>

### 5. Importe ou gere as carteiras

Em “Carteiras em lote”, clique em “Gerar carteiras” ou “Importar carteiras”:

* **Gerar carteiras**: informe a quantidade e clique em “Gerar”; as carteiras ficam criptografadas no navegador deste computador. Exporte as chaves privadas na hora, como backup.
* **Importar carteiras**: cole uma chave privada por linha.

Cuidados:

* Use **endereços novos** em todas as carteiras;
* A primeira carteira cria o token e paga toda a taxa de serviço, então precisa de saldo suficiente;
* Cada carteira reserva cerca de 0,001 BNB para o Gas da compra;
* A chave privada só assina localmente, não é enviada nem gravada em disco; depois de usar, troque as carteiras.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Gestão de carteiras: importe chaves privadas ou gere carteiras novas</p></figcaption></figure>

### 6. Defina o valor de compra de cada carteira

Preencha linha por linha na coluna “Valor de compra (BNB)”. Se o valor for igual, use “Valor de compra unificado” + “Aplicar a todas”; para comprar com todo o saldo, clique em “Máx.” na linha.

A página soma o “Total de compra” e a taxa de serviço. Com 3 carteiras, por exemplo, saem **5 transações**: criação + taxa de serviço + 3 compras.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>Gere 3 carteiras e preencha o valor de compra de cada linha</p></figcaption></figure>

### 7. Clique em “Criar e fazer a primeira compra”

Confira a taxa de serviço e o total de compra e clique em “Criar e fazer a primeira compra”. A página executa na ordem:

1. login assinado na API da Four;
2. upload do logo (se você escolheu uma imagem local);
3. preparação dos parâmetros de criação;
4. cálculo do endereço do token que esta criação vai gerar;
5. simulação do lote inteiro: se qualquer transação não passar, para e não cobra nada;
6. assinatura local e envio das transações.

Quando dá certo, a página mostra o **endereço do contrato do token** criado, que você pode copiar ou usar em “Ir para o bot de valor de mercado” para seguir com esse endereço.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Confira a taxa e o total de compra e clique em criar com a primeira compra</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Criação concluída: endereço do token e etapas realizadas</p></figcaption></figure>

## Resultado e cuidados

* Criação, taxa de serviço e primeiras compras caem no mesmo bloco sempre que possível; a confirmação costuma levar de 1 a 2 minutos, mas não há garantia de comprar no preço mais baixo.
* A taxa de serviço é escalonada por endereço: até 10 endereços, 0,03 BNB por endereço; acima de 10, 0,005 BNB por endereço. A primeira carteira paga tudo; o custo de criação, os valores de compra e o Gas de cada carteira são à parte.
* Se qualquer transação do lote não passar na simulação, o processo para e nada é cobrado; guarde o endereço do contrato que a página mostra ao final.
* No token com imposto, as quatro fatias precisam somar 100%; depois da criação é difícil mudar, então revise antes de enviar.
* A chave privada só assina localmente. Use carteiras novas e troque depois da criação.

## Perguntas frequentes

### P: Quanto custa esse recurso?

**R:** A taxa é escalonada: até 10 endereços, **0,03 BNB por endereço**; acima de 10, todos passam a **0,005 BNB por endereço**. A primeira carteira paga tudo. O custo de criação, os valores de compra e o Gas de cada carteira são à parte.

### P: Quanto BNB preciso ter?

**R:** A primeira carteira precisa cobrir “toda a taxa de serviço + custo de criação + a própria compra + Gas”; as outras precisam de “valor da compra + cerca de 0,001 BNB de Gas”. Os campos “Total de taxa de serviço” e “Total de compra” da página servem para conferir.

### P: Por que aparece “simulação falhou”?

**R:** Normalmente porque alguma carteira está sem BNB, a moeda de base não é suficiente ou a distribuição do imposto não soma 100%. A página indica qual transação não passou; corrija e tente de novo — a simulação não custa nada.

### P: Onde vejo o token depois de criar?

**R:** A página mostra o endereço do contrato, que você pode colar no Four.meme ou no explorador de blocos. Quando a curva de vínculo do Four.meme chega a 100%, o token migra para o PancakeSwap; as regras exatas são as do Four.meme.

### P: Token padrão ou token com imposto?

**R:** Se você não precisa de imposto, deixe “Ativar imposto” desmarcado; ative só se quiser marketing, dividendos, queima ou retorno de liquidez. As quatro fatias precisam somar 100%.

### P: A chave privada fica segura?

**R:** A chave privada só assina no navegador, localmente, e não é enviada a servidor. Use carteiras novas, feitas para isso, troque depois da criação e não faça isso em carteira onde você guarda ativos.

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
