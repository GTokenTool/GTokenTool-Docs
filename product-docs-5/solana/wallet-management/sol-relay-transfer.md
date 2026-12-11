---
description: Envie SOL por uma rota de transferência intermediária gerada localmente, com vários saltos; taxa de 0.0001 SOL por endereço intermediário.
---

# Transferência intermediária de SOL

A **transferência intermediária** do GTokenTool (o item fica no módulo **Ferramentas em lote** da barra lateral) usa vários endereços intermediários gerados no seu dispositivo para levar o SOL da carteira pagadora até o endereço final, passando por alguns saltos. Serve para quem quer um caminho de transferência com menos vínculo direto entre origem e destino.

A taxa de serviço é de **0.0001 SOL por endereço intermediário**. Há ainda uma tarifa de rede base de cerca de **0.000005 SOL por salto** e, opcionalmente, gorjeta Jito (padrão 0.0001; também dá para escolher 0.0003, 0.0008 ou um valor próprio). O valor que chega é, aproximadamente: valor informado − taxa de serviço × número de saltos − tarifa base por salto − gorjeta Jito por salto.

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) ou a chave privada de pagamento.
2. O endereço final de recebimento (confira várias vezes; não copie de um histórico de “transferências recentes” desconhecido).
3. SOL suficiente na carteira pagadora para cobrir o valor enviado, a taxa de serviço, a tarifa de rede e a gorjeta Jito.
4. Rede **Solana Mainnet**. As capturas podem não ter conexão real; escolha a mainnet na prática.

## Passo a passo

### 1. Abra a transferência intermediária e escolha a origem do pagamento

Abra a página: [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

A carteira pagadora pode vir de “carteira” ou de “chave privada”. Depois de conectar ou importar, clique em “Atualizar”.

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Origem do pagamento"><figcaption><p>Origem do pagamento: carteira ou chave privada; à direita, a rota</p></figcaption></figure>

### 2. Informe o valor, o número de saltos e o destino final

* **Valor a transferir**: por exemplo, 0.1 SOL no padrão.
* **Carteira de destino final**: o endereço que vai receber.
* **Número de transferências**: atalhos 10 / 50 / 100 / 200 / 500 ou um valor próprio (é a quantidade de endereços intermediários).

Abaixo aparecem o GAS estimado, a taxa de serviço estimada e o valor estimado que chega. Garanta que esse valor final seja suficiente (valores muito pequenos podem fazer a operação falhar).

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Parâmetros da transferência"><figcaption><p>Valor, carteira de destino final e número de transferências</p></figcaption></figure>

### 3. Ajuste a gorjeta Jito e o rollback da transação (opcional)

A gorjeta pode ser 0.0001 (padrão), 0.0003, 0.0008 ou um valor próprio. “Rollback da transação” vem desligado; ligado, uma falha não cobra Gas, mas exige uma gorjeta de bundle Jito mais alta (a página relata algo acima de 0.0008 SOL na prática). Em geral, não vale a pena ativar.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Configurações avançadas"><figcaption><p>Rollback da transação e gorjeta</p></figcaption></figure>

### 4. Gere as carteiras intermediárias e salve a seed phrase

Clique em “Gerar carteiras intermediárias”. A ferramenta monta a rota **localmente**.

{% hint style="danger" %}
Assim que gerar, baixe e guarde a seed phrase das carteiras intermediárias offline. Seed phrase é o mesmo que chave privada. Se você seguir sem salvar e a operação for interrompida, o dinheiro pode ficar preso nos endereços intermediários e ser difícil de recuperar. Também dá para usar “já tem a seed phrase? retomar tarefa” para continuar depois de uma interrupção.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Gerar carteiras intermediárias"><figcaption><p>Geração das carteiras intermediárias; “retomar tarefa” continua uma transferência interrompida</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Retomar tarefa interrompida"><figcaption><p>Retomar tarefa interrompida: cole as 12/24 palavras</p></figcaption></figure>

### 5. Confirme a rota e comece a transferência

A rota aparece assim: origem → N endereços intermediários → destino. Confirme de novo que a seed phrase está salva e que o destino está certo, dispare a transferência e assine na carteira. Linha de taxa: **0.0001 SOL por endereço**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Rota e estimativa de taxa"><figcaption><p>Rota da transferência e estimativa de taxa</p></figcaption></figure>

{% hint style="info" %}
A ferramenta roda no seu dispositivo. Guarde offline a seed phrase intermediária; a plataforma não guarda por você.
{% endhint %}

## Resultado e cuidados

* O destino recebe um valor próximo ao estimado e a rota pode ser acompanhada no [Solscan](https://solscan.io): operação concluída.
* A tarifa de rede real pode variar um pouco.
* Se você perder a seed phrase intermediária e a tarefa for interrompida, pode não ser possível retomar nem recuperar o valor preso.

## Perguntas frequentes

### Q: Qual a diferença em relação a uma transferência comum?

**A:** A transferência comum vai direto de A para B; a intermediária passa por vários endereços gerados no seu dispositivo antes de chegar ao destino.

### Q: Preciso mandar SOL antes para cada endereço intermediário?

**A:** Não. A ferramenta executa a rota inteira; só garanta que a carteira pagadora cubra todas as taxas e o valor enviado.

### Q: E se falhar no meio?

**A:** Se a seed phrase foi salva, use “já tem a seed phrase? retomar tarefa” para continuar. Sem ela, o risco é altíssimo.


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
