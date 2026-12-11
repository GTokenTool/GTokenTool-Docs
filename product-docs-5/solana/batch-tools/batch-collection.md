---
description: "Coleta em lote na Solana: junta o SOL ou os tokens de várias carteiras em um único endereço de destino."
---

# Coleta em lote Solana

A ferramenta de coleta em lote do GTokenTool leva o SOL ou os tokens SPL de **várias carteiras** para **um único endereço de destino**. Você importa as carteiras a coletar, escolhe o modo (“enviar tudo / coletar quantidade / manter saldo”), executa em lote e deixa de fazer transferência por transferência.

A taxa de serviço da plataforma é de **0.0005 SOL por endereço** (contando apenas os endereços efetivamente coletados). Segundo a própria página, cada transação costuma empacotar cerca de **8** carteiras de SOL ou cerca de **5** carteiras de token; o número que vale é o aviso mostrado antes de enviar.

## Tutorial em vídeo

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) para conectar à página e conferir o resultado.
2. As chaves privadas das carteiras a coletar (ou as carteiras já salvas no “assistente de carteiras local”) e o endereço que vai receber tudo.
3. Um pouco de SOL em cada carteira de origem para a tarifa de rede; a taxa de serviço é cobrada por endereço coletado.
4. Rede **Mainnet (Main)** selecionada. As capturas podem mostrar “Connect”; conecte a carteira e escolha a mainnet.
5. Antes de importar chaves privadas, prefira carteiras com pouco saldo, usadas só para coleta. A chave é usada apenas para assinar no front-end e não é enviada a servidor, mas cuide da segurança do seu dispositivo e do ambiente.

## Passo a passo

### 1. Abra a página de coleta em lote

Abra a página: [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

No canto superior direito, escolha **Solana Mainnet** e clique em “Connect” para conectar a carteira, se quiser.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="Parte superior da página de coleta em lote"><figcaption><p>Coleta em lote: destino e lista de carteiras</p></figcaption></figure>

### 2. Informe o destino e o token a coletar

* **Endereço de destino**: é para onde o ativo vai depois da coleta. Confira com atenção.
* **Mint do token**: o endereço do token a coletar; **se deixar em branco, a coleta é de SOL**. Token-2022 (inclusive com taxa de transferência) também é aceito; vale o aviso da página.

### 3. Importe as carteiras a coletar

Na lista de carteiras, clique em “Importar carteira”. As opções são:

* **Assistente de carteiras local**: usa as carteiras já salvas nesta máquina
* **Importação manual**: cola ou envia as chaves privadas (uma por linha)

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="Menu de importação de carteiras"><figcaption><p>Entrada para importar carteiras</p></figcaption></figure>

Na primeira importação manual, a página mostra um aviso de segurança: a chave privada é usada apenas para assinar localmente e não é guardada pela plataforma; ambientes Web3 ainda têm risco, então prefira carteiras dedicadas com pouco saldo e confirme que está no site oficial.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="Aviso de segurança da importação"><figcaption><p>Aviso de segurança antes de importar</p></figcaption></figure>

No pop-up de importação, cole as chaves privadas ou envie um arquivo, marque se quer salvá-las também no assistente local e confirme.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="Pop-up de importação manual de carteiras"><figcaption><p>Importação manual de carteiras</p></figcaption></figure>

Depois da importação, a lista mostra endereço, saldo em SOL e outras informações. Use “Atualizar” para atualizar saldos e a exclusão para tirar carteiras que não quer usar.

### 4. Escolha o modo de coleta

Em “Escolher modo de coleta”, marque uma das opções (sem combinar modos conflitantes):

* **Enviar tudo / coletar tudo**: tenta levar todo o saldo disponível daquele token (ou de SOL)
* **Coletar quantidade**: cada carteira envia uma quantidade fixa
* **Manter saldo**: cada carteira guarda uma quantidade definida e envia o resto

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="Modo de coleta enviar tudo"><figcaption><p>Modo de coleta: enviar tudo</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="Modo de coleta com quantidade fixa ou saldo mantido"><figcaption><p>Modo de coleta: quantidade fixa / manter saldo (taxa de 0.0005 SOL por endereço)</p></figcaption></figure>

### 5. Selecione as carteiras e execute

Marque as carteiras que vão participar e clique em “Coletar”. O sistema pede uma confirmação do endereço de destino — **on-chain não tem volta, confira com calma**. Depois de confirmar, espere terminar; use “Atualizar” para ver se o saldo já chegou no destino.

{% hint style="warning" %}
Confirme o endereço de destino antes de executar. A chave privada é usada apenas para assinar no front-end; se estiver preocupado com segurança, use carteiras novas e teste com pouco valor antes de rodar em lote.
{% endhint %}

## Resultado e cuidados

* O saldo da lista cai, o do destino sobe e as transações aparecem no Solscan: a coleta funcionou.
* A taxa é de **0.0005 SOL por endereço**; cada transação empacota cerca de 8 carteiras de SOL ou 5 de token, conforme a página.
* Se uma carteira de origem não tiver SOL para a tarifa de rede, ela pode falhar. Reforce o saldo e repita só os itens que falharam.

## Perguntas frequentes

### Q: Por que alguns endereços falharam?

**A:** O motivo mais comum é falta de SOL na carteira para a tarifa de rede, ou congestionamento da rede naquele momento. Mande um pouco de SOL para os endereços que falharam, atualize e tente de novo.

### Q: A plataforma guarda a minha chave privada?

**A:** Não. A assinatura acontece no front-end e a plataforma não armazena chaves privadas. Ainda assim, prefira carteiras dedicadas com pouco saldo e confirme que o endereço é o site oficial.

### Q: Dá para coletar Token-2022?

**A:** Sim, a página aceita Token-2022 (inclusive tokens com taxa); os detalhes de compatibilidade são os que aparecem ao lado do formulário.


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
