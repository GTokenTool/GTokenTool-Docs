# Como fazer coleta em lote na Tron

A ferramenta de coleta em lote da GTokenTool reúne TRX ou ativos TRC-20 de várias carteiras em um único endereço: cole as chaves privadas das carteiras de origem, defina o destino e o valor, e a ferramenta assina e envia transação por transação.

A taxa da plataforma é de **2 TRX por endereço coletado**, com a energia da rede por fora; se o endereço de origem não tiver energia, a ferramenta aluga **65.000** de energia antes de enviar. As chaves privadas ficam apenas na memória desta página, para assinatura local.

## Tutorial em vídeo

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Antes de começar

1. Um endereço de destino para receber os ativos.
2. A lista de chaves privadas das carteiras de origem, uma por linha. De preferência, use apenas carteiras temporárias criadas para a coleta e nunca cole a chave da carteira principal.
3. Cada carteira de origem paga a própria taxa de rede; endereços sem saldo para a taxa aparecem como exceção.
4. Para coletar TRC-20, tenha o endereço do contrato do token; para TRX, deixe em branco.

## Passo a passo

### 1. Abra a página de coleta

Abra: [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect)

A coleta em lote não exige conectar a carteira principal: os ativos vêm das chaves privadas coladas abaixo, e o endereço de destino é informado à parte.

### 2. Defina o destino da coleta

* **Endereço do contrato do token:** em branco coleta TRX; preenchido com um contrato TRC-20, coleta esse token. Coletar TRC-20 não leva o TRX da carteira junto.
* **Coletar para:** o endereço que recebe os ativos; todas as carteiras de origem transferem para ele.
* **Quanto transferir por carteira:** em branco significa o **saldo inteiro** do ativo; também dá para fixar uma quantidade.

Na coleta de TRX, a taxa de serviço e a de banda saem da carteira de origem.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Definição do destino da coleta"><figcaption><p>Informe o endereço de coleta e quanto transferir por carteira</p></figcaption></figure>

### 3. Importe as carteiras de origem

Cole as chaves privadas no campo, uma por linha; também aceita separação por vírgula ou espaço.

A chave é usada apenas na memória desta página, para assinar localmente: não é enviada, não fica salva no navegador e não vai para nenhum servidor. Use só carteiras temporárias de coleta e nunca cole a chave da carteira principal.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Importação das carteiras de origem"><figcaption><p>Uma chave por linha; a assinatura é local</p></figcaption></figure>

### 4. Confira as taxas e os endereços com problema

* **Taxa de serviço:** 2 TRX por endereço coletado, somados antes do envio.
* **Energia da rede:** à parte. Se o endereço de origem não tiver energia, a ferramenta aluga 65.000 antes de enviar; na coleta de TRX, esse custo sai da carteira de origem.

Endereços sem saldo para a taxa são listados como exceção e não são assinados.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Conferência das taxas"><figcaption><p>Confira a taxa de 2 TRX por endereço e clique em «Iniciar coleta»</p></figcaption></figure>

### 5. Comece a coleta

Clique em «Iniciar coleta» e confirme conforme as instruções. As transações saem em lotes de 5, e a consulta de saldo roda 4 endereços em paralelo.

Com «Quanto transferir por carteira» em branco, vai o saldo inteiro; com um valor fixo, cada carteira de origem transfere só aquilo e o resto fica onde está.

{% hint style="warning" %}
Sem informar quantidade, a ferramenta leva todo o ativo das carteiras. Na primeira vez, rode com uma carteira pequena, confirme que o destino e os valores estão certos e só depois use a lista completa.
{% endhint %}

## Resultado e cuidados

* A taxa é de 2 TRX por endereço coletado, com a energia da rede à parte.
* Coletar TRC-20 não mexe no TRX da carteira; coletar TRX desconta a taxa de serviço e a de banda.
* «Quanto transferir por carteira» em branco significa saldo inteiro; com valor fixo, o que sobra fica na carteira original.
* Endereços de origem sem energia têm 65.000 de energia alugados antes do envio; na coleta de TRX, o custo sai da própria carteira.
* A chave privada só existe na memória desta página para assinar; não é enviada a servidor nem gravada no navegador.

## Dúvidas frequentes

### P: A chave privada é enviada para algum lugar?

**R:** Não. Ela fica só na memória da página, a transação é montada e assinada no navegador e apenas a transação já assinada é transmitida.

### P: Por que testar antes com uma carteira pequena?

**R:** A coleta movimenta ativos reais a partir das chaves que você colou. Rodar com uma carteira pequena confirma que destino e valores estão certos antes de usar a lista inteira.

### P: Para que servem os 2 TRX?

**R:** É a taxa de serviço por endereço coletado. A energia necessária para a transferência é outra conta, e é alugada na hora se a origem não tiver energia.

### P: Dá para deixar um saldo na carteira?

**R:** Dá. Informe um valor fixo em «Quanto transferir por carteira» e o restante continua na carteira original.

### P: Coletar TRC-20 leva o TRX junto?

**R:** Não. A coleta de TRC-20 transfere só o token; apenas a coleta de TRX mexe no TRX da carteira.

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
