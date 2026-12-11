---
description: Compre o token direto nos endereços informados, sem que os tokens passem antes pela carteira de fundos.
---

# Compra direcionada

A compra direcionada compra o token direto nos endereços que você informar, um por linha, sem passar pela carteira de fundos. O pagamento pode ser em SOL, USDC ou USDT, e você escolhe a casa de negociação. Cada compra custa 0.001 SOL de taxa de serviço, cobrada dentro da própria transação de compra. O bot tenta cada endereço da lista uma vez e para sozinho.

## Antes de começar

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. O endereço do token a comprar e os endereços que vão receber o token (um por linha).
3. Uma carteira de fundos, importada em “carteira de fundos” pelo campo “chave privada”; não existe um botão chamado “importação local”. Não envie a chave privada a ninguém nem deixe aparecer em conversa ou print. Este guia não mostra o campo de chave privada preenchido.
4. O token de pagamento em quantidade suficiente na carteira de fundos (SOL por padrão ao abrir a página; USDC ou USDT também funcionam) e SOL suficiente para a taxa de serviço de 0.001 SOL, a tarifa de rede e o aluguel de criação da conta de token quando o endereço de destino ainda não tem uma.
5. O endereço antigo `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` redireciona para a entrada atual.

## Passo a passo

### 1. Abra a página e confirme a rede

