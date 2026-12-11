---
description: Padrão experimental em que transferir já é negociar, sem swap, com cooldown entre operações para barrar front-running
---

# Token ERC-314

## Tutorial em vídeo

{% embed url="https://youtu.be/EJruZv9vP_w" %}

## 1. Apresentação

O protocolo 314 é um padrão de token experimental que existe para cortar o custo alto das negociações e o caminho cheio de aprovações do fluxo tradicional. Diferente do swap de sempre, o 314 transforma transferência em negociação:

* Comprar: você envia BNB para o endereço do contrato e recebe tokens.
* Vender: você envia tokens para o endereço do contrato e recebe BNB.
* Cooldown: cada usuário faz no máximo uma negociação a cada 30 segundos.
* Pool travado: dentro do intervalo de blocos definido, o projeto não consegue retirar a liquidez.

## 2. Passo a passo

Aviso: instale antes a extensão da MetaMask. Tutorial: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### (1) Conecte a carteira

Abra a página de criação: [https://token.gtokentool.com/#/](https://token.gtokentool.com/#/), clique no canto superior direito, conecte a MetaMask e troque para a mainnet (aqui usamos a testnet da BSC como exemplo).

Observação: a rede usada é a mesma em que a carteira está.

Ao terminar, o “endereço da carteira” aparece na tela, como na imagem:

<figure><img src="https://lh7-us.googleusercontent.com/2gNL5Tmk66SC-5n-yP0q19PqA9mMByVVBFVPL06RtlpuPGp4dEzc1c7pNFsAV9SFE-9jfi-XGST3CXL4XZ524Jd2rHHPLsjaObZ-2doNmmVO4DZvMmjZDrlrcwKdYdLDnH4a9hUHSpjFIUreeHG3dF4" alt=""><figcaption><p>Conecte a carteira</p></figcaption></figure>

### (2) Escolha o modelo de token

Abra a lista suspensa e escolha “ERC314”.

<figure><img src="https://lh7-us.googleusercontent.com/qvc8KnVqywG9WzZDdcABeWpjHI5qO6CEHBQbDGj4r3lxOMc7HRcIUpQeqBqp-OecfoB6W6m2fbnxEX1OuJfHmIPE1PKqx_9oI9DZGUrUTJfRWHC-2dmQi6oOytQRWcorwnctEYmX3mEAlXYV5Pd4PlI" alt=""><figcaption><p>Escolha ERC314</p></figcaption></figure>

### (3) Preencha as informações do token

Preencha os campos na ordem. Suponha que o token se chame “G TOKEN”:

* **Nome completo do token:**&#x47; TOKEN
* **Símbolo do token:**&#x47; T
* **Decimais:**&#x31;8 (casas depois da vírgula)
* **Oferta total:**&#x31;0000 (quantidade de tokens)
* **Imposto de marketing (%):**&#x32; (número inteiro)
* **Imposto de queima (%):**&#x32; (número inteiro)
* **Endereço da carteira de marketing:**&#x30;x89ed16F6BCb78d05d38E4765C10CF89e2a782D77
* **Saldo de tokens para a liquidez:**&#x32;000 (quanto vai para o pool; não pode passar da oferta total)
* **Bloquear por N horas:**&#x33;7025
* **Imposto de dividendos para holders (%):**&#x33; (número inteiro)
* **Quantidade mínima para receber dividendos:**&#x31;000
* **Queima do pool por hora (‰):**&#x35;

<figure><img src="https://lh7-us.googleusercontent.com/8b8YwuccKdRGR7aP1j0k-ae-xjdyBDw7Ylspd1UZQxkG86WRUVu49i5MNrK_ELZVMN3nT9rgsuXcSGAar794UxHt2rLLULRwZ9ovb1BLUmQFREvBTo2qtaAOWrej4rQOCxFalzf9LgOJfAACh_KEaHk" alt="" width="563"><figcaption><p>Preencha as informações do token</p></figcaption></figure>

Depois de preencher, clique em “`Criar token`”, pague o Gas e pronto.

## Perguntas frequentes

### Q: Por que o token só transfere e não negocia?

**A:** Depois de criado, o token só pode ser transferido. Para poder ser negociado, é preciso criar um pool de liquidez na PancakeSwap. Tutorial: [https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity](https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity)

### Q: Em que moeda a carteira de marketing recebe?

**A:** A carteira de marketing e os dividendos para holders pagam na moeda de Gas da chain — na BNB Chain, em BNB.

### Q: Se eu renunciar às permissões, a carteira de marketing continua funcionando?

**A:** Sim. Se a carteira de marketing for a mesma da permissão, renunciar não afeta nada do que ela faz: continua podendo adicionar e retirar liquidez e controlar o pool.

### Q: Como calcular o preço inicial do token?

**A:** Preço inicial = “saldo de tokens para a liquidez” ÷ “quantidade do primeiro envio de BNB”.

### Q: O protocolo 314 aceita USDT ou WBNB para negociar ou formar par?

**A:** Não. No protocolo 314 as negociações acontecem apenas em BNB.

### Q: Por que o Ave não mostra o gráfico de candles?

**A:** O Ave tem atraso: depois de criar o pool, é preciso haver algumas negociações para o gráfico aparecer.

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
