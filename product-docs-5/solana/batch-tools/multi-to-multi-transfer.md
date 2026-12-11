---
description: "Transferência muitos-para-muitos na Solana: várias carteiras de origem enviam para vários endereços, linha por linha."
---

# Transferência muitos-para-muitos Solana

A transferência muitos-para-muitos do GTokenTool faz **várias carteiras de origem → vários endereços de destino** de uma vez: a linha N da chave privada envia para a linha N do endereço de destino. Cada par assina com a própria carteira de origem e paga a taxa, o que combina com movimentação de fundos entre muitas contas. Também dá para combinar com o [envio em lote](transfer-token.md) (uma origem, muitos destinos) e depois fazer a [coleta em lote](batch-collection.md) quando precisar.

A taxa de serviço da plataforma é de **0.001 SOL por par**, paga **pela carteira de origem daquele par** (a tarifa de rede é cobrada à parte).

## Tutorial em vídeo

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) para conectar à página, se ela pedir.
2. A **chave privada de cada endereço de origem** e os **endereços de destino** correspondentes, um a um (a ordem das linhas precisa bater: linha N da chave privada → linha N do destino).
3. SOL suficiente em cada carteira de origem para pagar a taxa de **0.001 SOL**, a tarifa de rede e o ativo que será transferido.
4. Rede **Mainnet (Main)** selecionada. As capturas podem mostrar “Connect” sem conexão real; na prática, escolha a mainnet.
5. A chave privada é usada apenas para assinar no front-end, nada é enviado para servidor. Ainda assim, prefira carteiras dedicadas com pouco saldo e confirme que está no site oficial.

## Passo a passo

A página tem três etapas: **preparar → definir → enviar**. O passo 1 abaixo tem captura da plataforma nova; as telas dos passos 2 e 3 não foram capturadas de novo, então a descrição segue os textos atuais da página — na hora de operar, vale o formulário que aparecer na tela.

### 1. Abra a página e preencha a etapa “Preparar”

Abra a página: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

No canto superior direito, escolha **Solana Mainnet**. Em “Preparar”, preencha:

* **Endereço do token**: o Mint do token a enviar; **se deixar em branco, a transferência é de SOL**
* **Endereços de origem (chave privada)**: uma chave privada por linha; dá para importar um arquivo ou limpar e preencher de novo
* **Endereços de destino**: um endereço público por linha, na mesma ordem das chaves privadas à esquerda

Quando o número de linhas bater e os endereços estiverem conferidos, clique em “Próximo”. No rodapé, a página informa a taxa de cerca de **0.001 SOL** por par.

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Etapa de preparação da transferência muitos-para-muitos"><figcaption><p>Muitos-para-muitos · passo 1: preparar</p></figcaption></figure>

### 2. “Definir”: quantidade e intervalo

Ao entrar em “Definir”, a página resume as informações do token, o número de pares e a taxa estimada. É aqui que você ajusta:

**Quantidade a transferir (escolha uma):**

* **Valor fixo**: todos os pares enviam a mesma quantidade
* **Saldo total**: envia todo o saldo disponível daquele token (ou de SOL)
* **Manter valor fixo**: deixa uma quantidade definida e envia o resto
* **Faixa aleatória**: sorteia um valor entre o mínimo e o máximo
* **Valor personalizado**: define a quantidade de cada par individualmente

**Intervalo entre envios (opcional):**

* **Sem intervalo**: dispara em paralelo, o mais rápido possível
* **Intervalo fixo / aleatório**: envia **em sequência**, o que reduz a rajada de requisições

Atualize o saldo, confirme que todas as carteiras de origem têm ativo suficiente e clique no botão de envio para seguir.

{% hint style="warning" %}
Transferência on-chain não tem volta. Um endereço de destino errado significa ativo perdido: confira linha por linha antes de enviar.
{% endhint %}

### 3. “Enviar” e acompanhar o resultado

Na etapa “Enviar”, as transações são executadas. Quanto mais pares, mais demora; não atualize a página durante a execução. Ao final, dá para ver o status e o hash de cada envio e conferir no [Solscan](https://solscan.io).

{% hint style="info" %}
A chave privada é usada só localmente para assinar; a plataforma não coleta nem envia nada. O suporte oficial nunca pede a sua chave privada. Prefira carteiras dedicadas com pouco saldo e cuide da segurança do ambiente ao copiar a chave.
{% endhint %}

## Resultado e cuidados

* Status de sucesso e hash visível no explorador significa que aquele par foi para a rede.
* A taxa é de **0.001 SOL por par**, paga pela carteira de origem correspondente; se qualquer uma delas ficar sem SOL, o par dela falha.
* “Sem intervalo” envia em paralelo; com intervalo, o envio é sequencial. Os textos exatos dos controles seguem a página (os passos 2 e 3 não têm captura nova aqui).

## Perguntas frequentes

### Q: Como as chaves privadas se ligam aos endereços de destino?

**A:** Pela ordem das linhas: a chave privada da linha N envia para o endereço da linha N. Os dois lados precisam ter a mesma quantidade de linhas.

### Q: Posso usar valores diferentes em cada par?

**A:** Sim. Escolha “Valor personalizado” ou use “Faixa aleatória” para gerar quantidades diferentes.

### Q: A chave privada fica segura?

**A:** Ela é usada apenas para assinar no front-end e não vai para nenhum servidor. Mesmo assim, use uma carteira dedicada com pouco saldo e confirme que está no site oficial.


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
