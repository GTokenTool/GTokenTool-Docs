---
description: Reunir BNB ou tokens BEP20 de vários endereços num único endereço principal, com um clique, para administrar os ativos com organização.
---

# Coleta em lote

A **ferramenta de coleta em lote do GTokenTool** junta, com um clique, os ativos de várias carteiras num só lugar. Ela oferece **coleta de ativo específico, importação de chaves privadas de vários endereços e execução totalmente automática**, o que concentra em segundos um patrimônio espalhado. A vantagem é simplificar a gestão do caixa, ganhar velocidade na consolidação e exigir quase nada de configuração. É feita para quem tem muitas contas secundárias: **investidores Web3, especialistas em airdrop e gestores de carteira**, e serve como ferramenta para organizar a matriz de carteiras e recuperar fundos com eficiência.

## Tutorial em vídeo

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Antes de começar

* Tenha as chaves privadas das carteiras de origem que vão ser coletadas, uma por linha.
* Defina o endereço de destino e o ativo que será coletado.
* Deixe uma pequena quantidade da moeda nativa em cada carteira de origem para o Gas.

## Passo a passo

### 1. Preencha as configurações da coleta

Abra a [coleta em lote](https://gtokentool.com/collection?chainId=56). Com o endereço do token em branco, a coleta é da moeda nativa; informe o endereço de destino em “Coletar para”. Em “Quanto transferir de cada carteira”, deixar em branco significa transferir tudo, preservando o suficiente para o Gas.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Endereço do token, destino da coleta e quantidade por carteira</p></figcaption></figure>

### 2. Importe as carteiras de origem

Uma chave privada por linha, ou separadas por vírgula/espaço. A chave privada é usada só na memória da página, para assinar localmente: não é enviada nem gravada em disco. Depois da importação, a página lista as carteiras reconhecidas e os saldos.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>Depois de importar, as carteiras reconhecidas e os saldos aparecem</p></figcaption></figure>

### 3. Inicie a coleta e confirme na carteira

Confira o endereço de destino e o número de carteiras e clique em “Iniciar coleta”; cada carteira paga o próprio Gas, e as que estiverem sem saldo são puladas com a explicação do motivo.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Confira e inicie a coleta</p></figcaption></figure>

## Resultado e cuidados

* A ferramenta concentra os ativos de várias carteiras de origem num único endereço de destino.
* A chave privada só assina localmente; use contas secundárias feitas para a coleta, nunca carteiras onde você guarda ativos de longo prazo.
* Faça primeiro um teste pequeno para confirmar ativos e endereços.

## Perguntas frequentes

### P: Quais ativos a coleta em lote suporta?

**R:** Coleta BNB na BSC e qualquer token BEP20 padrão; cada operação coleta apenas um tipo de ativo.

### P: Se eu errar o endereço, dá para recuperar?

**R:** Transação on-chain é irreversível: depois de enviada, o endereço não pode ser desfeito nem alterado. Confira o endereço de destino com muita atenção antes de usar.

### P: Quanto custa?

**R:** No site EVM (BNB Chain, Ethereum, Base e outros), a coleta em lote não cobra taxa de plataforma: você paga só o Gas de cada carteira, por isso cada uma precisa ter um pouco da moeda nativa, senão a transação falha. Nos sites Solana, TON, Sui e Tron, a coleta segue a tabela de cada um; veja [Taxas de serviço](../fu-wu-fei-yong.md).

### Conecte-se ao GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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

