---
description: Por que a verificação de segurança do Ave às vezes não fica toda verde e como resolver cada caso.
---

# Como deixar a verificação do Ave toda verde?

"Toda verde" no Ave significa não ter nenhum risco apontado na página de análise de segurança: todos os indicadores aparecem em verde, como na imagem abaixo.

<figure><img src="../.gitbook/assets/Snipaste_2026-01-24_14-22-17.png" alt=""><figcaption><p>Resultado com todos os indicadores verdes no Ave</p></figcaption></figure>

## Como chegar nesse resultado?

### 1. Contrato padrão já sai todo verde <a href="#id-1-biao-zhun-he-yue-zi-dong-quan-l" id="id-1-biao-zhun-he-yue-zi-dong-quan-l"></a>

Se você cria o token com o contrato padrão do GTokenTool, a verificação do Ave já aparece toda verde, sem precisar fazer nada. Página de criação: [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)

### 2. E os contratos com dividendos? <a href="#id-2-fen-hong-he-yue-ru-he-quanl" id="id-2-fen-hong-he-yue-ru-he-quanl"></a>

Em contratos com dividendos, o Ave pode apontar whitelist, blacklist e outros avisos. Não é motivo para pânico. Primeiro confirme que a taxa do contrato já está como você quer, depois **renuncie às permissões do contrato** e peça uma revisão a um voluntário do grupo do Ave no Telegram. Com isso os indicadores ficam verdes.

* Grupo do Ave no Telegram: [https://t.me/ave\_community\_zh](https://t.me/ave_community_zh)
* Mensagem que você pode enviar: "Olá, administrador. Este é o endereço do contrato (o seu contrato). As permissões já foram renunciadas. Pode revisar, por favor? Obrigado."

Se o administrador não responder, é sinal de que só resolve pagando uma auditoria. O Ave mostra um selo de "auditoria concluída" no token e, por padrão, tudo o que passa pela auditoria fica verde. O problema é o custo: em torno de 100 U.

<figure><img src="../.gitbook/assets/Snipaste_2026-01-26_16-32-26.png" alt=""><figcaption></figcaption></figure>

### 3. A taxa de compra aparece como 100%. Como resolver?

Se você ativou o "abertura manual" na criação do contrato, a taxa de compra fica em 100% até você abrir a negociação — porque ninguém consegue comprar antes disso. Depois de abrir manualmente, compre algumas vezes usando endereços que **não** estão na whitelist **(que não sejam endereços com permissão nem o endereço de marketing)**. Assim fica comprovado que qualquer pessoa pode comprar e o Ave, ao detectar essas transações, ajusta a taxa de compra para baixo automaticamente.

### 4. Por que a taxa de venda aparece errada? <a href="#id-4-mai-chu-shuilwei-shen-me-bu-zhun-que" id="id-4-mai-chu-shuilwei-shen-me-bu-zhun-que"></a>

Em alguns contratos com dividendos, o Ave mostra uma taxa de venda acima da que foi configurada. O motivo: ao vender, o contrato distribui dividendos, o que eleva a taxa naquele momento. Como o Ave calcula com base nas vendas reais, o número oscila e muda o tempo todo. Há três formas de resolver:

1. Faça algumas vendas com endereços fora da whitelist; o Ave ajusta a taxa de venda para baixo sozinho.
2. Fale com um voluntário do grupo do Ave no Telegram e peça a revisão; depois disso a taxa fica fixa e para de oscilar.
3. Ao cadastrar a imagem do token no Ave, você também pode informar a taxa. O que você preenche ali fica fixo.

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
