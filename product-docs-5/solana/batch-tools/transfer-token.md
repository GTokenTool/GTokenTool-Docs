---
description: "Envio em lote na Solana: mande SOL ou tokens SPL para vários endereços com uma única assinatura."
---

# Envio em lote Solana

A ferramenta de envio em lote do GTokenTool serve para mandar SOL ou tokens SPL de **uma carteira** para vários endereços: você escolhe o ativo, cola ou importa os endereços com as quantidades e confirma; o envio é assinado em lotes. É o caminho natural para airdrops, distribuição de recompensas e movimentação entre muitas carteiras.

A taxa de serviço da plataforma é de **0.004 SOL por envio**. Cada envio aceita até **19** endereços quando o ativo é SOL e até **8** quando é um token SPL; se a lista for maior, o sistema divide em várias transações e você assina mais de uma vez.

## Tutorial em vídeo

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. O SOL ou o token SPL que será enviado e a lista de endereços de destino.
3. SOL suficiente na carteira: além da taxa de serviço, é preciso cobrir a tarifa de rede; se o destino for um endereço novo, enviar SOL nele também consome cerca de **0.001 SOL** de aluguel de conta.
4. Rede **Mainnet (Main)** selecionada. As capturas de tela podem aparecer com o botão “Connect” sem conexão real; na operação de verdade, conecte a carteira e escolha a mainnet.

## Passo a passo

### 1. Abra o envio em lote e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

No canto superior direito, escolha **Solana Mainnet** e clique em “Connect” para conectar a carteira. Depois de conectada, a área de confirmação passa a mostrar o saldo e outras informações.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Formulário de envio em lote"><figcaption><p>Formulário de envio em lote (ativo / endereços / confirmação)</p></figcaption></figure>

### 2. Escolha o ativo a enviar

Em “Ativo a enviar”, informe o endereço Mint do token; **se deixar em branco, o envio é de SOL**. Depois de preencher, o saldo correspondente aparece na tela. Tokens SPL Token-2022 com taxa de transferência também são aceitos.

A página avisa: um endereço novo que recebe SOL pela primeira vez precisa de cerca de **0.001 SOL** de aluguel; ao enviar SOL para um endereço novo, prefira valores acima de **0.002 SOL**, para que o saldo não fique baixo demais e atrapalhe o uso futuro.

### 3. Informe os endereços e as quantidades

Na área “Endereços de destino”, preencha uma linha por endereço, neste formato:

```
endereço,quantidade
```

Também dá para informar só os endereços e usar “Preencher quantidade automaticamente” para completar os valores de uma vez. Recursos disponíveis:

* **Upload de arquivo**: importa uma lista de endereços ou de pares “endereço,quantidade”
* **Limpar**: apaga o conteúdo atual da área
* **+ Endereço aleatório**: gera endereços de exemplo (troque por endereços reais antes de enviar de verdade)

O sistema remove endereços duplicados e mostra quantos sobraram. A área “Confirmação”, à direita, resume o total necessário, o saldo e o número de endereços.

### 4. Preencha as quantidades automaticamente (opcional)

Ao clicar em “Preencher quantidade automaticamente”, escolha entre:

* **Valor fixo**: todos os endereços recebem a mesma quantidade
* **Aleatório por faixa**: cada endereço recebe um valor sorteado entre o mínimo e o máximo

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Preenchimento automático com valor fixo"><figcaption><p>Preenchimento automático: valor fixo</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Preenchimento automático por faixa aleatória"><figcaption><p>Preenchimento automático: aleatório por faixa</p></figcaption></figure>

### 5. Revise e envie a transação

Com o resumo da direita conferido, clique no botão de envio ao lado de “Connect” (quando a carteira está conectada, o botão envia a transação). A carteira pede confirmação; assine lote por lote.

* SOL: até 19 endereços por envio
* SPL: até 8 endereços por envio

Se a lista passar do limite de um envio, você assina várias transações. Ao final, a página mostra o resultado do envio.

{% hint style="info" %}
A chave privada e a assinatura ficam no front-end; a plataforma não guarda a sua chave. Se ainda ficar em dúvida, faça a operação com uma carteira nova, com pouco saldo.
{% endhint %}

## Resultado e cuidados

* Se a página indicar sucesso e a transação aparecer no [Solscan](https://solscan.io) pelo hash ou pelo endereço de destino, aquele lote foi para a rede.
* Taxas e limites são os que aparecem no rodapé da própria página (hoje 0.004 SOL por envio; 19 endereços para SOL e 8 para SPL).
* Um endereço novo que recebe SOL paga aluguel; valores muito baixos podem deixar esse endereço sem conseguir enviar transações.

## Perguntas frequentes

### Q: Posso enviar quantidades diferentes para cada endereço?

**A:** Pode. Basta preencher linha por linha no formato `endereço,quantidade` ou usar “Aleatório por faixa” para gerar valores diferentes.

### Q: Como importo os endereços de destino?

**A:** Dá para colar manualmente ou clicar em “Upload de arquivo”. O arquivo pode conter só endereços ou o formato “endereço,quantidade”.

### Q: Endereços e saldo estão certos, mas o envio falhou. Por quê?

**A:** Na maioria das vezes é instabilidade do nó ou da rede. Troque o nó, atualize a página e tente de novo; confirme também se o saldo em SOL cobre a taxa de serviço e a tarifa de rede.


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
