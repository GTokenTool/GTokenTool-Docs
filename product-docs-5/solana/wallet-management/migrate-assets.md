---
description: Migre os tokens da carteira conectada ou de carteiras importadas para um endereço de destino; taxa de cerca de 0.001 SOL por carteira.
---

# Migrar ativos Solana

A ferramenta de **migração de ativos** do GTokenTool move os tokens de uma carteira de origem para o endereço de destino. Funciona com **uma carteira** (a conectada) e com **várias carteiras** (importadas e migradas em lote). Bom para trocar de carteira, juntar saldos ou isolar risco.

A cobrança aparece na própria página: **cerca de 0.001 SOL por carteira** (a ajuda detalha 0.001 SOL por conta de token migrada e a página estima 0.001 SOL por carteira). Se o destino ainda não tiver a conta daquele token, a origem também paga o aluguel de cerca de **0.00204 SOL** por conta. Esta ferramenta **não fecha** contas de token vazias e **não devolve** aluguel.

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL suficiente na carteira de origem: taxa de serviço, tarifa de rede e o aluguel das contas que o destino vai criar.
3. O endereço de destino correto (confira várias vezes; transferência on-chain não tem volta).
4. Rede **Solana Mainnet**. As capturas podem mostrar “Connect” sem conexão real; conecte a carteira e escolha a mainnet.

## Passo a passo

### 1. Abra a página e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

No canto superior direito, escolha **Solana Mainnet** e clique em “Connect” para conectar a carteira.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Migração de ativos de uma carteira"><figcaption><p>Carteira de origem: uma carteira / várias carteiras</p></figcaption></figure>

### 2. Uma carteira: marque os ativos e informe o destino

O modo “uma carteira”, padrão, varre a carteira conectada. Clique em “Atualizar lista” e use “Selecionar tudo” ou marque item por item; se precisar, ative “Incluir envio de SOL”.

Em “Informe o endereço de destino”, preencha o endereço alvo. O rodapé resume quantas carteiras estão marcadas, quantos tokens e a taxa estimada.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Lista de tokens"><figcaption><p>Atualizar lista, marcar ativos e “incluir envio de SOL”</p></figcaption></figure>

### 3. Várias carteiras: importe e depois migre (opcional)

Mude para “várias carteiras” e clique em “Importar carteira”. As opções são:

* **Assistente de carteiras local**
* **Importação manual**

Na importação manual, cole uma chave privada por linha ou envie um arquivo; o sistema remove duplicadas. Você também pode marcar “salvar também no assistente de carteiras local”.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Modo várias carteiras"><figcaption><p>Modo várias carteiras: importe e migre em lote</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Menu de importação de carteiras"><figcaption><p>Menu de importação: assistente local / importação manual</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Pop-up de importação de carteiras"><figcaption><p>Importação manual: uma chave privada por linha, com opção de arquivo</p></figcaption></figure>

{% hint style="warning" %}
A chave privada é usada apenas localmente para assinar. Depois de qualquer operação que envolva chave privada, troque de carteira; nunca cole chaves privadas em ambiente que você não confia.
{% endhint %}

### 4. Confira a taxa e confirme a migração

Com o destino e os ativos marcados conferidos, clique no botão de migração e confirme a assinatura na carteira. A tarifa de rede real pode variar um pouco; vale o resultado on-chain.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Endereço de destino e taxa"><figcaption><p>Endereço de destino, resumo e taxa; assine após conectar</p></figcaption></figure>

## Resultado e cuidados

* Os ativos aparecem no endereço de destino no [Solscan](https://solscan.io): a migração funcionou.
* A taxa é a indicada no rodapé da página (cerca de 0.001 SOL por carteira; a conta nova do destino, cerca de 0.00204 SOL por conta, paga pela origem).
* A migração só movimenta ativos: não altera as autoridades do contrato do token, não fecha contas vazias e não devolve aluguel. Para recuperar aluguel, use a [recuperação de aluguel](rent-withdrawal.md).

## Perguntas frequentes

### Q: A migração afeta autoridades do token ou direitos de airdrop?

**A:** Em geral, não. Você apenas move a posição para um endereço novo; contrato e configurações de autoridade continuam iguais. Enquanto não queimar nem vender, os direitos ligados à posição seguem o endereço.

### Q: Por que a taxa estimada difere da real?

**A:** Quando o destino ainda não tem a conta do token, entra o aluguel extra; a tarifa de rede também oscila. Vale o que aparecer depois da execução.

### Q: Dá para fechar as contas vazias e recuperar o aluguel na mesma operação?

**A:** Esta ferramenta não fecha contas vazias. Para isso, use a página de recuperação de aluguel.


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
