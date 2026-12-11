---
description: Guia auxiliar para criar e remover pools nas interfaces oficiais da Raydium (padrão / CPMM), com comparação ao CreatePool do GTokenTool.
---

# Adicionar / remover liquidez Raydium V3

Na documentação da comunidade, “Raydium V3” costuma designar o caminho de **pool padrão sem OpenBook próprio e com custo menor (CPMM etc.)**. Os textos dos botões seguem a interface atual do site da Raydium; no GTokenTool, o equivalente é a opção **CPMM** (e também **CLMM**) do CreatePool.

## Tutorial em vídeo

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Antes de começar

1. Uma carteira Solana; o token precisa estar de acordo com as exigências da Raydium para autoridades de congelamento/mint (o comum é renunciar ao congelamento).
2. Reserve a taxa de criação (na CPMM oficial costuma ficar na casa de **0.2 SOL**) e a tarifa de rede; o GTokenTool cobra ainda **0.08 SOL por pool**.
3. Tenha em mente: algumas ferramentas de sniper e de monitoramento de terceiros não suportam CPMM/CLMM por completo.

## Passo a passo

### Recomendado: GTokenTool

1. Abra [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Escolha **CPMM** (multiplicação constante padrão) ou **CLMM**.
3. Informe o par e as quantidades/preço → assine. Detalhes em [Criar liquidez Raydium CPMM](../liquidity-management/raydium-cpmm-create-liquidity.md) e [Adicionar liquidez stablecoin (CLMM) Solana](../liquidity-management/raydium-clmm-create-liquidity.md).

### Criação na interface oficial (auxiliar)

1. Abra [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (ou a entrada de liquidez na navegação do site) e conecte a carteira. O idioma pode ser trocado nas configurações do canto superior direito:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Escolha criar → AMM padrão / CPMM (para liquidez concentrada, escolha CLMM; a operação é mais complexa).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Informe a quantidade do token, a quantidade de cotação, o horário de abertura e o preço inicial → inicialize e confirme na carteira.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Sobre o horário de abertura, a Raydium costuma mostrar UTC e o fuso local lado a lado:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Guarde as informações do pool mostradas na mensagem de sucesso.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Remover liquidez

* Na interface oficial: encontre o pool padrão em Portfolio / Minhas posições e remova na proporção desejada.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Ou use o [remover liquidez](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) do GTokenTool.

Se você definiu um horário de abertura futuro, a posição pode não aparecer antes dele.

## Perguntas frequentes

### Q: Quais são as vantagens da V3/CPMM em relação à V2 antiga?

**A:** Em geral não é preciso criar Market ID na mão, o custo de criação é menor e o suporte a Token-2022 é melhor. A desvantagem é que parte das ferramentas antigas ainda pode não estar adaptada.

### Q: Não renunciei à autoridade de congelamento. E agora?

**A:** Vá em [gestão de token](https://sol.gtokentool.com/zh-CN/Token/management), renuncie ao congelamento e tente de novo; se continuar falhando, limpe o cache ou troque de rede e repita.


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
