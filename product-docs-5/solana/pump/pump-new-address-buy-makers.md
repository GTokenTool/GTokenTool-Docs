---
description: Crie novos endereços em lote com uma carteira de fundos e compre em sequência; a opção «devolver os tokens para a carteira principal» vem ativada.
---

# Compra com novas carteiras Pump (↑Makers)

A «compra com endereços novos» cria vários endereços Solana novos em lote, e a mesma carteira de fundos abastece cada um e compra o token. As compras rodam carteira por carteira, em sequência. Com «devolver os tokens para a carteira principal» ativado (padrão), os tokens comprados voltam automaticamente para a carteira principal: você aumenta a atividade de negociação e o número de endereços independentes que compraram, mas não o número de holders. A taxa no rodapé aparece como **0.001 SOL**; o guia da mesma página diz **0.001 SOL por carteira nova** de taxa de serviço.

## Preparação

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. A chave privada da carteira de fundos (preencha só na página oficial, em «02 Carteira»; não envie para ninguém nem cole em conversas).
3. O contrato do token a comprar.
4. Na carteira de fundos, deixe folga para: o abastecimento de cada endereço novo, o valor das compras, as gorjetas, a taxa de serviço e a taxa de rede; com a consolidação ativada, some o aluguel da ATA.
5. **Custos**: o rodapé do formulário diz «taxa 0.001 SOL»; o guia diz «taxa de serviço 0.001 SOL por carteira nova». As faixas de gorjeta são **padrão 0.0001** / **rápido 0.0003** / **turbo 0.0008** SOL, com opção personalizada.

## Passo a passo

### 1. Abra a página de compra com endereços novos

Acesse: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

O título da página é «Compra com endereços novos». Na barra do topo, confirme **Solana Mainnet**; sem conexão, aparece **Connect**. Por padrão, «devolver os tokens para a carteira principal» vem ativado.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="Página inteira de compra com endereços novos (consolidação ativa)"><figcaption><p>Tela completa sem conexão: token da compra, carteira de fundos, parâmetros de compra e de execução; «devolver os tokens para a carteira principal» vem ativado</p></figcaption></figure>

### 2. Escolha o token e a DEX

Em «01 Token da compra», preencha conforme «selecione ou informe o endereço do token». A DEX vem como **Pump** por padrão (este tutorial não altera essa lista).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Formulário de token e DEX vazio"><figcaption><p>Selecione ou informe o endereço no token da compra; a DEX aparece como Pump</p></figcaption></figure>

### 3. Preencha a chave privada da carteira de fundos

Em «02 Carteira», preencha o campo «Chave privada» com a chave da carteira de fundos, conforme a dica «informe a chave privada». Dá para clicar em «Atualizar saldo» para conferir endereço, saldo de SOL e saldo de TOKEN (vazio aparece como --).

{% hint style="warning" %}
Preencha a chave privada apenas na página oficial, e nunca a envie para outras pessoas nem cole em conversas. Depois de preencher, confira o saldo antes de continuar.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Campo de chave privada da carteira de fundos vazio"><figcaption><p>Preencha a carteira de fundos em «Chave privada»; sem preencher, endereço e saldo ficam em --</p></figcaption></figure>

### 4. Defina os parâmetros de compra e a gorjeta

Em «03 Parâmetros de compra», ajuste:

* Número de endereços de compra: há presets de **4 / 40 / 100 / 500 / 1000** ou um número personalizado.
* «Valor da compra · aleatório»: desligado, você preenche um «valor da compra» único (o exemplo padrão do site é 0.00001 SOL).
* «Devolver os tokens para a carteira principal»: neste tutorial fica **ativado**. Ativado, a explicação diz: os tokens comprados voltam automaticamente para a carteira principal, aumentando a atividade de negociação e o número de endereços independentes que compraram, sem aumentar o número de holders. Para deixar os tokens nos endereços novos e aumentar o número de holders, veja o tutorial «Compra com novas carteiras Pump (↑Holders)» (mesma ferramenta, chave desligada).
* Gorjeta: **padrão 0.0001** / **rápido 0.0003** / **turbo 0.0008**, ou valor personalizado.

### 5. Confira os custos e comece

Em «04 Parâmetros de execução», o botão ainda não clicado é «Começar». A explicação abaixo dele (texto original): o primeiro clique gera as carteiras novas e baixa a planilha; o segundo clique confirma e só então as transações começam. A linha de taxa mostra **0.001 SOL**. Esta página não tem um botão separado de «gerar carteiras»; o equivalente é o «Começar» ainda não clicado.

O guia da mesma página ainda diz: taxa de serviço de 0.001 SOL por carteira nova; a pré-checagem de saldo é «quantidade × (0.009 ou 0.006 de folga de abastecimento + valor da compra + gorjeta + taxa de serviço + 0.000005)», somando o aluguel da ATA quando a consolidação está ativa.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Parâmetros de compra, botão começar e taxa"><figcaption><p>Defina o número de endereços, o valor, a chave de consolidação e a gorjeta; confira a explicação ao lado de «Começar» e a taxa de 0.001 SOL</p></figcaption></figure>

## Resultado e cuidados

* As compras rodam em **sequência**, carteira nova por carteira nova, e não em bundle no mesmo bloco.
* Com a consolidação ativada (padrão), os tokens voltam para a carteira de fundos e o número de holders não aumenta por causa desta ferramenta.
* O primeiro «Começar» gera as carteiras novas e baixa a planilha; só o segundo clique negocia. Guarde bem o arquivo baixado; este tutorial não exibe chaves geradas nem resultados enviados.
* O FAQ da página diz que «nenhum arquivo de chave privada é exportado», enquanto a explicação ao lado do botão diz que o primeiro clique baixa uma planilha. Cuide você mesmo dos arquivos baixados.

## Perguntas frequentes

### Q: Qual é a diferença entre a consolidação ligada e desligada?

**A:** Ligada (padrão desta página): os tokens voltam automaticamente para a carteira principal, o que aumenta sobretudo a atividade e o número de compras de endereços independentes. Desligada: os tokens ficam nos endereços novos, o que aumenta o número de holders, e o sistema reserva um pouco de SOL. O passo a passo com a chave desligada está no tutorial Holders.

### Q: Qual é a taxa de serviço?

**A:** O rodapé do formulário diz 0.001 SOL; o guia diz 0.001 SOL por carteira nova. Garanta que a carteira de fundos passe na pré-checagem de saldo da página.

### Q: Por que não existe um botão «gerar carteiras»?

**A:** A versão atual não tem esse controle separado. A explicação ao lado de «Começar» diz: o primeiro clique gera as carteiras novas e baixa a planilha; o segundo clique confirma e só então as transações começam.

### Q: As chaves privadas das carteiras novas são exportadas?

**A:** O FAQ da página diz que não: as carteiras novas são geradas na hora, na página, e o log mostra apenas endereços e hashes, sem exportar arquivo de chave privada. Já a explicação ao lado do botão diz que o primeiro clique baixa uma planilha. Cuide você mesmo de qualquer arquivo baixado.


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
