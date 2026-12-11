# Como gerar carteiras Tron em lote

A ferramenta de geração em lote da GTokenTool cria de uma vez vários endereços e chaves privadas da rede Tron: informe a quantidade, clique em «Gerar» e os pares de chaves são criados no próprio navegador, com endereço e chave listados na tabela e possibilidade de exportar tudo em XLSX. Perfeita para preparar carteiras descartáveis antes de um envio ou de uma coleta em lote.

Não há limite de quantidade por geração; quanto maior o número, mais demora. Carteiras novas começam com **0 TRX e 0 de energia**, então é preciso depositar TRX antes de fazer qualquer transação.

## Antes de começar

1. De preferência, desconecte a internet antes de gerar, reduzindo a exposição das chaves em ambiente conectado.
2. Defina a quantidade, sem limite por geração; números grandes demoram mais, e se a página travar vale gerar em partes.
3. Prepare um local offline para guardar tudo (pendrive, computador sem rede — o arquivo exportado é texto puro).
4. Entenda que o arquivo exportado equivale ao controle das carteiras: quem tem o arquivo pode movimentar os ativos desses endereços.

## Passo a passo

### 1. Abra a página de geração em lote

Abra: [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet)

A página não pede conexão de carteira; basta informar a quantidade.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Geração de carteiras em lote"><figcaption><p>Geração de carteiras em lote</p></figcaption></figure>

### 2. Informe a quantidade

Em «Quantidade de carteiras», digite quantas quer gerar, sem limite por vez.

### 3. Clique em gerar

Clique em «Gerar»: os pares de chaves são criados na página com números aleatórios locais, pelo mesmo caminho secp256k1 da TronWeb, e não vão para servidor nenhum. Durante o processo aparecem «Gerando… x / total» e uma barra de progresso; com muitos números, dá para clicar em «Parar» a qualquer momento e as carteiras já geradas ficam. No fim, a tabela lista endereço e chave privada de cada carteira.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Resultado da geração"><figcaption><p>Resultado da geração (chaves privadas borradas na captura)</p></figcaption></figure>

### 4. Exporte ou copie

* **Baixar:** clique em «Baixar» para exportar tudo em XLSX, com as colunas de endereço e chave privada.
* **Copiar um endereço:** clique na célula de endereço da linha e só aquele endereço é copiado.

### 5. Guarde offline

O conteúdo exportado é texto puro: guarde como guardaria dinheiro em espécie — em um dispositivo offline, sem mandar por apps de mensagem nem subir para a nuvem. Importe nas ferramentas apenas as carteiras que vai usar na hora.

{% hint style="warning" %}
O servidor não guarda nenhuma informação sobre essas carteiras. Se o arquivo exportado se perder ou vazar, não há como recuperar nem reverter, então faça o backup antes de usar.
{% endhint %}

## Resultado e cuidados

* Endereços e chaves privadas são gerados no seu navegador; a plataforma não recebe as chaves.
* O XLSX exportado é texto puro, com endereço e chave privada; ter o arquivo é ter os ativos desses endereços.
* Carteiras novas vêm com 0 TRX e 0 de energia: deposite TRX antes de transferir ou pagar taxas.
* Não há limite por geração; quanto mais carteiras, mais lento e mais memória, então gere em partes se a página travar.
* O progresso aparece durante a geração e você pode parar quando quiser; o que já foi gerado fica e pode ser exportado.
* De preferência, gere sem internet e guarde o arquivo offline logo depois.

## Dúvidas frequentes

### P: As carteiras geradas são realmente minhas?

**R:** São. O par de chaves é criado no seu navegador e nunca sai dele; quem tiver o arquivo exportado controla os ativos desses endereços.

### P: Se eu perder o arquivo exportado, consigo recuperar?

**R:** Não. O servidor não guarda nada sobre essas carteiras: arquivo perdido é carteira perdida.

### P: As carteiras novas têm saldo?

**R:** Não. Elas começam com 0 TRX e 0 de energia; é preciso depositar TRX antes de enviar qualquer transação.

### P: Quantas carteiras posso gerar de uma vez?

**R:** Não há limite por geração. Quanto mais carteiras, mais lento e mais memória; se a página travar, gere em partes.

### P: A chave privada vai para o servidor?

**R:** Não. O par de chaves é gerado localmente na página, sem participação do servidor da plataforma, que também não guarda as chaves.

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
