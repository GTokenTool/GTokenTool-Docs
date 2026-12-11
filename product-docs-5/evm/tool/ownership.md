---
description: Ler o owner() on-chain e transferir a propriedade do contrato para um endereço novo, ou renunciar de vez.
---

# Ferramenta de propriedade: transferir / renunciar

A ferramenta de propriedade lê primeiro o `owner()` do contrato, mostra quem é o dono atual e só então você decide para quem transferir ou se vai renunciar. Depois da renúncia, mudar taxa, cunhar mais, colocar na blacklist — nada disso funciona para mais ninguém, inclusive para você. As duas operações de escrita simulam a execução antes da assinatura.

## Antes de começar

1. Abra a ferramenta de propriedade: [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56) e, na barra do topo, escolha a rede do token.
2. Tenha a **carteira dona do contrato**: transferir e renunciar só podem ser iniciados pelo dono atual; com outra carteira, a página não deixa seguir.
3. Antes de transferir, defina o endereço do novo dono (uma carteira que você consiga administrar no longo prazo); antes de renunciar, confirme que a carteira de marketing e os dividendos já estão chegando normalmente.

## Passo a passo

### 1. Informe o token e leia o dono atual

No cartão “Contrato do token”, informe o endereço do token e clique em `Ler proprietário`. Abaixo do campo aparecem nome, símbolo e decimais que o próprio contrato informa, o que ajuda a confirmar que o endereço está certo; na linha seguinte aparece `Proprietário atual: 0x…`. Se o contrato não tiver o método `owner()`, a página avisa que a leitura falhou.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>Leitura do owner(), com as informações do token e o dono atual abaixo do campo</p></figcaption></figure>

Se a carteira conectada não for o dono, o cartão avisa “A carteira atual 0x… não é a proprietária deste contrato (0x…). Troque para a carteira proprietária antes de operar” e os dois botões ficam cinza.

### 2. Transferir a propriedade

No cartão “Transferir propriedade”, informe o endereço do novo dono, clique em `Transferir propriedade` e confirme na carteira. O status passa por simulação, espera da assinatura e confirmado. Na captura de exemplo a carteira conectada não é a dona, por isso o botão está cinza; com a carteira do dono ele fica clicável.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Informe o endereço do novo dono e envie a transferência</p></figcaption></figure>

### 3. Renunciar à propriedade

O cartão “Renunciar à propriedade” começa pelas consequências: antes de renunciar, confirme que a carteira de marketing e os dividendos estão recebendo, e lembre que as taxas só se convertem automaticamente ao acumular até o “limite definido”, o que pode nunca acontecer com volume baixo, pouca liquidez ou queima excessiva — e depois da renúncia não dá mais para baixar esse limite. Marque `Entendo que renunciar à propriedade é irreversível e não pode ser desfeito` e clique no botão vermelho `Renunciar à propriedade` (também só funciona com a carteira do dono).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>Só depois de marcar a confirmação o botão de renúncia libera</p></figcaption></figure>

## Resultado e cuidados

* Transferindo, o dono passa a ser o endereço novo; renunciando, o dono é o endereço zero, e uma nova leitura em `Ler proprietário` mostra “(propriedade renunciada)”.
* A renúncia não tem volta: sem dono, os métodos administrativos de taxa, cunhagem, limites e blacklist deixam de funcionar para todo mundo.
* Só o dono consegue enviar essas duas transações; outras carteiras veem o aviso e os botões cinza. Isso é proteção da página, não um erro.
* As duas operações custam apenas o Gas on-chain; a página não cobra taxa de serviço.
* Antes de gravar, a página simula a execução uma vez; se a simulação falhar, você não paga Gas à toa.

## Perguntas frequentes

### P: Dá para voltar atrás na renúncia?

**R:** Não. Sem dono, ninguém consegue chamar os métodos administrativos — por isso compradores costumam ver isso como sinal de segurança.

### P: Apareceu “não é o proprietário deste contrato”, e agora?

**R:** A carteira conectada não é a dona. Troque para a carteira que fez o deploy ou assumiu o contrato, leia o dono de novo e repita a operação.

### P: Por que a leitura do dono falha?

**R:** O contrato pode não ter o método `owner()`, ou usar outro modelo de permissão (multisig, AccessControl, administrador de proxy). Com esses contratos, esta ferramenta não transfere nem renuncia.

### P: Transfiro primeiro ou renuncio primeiro?

**R:** Se ainda precisa de alguém administrando, transfira; se quer que ninguém consiga mudar nada, renuncie. Dá para transferir e renunciar depois, mas não o contrário.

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
