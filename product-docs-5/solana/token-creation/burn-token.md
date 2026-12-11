---
description: Destrua uma quantidade de tokens da carteira conectada e reduza a oferta total. A queima não tem volta.
---

# Queimar token Solana

A ferramenta de queima do GTokenTool serve para destruir tokens da sua carteira: depois da queima, essa quantidade sai permanentemente da carteira e a oferta total do token diminui na mesma medida. Não precisa escrever contrato: escolha o token, informe a quantidade e confirme na carteira.

Projetos costumam usar a queima para executar planos de deflação ou ações de burn, demonstrando compromisso de longo prazo com a comunidade. Só lembre: queimar, por si só, não garante alta de preço.

## Preparação

1. Uma carteira Solana, como a Phantom ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL suficiente na carteira. A queima custa 0.01 SOL; a tarifa de rede é paga à parte pela carteira conectada.
3. O endereço do contrato do token a queimar e a quantidade pretendida. Os tokens precisam estar na carteira conectada.

## Passo a passo

### 1. Conecte a carteira

Abra a página de queima do [GTokenTool](https://www.gtokentool.com): [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

Clique em conectar carteira no canto superior direito, escolha a Phantom e selecione **Main** (mainnet) no seletor de rede. As imagens abaixo foram feitas na testnet; na operação real, escolha Main.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Conectar a carteira e escolher a rede</p></figcaption></figure>

### 2. Informe o token a queimar

Preencha o endereço do token no campo. Quando o carregamento termina, a página mostra as informações do token — confirme que é o que você quer queimar.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Informar o token e carregar as informações</p></figcaption></figure>

### 3. Defina a quantidade

Em “Quantidade a queimar”, digite direto ou clique em 25%, 50%, 75% ou tudo para preencher na proporção. Abaixo do campo aparece o saldo disponível para queima na carteira, para você conferir.

{% hint style="warning" %}
A queima não tem volta: os tokens destruídos saem de circulação em definitivo e não podem ser recuperados.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Informar ou escolher a quantidade a queimar</p></figcaption></figure>

### 4. Envie a queima

Confira a quantidade mais uma vez, clique em “`Confirmar queima`” e confirme a transação na janela da carteira. Quando a transação termina, a página avisa que a queima deu certo.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Confirmação na carteira</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Aviso de queima concluída</p></figcaption></figure>

## Resultado e cuidados

* Depois do aviso de sucesso, o saldo na carteira e a oferta total do token diminuem na mesma medida.
* Antes de queimar, confirme que você entende o objetivo da queima e o efeito dela na economia do projeto.
* A queima é irreversível: uma vez executada, os tokens saem de circulação para sempre. Revise a quantidade antes de enviar — um número errado pode gerar perda financeira inesperada.

## Perguntas frequentes

### Q: O que significa “fechar a conta”?

**A:** Cada vez que você recebe um tipo novo de token, a Solana cria automaticamente uma conta de armazenamento desse token no seu endereço. “Fechar a conta” significa destruir todos os tokens dessa conta e encerrá-la. Isso não afeta a sua carteira em si, pode ficar tranquilo.

### Q: Dá para destruir NFT?

**A:** Aqui o termo se refere ao comprovante de LP obtido ao adicionar liquidez. Na Orca, adicionar liquidez gera um NFT, e queimar esse NFT ainda não é suportado; por enquanto dá para queimar o LP da Raydium e da Meteora.

### Q: Depois de queimar o pool, posso retirar a liquidez?

**A:** Não. Depois de queimar, a liquidez não pode mais ser retirada.

### Q: Dá para desfazer uma queima?

**A:** Não. Depois da queima, os tokens são removidos em definitivo.

### Q: Queimar faz o preço subir na hora?

**A:** A queima em si não garante alta de preço, mas reduzir a oferta pode criar efeito de escassez.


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
