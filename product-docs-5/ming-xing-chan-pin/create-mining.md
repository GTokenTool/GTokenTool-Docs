---
description: "Crie um pool de staking de mineração: defina a recompensa diária, a duração, o período de bloqueio e a comissão de indicação; o usuário faz staking e minera recompensas por segundo."
---

# Criar staking de mineração

Staking de mineração é deixar tokens em um pool e receber outro token de forma contínua ao longo do tempo. Quanto mais o usuário deposita e quanto mais tempo fica, mais recompensa acumula; o acúmulo é por segundo, dá para resgatar quando quiser e, ao retirar o staking, ele recebe os tokens de volta.

A ferramenta de staking de mineração da GTokenTool implanta o pool com um clique: basta definir o horário de início, a duração, a recompensa diária e o período de bloqueio. Depois de criado, o usuário faz staking, retira e resgata os rendimentos na página do pool, e o projeto completa os dados e ajusta o período de bloqueio na página de gestão.

## Antes de começar

1. Uma carteira EVM ([instalar a MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), com moeda nativa para a taxa de implantação e o Gas.
2. Definir os dois tokens:
   * **Token de staking**: o token que o usuário deposita.
   * **Token de recompensa**: o que o usuário minera, distribuído pela carteira do criador.
3. Separar o token de recompensa em quantidade suficiente: **recompensa total = recompensa diária × dias de mineração**. Na implantação ele é autorizado para o pool que vai ser criado, e o pool puxa da carteira do criador.
4. Decidir se haverá staking mínimo e máximo por endereço, comissão de indicação e período de bloqueio.

## Passo a passo

### 1. Conecte a carteira e escolha a rede

Abra [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56), conecte a carteira e escolha a rede. A taxa de implantação aparece conforme a rede atual.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Preencha os parâmetros do pool</p></figcaption></figure>

### 2. Preencha os parâmetros

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Informe o token de staking, o de recompensa e a recompensa diária</p></figcaption></figure>

* **Início**: a contagem começa nesse horário; pode ser uma data futura.
* **Duração (dias)**: por quantos dias o pool funciona.
* **Token de staking**: o endereço do ERC-20 que o usuário deposita.
* **Token de recompensa**: o endereço do token que o usuário minera. A página lê o nome e as casas decimais sozinha.
* **Endereço do proprietário**: o administrador do pool, que pode alterar os dados do projeto e o período de bloqueio. Por padrão, a carteira atual.
* **Recompensa diária**: quanto do token de recompensa é distribuído por dia; aceita decimais.

### 3. Limites opcionais

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Defina período de bloqueio, limite por endereço e outros limites opcionais</p></figcaption></figure>

* **Staking máximo**: o máximo que cada endereço pode depositar.
* **Staking mínimo**: o mínimo que cada endereço precisa depositar.
* **Comissão de indicação (%)**: o indicante recebe uma parte do rendimento de mineração de quem ele indicou.
* **Período de bloqueio (dias)**: depois de depositar, o usuário espera esses dias para retirar; 0 significa sem bloqueio.

A página calcula o “total de recompensas” em tempo real: confira se ele bate com o saldo do token de recompensa na carteira antes de enviar.

### 4. Confira as taxas e crie

Na parte de baixo aparece a taxa de implantação. Depois de conferir os parâmetros, clique em `confirmar criação do staking` e, na carteira, autorize o token de recompensa e pague a taxa de implantação e o Gas. Se a autorização já cobrir o valor, ela é pulada e a implantação vai direto.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Confira a taxa de implantação e crie o pool</p></figcaption></figure>

## Resultado e cuidados

* O pool aparece na [lista de staking de mineração](https://www.gtokentool.com/miningList), onde o usuário busca pelo endereço do token de staking e entra na página do pool.
* A página do pool mostra número de participantes, total depositado, início e fim, total distribuído, duração do bloqueio e os tokens de staking e de recompensa. É ali que o usuário deposita, retira e resgata os rendimentos.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>Dados on-chain exibidos na página do pool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>O usuário deposita e resgata rendimentos</p></figcaption></figure>

* O proprietário, em [Gestão do pool](https://www.gtokentool.com/mining/info?chainId=56), pode:
  * alterar nome do projeto, descrição, site, Telegram, Twitter e YouTube, que aparecem na página de staking;
  * alterar o período de bloqueio, que passa a contar a partir do último depósito do usuário;
  * consultar dados on-chain, como total depositado e saldo de recompensas.
* Fora os dados do projeto e o período de bloqueio, recompensa, duração e limites não podem ser alterados depois da criação.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>Página de gestão do pool</p></figcaption></figure>

## Perguntas frequentes

### P: Como a recompensa é calculada?

**R:** Por segundo, acumulada. A recompensa diária do pool é fixa e cada usuário recebe a parte proporcional ao seu depósito dentro do total depositado; o valor pendente mostrado na página é uma leitura on-chain em tempo real e pode ser resgatado quando quiser.

### P: Os tokens que o usuário deposita são levados embora?

**R:** Não. Durante o staking os tokens ficam sob a custódia do contrato do pool e voltam para o usuário na retirada. O criador precisa separar o token de recompensa, não o token depositado pelos usuários.

### P: Dá para retirar durante o período de bloqueio?

**R:** Não. O bloqueio conta a partir do último depósito do usuário, e a retirada só é liberada depois que ele termina. Durante o bloqueio ainda é possível resgatar as recompensas já geradas.

### P: Dá para mudar a recompensa diária ou a duração depois de criado?

**R:** Não. Esses dois parâmetros estão no contrato. O proprietário pode alterar os dados do projeto e o período de bloqueio; o resto exige criar um pool novo.

### P: O que acontece quando o pool de recompensas acaba?

**R:** O staking continua funcionando, mas não gera recompensa nova até o projeto repor o token de recompensa.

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
