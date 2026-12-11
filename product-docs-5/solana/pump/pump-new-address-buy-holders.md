---
description: A mesma ferramenta de «compra com endereços novos»; com «devolver os tokens para a carteira principal» desligado, os tokens ficam nos endereços novos e o número de holders aumenta.
---

# Compra com novas carteiras Pump (↑Holders)

Esta página mostra o uso com «devolver os tokens para a carteira principal» **desligado**: os tokens comprados ficam nos endereços novos, o que aumenta a atividade de negociação e o número de endereços independentes que compraram e, ao mesmo tempo, o número de holders. O modo com a consolidação ativada (padrão ON) está no tutorial «Compra com novas carteiras Pump (↑Makers)». Abra [Compra com endereços novos](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers). A taxa no rodapé aparece como **0.001 SOL**; o guia diz **0.001 SOL por carteira nova** de taxa de serviço.

## Preparação

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. A chave privada da carteira de fundos (preencha apenas na página oficial).
3. O contrato do token a comprar.
4. Na carteira de fundos, deixe folga para a folga de abastecimento, o valor das compras, as gorjetas, a taxa de serviço e a taxa de rede; com a consolidação desligada, o sistema ainda reserva um pouco de SOL nos endereços novos.
5. **Custos**: taxa de **0.001 SOL**; o guia diz «taxa de serviço 0.001 SOL por carteira nova». Faixas de gorjeta de **0.0001 / 0.0003 / 0.0008** SOL.

## Passo a passo

### 1. Abra a compra com endereços novos

Acesse: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

O título da página é «Compra com endereços novos». Basta desligar «devolver os tokens para a carteira principal» para entrar no estado descrito aqui.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="Página inteira de compra com endereços novos (consolidação desligada)"><figcaption><p>Aqui «devolver os tokens para a carteira principal» está desligado e os tokens ficam nos endereços novos</p></figcaption></figure>

### 2. Escolha o token e a DEX

Em «01 Token da compra», preencha o endereço do token; a DEX vem como **Pump** por padrão. Esses controles não mudam com a chave de consolidação.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Token da compra e DEX"><figcaption><p>Preencha o token da compra; a DEX aparece como Pump</p></figcaption></figure>

### 3. Preencha a carteira de fundos

Em «02 Carteira», preencha a «Chave privada» e use «Atualizar saldo» para conferir.

{% hint style="warning" %}
Preencha a chave privada apenas na página oficial. Com a consolidação desligada, os endereços novos ficam com tokens e SOL reservado, então cuide ainda melhor da planilha que o primeiro «Começar» pode baixar.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Campo da carteira de fundos vazio"><figcaption><p>Área da chave privada da carteira de fundos; vazia, endereço e saldo aparecem como --</p></figcaption></figure>

### 4. Desligue a consolidação e defina os parâmetros

Em «03 Parâmetros de compra», defina o número de endereços, o valor da compra e deixe «devolver os tokens para a carteira principal» **desligado**. A explicação do modo desligado (texto original): os tokens comprados ficam nos endereços novos, o que aumenta a atividade de negociação e o número de endereços independentes que compraram e também o número de holders; o sistema reserva um pouco de SOL para transações ou consolidações futuras. Escolha a faixa de gorjeta.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Parâmetros de compra com a consolidação desligada"><figcaption><p>Com «devolver os tokens para a carteira principal» desligado, confira o valor da compra e a gorjeta</p></figcaption></figure>

### 5. Gere e confirme com «Começar»

A versão atual **não tem** botão «gerar carteiras». O controle equivalente é o «Começar» ainda não clicado. A nota ao lado (texto original): o primeiro clique gera as carteiras novas e baixa a planilha; o segundo clique confirma e só então as transações começam. Taxa de **0.001 SOL**.

O FAQ da página ainda diz: as chaves privadas das carteiras novas são salvas? / Não. As carteiras novas são geradas na hora, na página, e o log mostra apenas endereços e hashes, sem exportar arquivo de chave privada. Já a explicação ao lado do botão diz que o primeiro clique baixa uma planilha.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="Botão começar ainda não clicado e a explicação do download"><figcaption><p>O «Começar» ainda não clicado e a explicação «o primeiro clique gera as carteiras novas e baixa a planilha»; este tutorial não clica no botão</p></figcaption></figure>

## Resultado e cuidados

* A diferença em relação ao tutorial Makers está na chave «devolver os tokens para a carteira principal».
* Com a consolidação desligada, o número de holders aumenta, e os endereços novos precisam manter um pouco de SOL para transações ou consolidações futuras.
* O FAQ da página diz que não há exportação de arquivo de chave privada, e a explicação do botão diz que o primeiro clique baixa uma planilha; cuide você mesmo dos arquivos baixados.

## Perguntas frequentes

### Q: Qual é a diferença em relação ao tutorial Makers?

**A:** Só a consolidação: no Makers ela vem ativada (tokens voltam para a carteira principal); aqui fica desligada (tokens ficam nos endereços novos). Custos, DEX e lógica do botão de início são iguais. Detalhes no tutorial Makers.

### Q: Existe um botão «gerar carteiras»?

**A:** Não. Use «Começar»: o primeiro clique gera e baixa a planilha; o segundo confirma e negocia.

### Q: Afinal, as chaves privadas são exportadas?

**A:** O FAQ diz que não há exportação de arquivo de chave privada; a explicação do botão diz que o primeiro clique baixa uma planilha. Cuide você mesmo dos arquivos baixados.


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