Abra a página de compra direcionada: [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

Clique em **Connect** no canto superior direito e confirme a rede **Solana Mainnet**. As capturas deste guia são do estado vazio, sem carteira conectada.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Página de compra direcionada, com Connect e Solana Mainnet no canto superior direito"><figcaption><p>Entre na página de compra direcionada, conecte a carteira e confirme a rede Solana Mainnet</p></figcaption></figure>

### 2. Informe o token, a moeda de pagamento e a DEX

Em “01 token a comprar”, preencha o campo “token a comprar” com o endereço do token; a dica do campo é “informe o endereço do token”.

As opções de pagamento são: SOL nativo (padrão ao abrir a página), stablecoin USDC e stablecoin USDT.

A “escolha de DEX” vem em Raydium CLMM ao abrir a página. O menu tem 10 itens, nesta ordem: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump (site oficial), PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca. A descrição da página pode escrever Pump.fun ou Boop.fun; nos passos, vale o rótulo do menu. Ao escolher uma DEX, o “caminho de negociação atual” mostra da moeda de pagamento até o “token alvo”, com o selo da casa correspondente.

A descrição da página informa: o slippage é fixo em 10% (1000 bps). Não há campo para alterar slippage.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Moeda de pagamento e escolha de DEX, primeira metade do menu"><figcaption><p>Moeda de pagamento padrão SOL; DEX padrão Raydium CLMM. A primeira metade do menu tem Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk e Pump (site oficial)</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="Segunda metade do menu de escolha de DEX"><figcaption><p>A segunda metade do menu tem PumpFun Swap, BoopFun, Moonit, Meteora (Believe) e Orca</p></figcaption></figure>

### 3. Importe a carteira de fundos

Em “02 carteira de fundos”, o campo se chama “chave privada”, o estado vazio mostra o selo “ainda não importada” e a dica do campo é “informe a chave privada no formato Base58”. O botão “Ler carteira”, à direita, fica indisponível antes da importação. Depois de importar, você vê o endereço, o saldo em SOL e o saldo de TOKEN.

Preencha a chave privada apenas na página oficial e nunca a envie a ninguém. As capturas deste guia ficam sem importação e não mostram a chave preenchida.

Todas as taxas saem da carteira de fundos: 0.001 SOL por compra, a tarifa de rede e o aluguel quando o destino ainda não tem a conta do token.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Carteira de fundos: chave privada, ainda não importada, ler carteira"><figcaption><p>A carteira de fundos é importada por “chave privada”. Sem importação aparece “ainda não importada” e “ler carteira” fica indisponível</p></figcaption></figure>

### 4. Informe os endereços que vão receber o token

Em “03 parâmetros de compra”, preencha “endereços que vão receber o token” com os destinos; a dica é “um endereço de carteira por linha”. Abaixo aparece “um endereço por linha · quantidade após remover duplicados”, que começa em 0.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Endereços que vão receber o token, estado vazio"><figcaption><p>Preencha um endereço de recebimento por linha; a quantidade sem duplicados aparece abaixo</p></figcaption></figure>

### 5. Defina o valor da compra

Por padrão, “valor da compra · aleatório” está desligado e o campo único “valor da compra” vem com 0.00001 SOL (valor fixo). Ajuste conforme a necessidade real e não fique no padrão da página, a menos que você realmente queira comprar tão pouco.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Valor fixo padrão de 0.00001 SOL"><figcaption><p>“Valor da compra · aleatório” vem desligado e o “valor da compra” é 0.00001 SOL</p></figcaption></figure>

Se quiser valor aleatório, ative “valor da compra · aleatório” e preencha “mínimo” e “máximo”. A página explica: o valor aleatório é sorteado uma única vez e todos os endereços usam o mesmo número nesta rodada; para valor exato, use o valor fixo.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Mínimo e máximo depois de ativar o valor aleatório"><figcaption><p>Com “valor da compra · aleatório” ativado, preencha mínimo e máximo</p></figcaption></figure>

### 6. Clique em “Iniciar” e acompanhe o log

Em “04 parâmetros de execução”, o botão em repouso é “Iniciar”, com “taxa 0.001 SOL” à direita. As colunas do “log de execução” são #, hora, endereço da carteira e HASH. O estado vazio avisa: “cada execução aparece aqui com a carteira, a hora e o hash da transação”.

Depois de clicar em “Iniciar”, os endereços são comprados um a um, em sequência. O bot para sozinho no último endereço; a página explica que também dá para parar no meio. Uma linha que falha vai para o log e o bot segue para o próximo endereço. Mantenha a página aberta até a tarefa terminar. Este guia não tem captura de resultado.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Parâmetros de execução: iniciar, taxa de 0.001 SOL, log vazio"><figcaption><p>Clique em “Iniciar”. A taxa é de 0.001 SOL e o log vazio mostra o texto explicativo</p></figcaption></figure>

## Resultado e cuidados

* O token é comprado direto nos endereços de recebimento listados, sem passar pela carteira de fundos.
* Cada compra custa 0.001 SOL de taxa de serviço, cobrada dentro da própria transação, mais a tarifa de rede da Solana. Se o destino ainda não tiver a conta do token, o aluguel de criação também sai da carteira de fundos.
* O slippage é fixo em 10% (1000 bps) e não pode ser alterado nesta página.
* Não envie a chave privada da carteira de fundos a ninguém nem a deixe aparecer em prints.
* Com a tarefa rodando, mantenha a página aberta. Cada compra é uma transação on-chain de verdade.

## Perguntas frequentes

### Q: Como a compra direcionada cobra?

**A:** Cada compra custa 0.001 SOL de taxa de serviço, cobrada dentro da própria transação. Some a tarifa de rede da Solana; se o destino ainda não tiver a conta do token, o aluguel de criação sai da carteira de fundos.

### Q: Quais moedas posso usar para pagar? Quais DEX são suportadas?

**A:** O pagamento é em SOL, USDC ou USDT, com SOL como padrão ao abrir a página. Os rótulos do menu de DEX são: Raydium AMM, Raydium CPMM, Raydium CLMM (padrão), Bonk, Pump (site oficial), PumpFun Swap, BoopFun, Moonit, Meteora (Believe) e Orca. O slippage fica fixo em 10%.

### Q: Existe um botão “importação local” na página?

**A:** Não. Na área da carteira de fundos aparecem “chave privada”, o selo “ainda não importada”, a dica “informe a chave privada no formato Base58” e o “Ler carteira”, indisponível antes da importação.

### Q: Com o valor aleatório ativado, cada endereço recebe um valor diferente?

**A:** Não. A faixa é sorteada uma única vez, antes da primeira compra, e todos os endereços usam esse número na rodada. Para valor exato, use o valor fixo.

### Q: E se um dos endereços falhar?

**A:** A linha é marcada como falha no log e o bot passa para o próximo endereço. A rodada só termina no último endereço ou quando você para no meio.

### Q: A chave privada da carteira de fundos é enviada para algum lugar?

**A:** Preencha apenas na página oficial e nunca envie a chave a ninguém. Este guia não mostra o campo de chave privada preenchido.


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
