---
description: Monitore as ordens de compra de um token com regras próprias e receba aviso no Telegram ou execute o congelamento automaticamente.
---

# Congelamento automático Solana

O congelamento automático monitora os tokens Solana que você escolher e trata, conforme as regras, as contas com posição que atendem às condições; também é possível receber primeiro um aviso no Telegram e confirmar depois. Dá para uma carteira monitorar a fila inteira de tokens ou casar carteira e token na ordem. Depois de iniciar, mantenha a página aberta.

## Antes de começar

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. O endereço do token a monitorar.
3. A carteira que vai executar o congelamento, importada em “carteira de execução do congelamento”. Não envie a chave privada a ninguém nem deixe aparecer em conversa ou print.
4. SOL e tokens suficientes na carteira de rastreamento, além de um pouco de USDC. A “descrição” da página informa: hoje é possível adicionar e rastrear o pool de liquidez USDC da Raydium CLMM.
5. Se quiser receber o aviso no Telegram, prepare antes o ID do grupo conforme [Configurar alertas de congelamento automático](set-up-auto-freeze-broadcasts-tutorial.md). Nesta página, a “Notificação do Telegram” vem desligada e precisa ser ativada manualmente.
6. A página mostra taxa de 5%; a tarifa de rede e a taxa de prioridade da Solana são cobradas à parte.

## Passo a passo

### 1. Abra a página e conecte a carteira

Abra a página de congelamento automático: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Clique em **Connect** no canto superior direito e confirme a rede **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="Página de congelamento automático, com Connect e Solana Mainnet no canto superior direito"><figcaption><p>Entre na página, conecte a carteira e confirme a rede Solana Mainnet</p></figcaption></figure>

### 2. Escolha o modo de monitoramento

Em “configurações de monitoramento”, escolha o modo. A página vem com “monitoramento um-para-muitos”, explicando que basta uma carteira para monitorar todos os tokens selecionados. Em “monitoramento muitos-para-muitos”, carteira e token se correspondem, a 1ª carteira para o 1º token, e assim por diante. Use “um-para-muitos” quando todos os tokens compartilham a mesma carteira de assinatura; use “muitos-para-muitos” quando cada token precisa de uma carteira própria.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="Configurações de monitoramento: um-para-muitos, congelamento automático, adicionar ao monitoramento automaticamente, configurações avançadas"><figcaption><p>Padrão “um-para-muitos”. Congelamento automático e adição automática ao monitoramento vêm desligados</p></figcaption></figure>

### 3. Ative, se precisar, “congelamento automático” e “adicionar ao monitoramento automaticamente”

“Congelamento automático” vem desligado, com a explicação: por padrão, o congelamento é semiautomático pelo bot do Telegram.

“Adicionar ao monitoramento automaticamente” vem desligado, com a explicação: é para uso junto com o market making automatizado; ao ativar, ele sincroniza sozinho as informações do token e o adiciona ao monitoramento, sem precisar rodar na mão, e o recomendado é limpar a lista de tokens antes do primeiro uso. Se você não usa o market making automatizado correspondente, deixe desligado.

Congelamento automático e aviso no Telegram são dois interruptores independentes: dá para ativar um só ou os dois juntos.

### 4. Abra “configurações avançadas” se quiser (opcional)

“Configurações avançadas” está marcada como opcional e vem recolhida. Aberta, você ajusta notificação, condições de disparo e lista branca.

**Notificação do Telegram:** nesta página vem desligada. Ao ativar, aparece o “ID do grupo”, com a dica “informe o ID do seu grupo do Telegram”. Para descobrir o ID e convidar o bot, veja [Configurar alertas de congelamento automático](set-up-auto-freeze-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Notificação do Telegram ativada e ID do grupo"><figcaption><p>Nesta página a notificação do Telegram vem desligada; ative e preencha o “ID do grupo”</p></figcaption></figure>

**Condições de disparo:** por padrão, todas disparam. “Filtrar pelo tamanho da ordem de compra” vem desligado. Ao ativar, aparecem “quantidade comprada em SOL ≥” e “quantidade comprada em TOKEN ≥”, com a dica “deixe em branco se não quiser usar esta condição”. Aqui não existe campo de USDC.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="Filtro por tamanho da ordem: quantidade comprada em SOL e em TOKEN"><figcaption><p>Com “filtrar pelo tamanho da ordem de compra” ativado, defina a condição por SOL ou por TOKEN</p></figcaption></figure>

**Lista branca de congelamento:** endereços na lista branca não são congelados. Ao ativar, preencha no formato “um endereço de carteira por linha”.

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="Lista branca de congelamento, com a dica de um endereço por linha"><figcaption><p>Lista branca de congelamento: um endereço de carteira por linha</p></figcaption></figure>

**Escolha de DEX / rota do pool:** o padrão é PumpFun Swap e as opções atuais são Raydium CLMM e PumpFun Swap. Ao mesmo tempo, a “descrição” da página diz: “hoje é possível adicionar e rastrear o pool de liquidez USDC da Raydium CLMM; garanta que a carteira de rastreamento tenha SOL e tokens suficientes, além de um pouco de USDC” e “para adicionar tokens, desligue o rastreamento antes; se a operação não desligar, atualize a página”. O menu tem PumpFun Swap, mas a descrição só cita Raydium CLMM. Vale o pool que você realmente quer monitorar: escolha a DEX correspondente na página e observe os avisos da “descrição”.

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="Menu de escolha de DEX: Raydium CLMM e PumpFun Swap"><figcaption><p>A escolha de DEX hoje tem Raydium CLMM e PumpFun Swap, com PumpFun Swap como padrão</p></figcaption></figure>

### 5. Adicione tokens à fila

A “fila de tokens” tem “Adicionar token”, “Excluir selecionados”, “Executar selecionados” e “Parar selecionados”. As colunas são: endereço do token, ordens de compra capturadas e status. Com a fila vazia, aparece: “a fila ainda não tem tokens; adicione ou importe em lote primeiro; informe um endereço de token por linha”.

Ao clicar em “Adicionar token” ou “+ Adicionar token”, a janela “adicionar monitoramento de token” é a mesma da página de follow-up: informe um endereço de token por linha, o rodapé mostra a quantidade sem duplicados e você pode “Limpar” ou “Confirmar”.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Janela de adição de monitoramento de token"><figcaption><p>Adicione tokens à fila, um endereço por linha</p></figcaption></figure>

Para adicionar tokens, desligue o rastreamento antes. Se a operação não desligar, atualize a página.

### 6. Importe as carteiras de execução do congelamento

Em “carteira de execução do congelamento”, clique em “Importar carteira”. Também há “Atualizar carteira”, “Excluir tudo”, “Transferir” e “Coletar”. As colunas são: #, endereço, saldo em SOL, moeda base e ações. O estado vazio avisa: “nenhuma carteira importada; clique em importar carteira para adicionar”. A página explica: “importe conforme a necessidade; carteiras repetidas são aceitas”.

No modo um-para-muitos, todos os tokens selecionados usam a mesma carteira de assinatura. No muitos-para-muitos, a 1ª carteira corresponde ao 1º token e o número de carteiras marcadas não pode passar do de tokens selecionados; ao remover um token, as carteiras acima do limite são desmarcadas automaticamente.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="Carteiras de execução do congelamento vazias"><figcaption><p>Importe as carteiras de execução; sem importação, a lista fica vazia</p></figcaption></figure>

### 7. Clique em “Executar selecionados” e mantenha a página aberta

Marque os tokens a monitorar e as carteiras correspondentes, confira as regras e clique em “Executar selecionados”. Para parar, clique em “Parar selecionados”. Com o monitoramento rodando, mantenha a página aberta.

Sem eventos, o log de execução avisa que, depois de iniciar, você acompanha as ordens capturadas e os resultados. Use “Limpar log” para apagar o registro. No rodapé do log aparece “taxa: 5%”.

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="Fila de tokens e log de execução, taxa de 5%"><figcaption><p>Na fila de tokens, clique em “Executar selecionados” e acompanhe os resultados no log. No rodapé, taxa de 5%</p></figcaption></figure>

Se a notificação do Telegram estiver ativada, o grupo também recebe o aviso. A imagem abaixo serve só para comparar o formato — não é o resultado desta operação.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Exemplo de aviso de congelamento automático no Telegram"><figcaption><p>Exemplo do formato de aviso no Telegram (não é o resultado desta operação)</p></figcaption></figure>

## Resultado e cuidados

* Com o monitoramento rodando, a página precisa continuar aberta; fechada, ele pode parar.
* Congelamento automático e aviso no Telegram são independentes: ative só um ou os dois, conforme a necessidade.
* A página mostra taxa de 5%; a tarifa de rede e a taxa de prioridade da Solana são cobradas à parte.
* A “escolha de DEX” inclui PumpFun Swap e Raydium CLMM, mas a “descrição” só menciona o pool de liquidez USDC da Raydium CLMM. Leia os dois lugares e escolha conforme o pool que vai monitorar, sem ignorar o aviso de preparação de fundos.
* Para adicionar tokens, desligue o rastreamento antes; se não desligar, atualize a página.

## Perguntas frequentes

### Q: Como o congelamento automático cobra?

**A:** A página mostra 5% de taxa de serviço. A tarifa de rede e a taxa de prioridade da Solana são cobradas à parte.

### Q: Quais pools o congelamento automático suporta?

**A:** As opções de “escolha de DEX / rota do pool” hoje são Raydium CLMM e PumpFun Swap, com PumpFun Swap como padrão. A “descrição” da página também informa que hoje é possível adicionar e rastrear o pool de liquidez USDC da Raydium CLMM. Confira os dois lugares.

### Q: Como configuro o aviso no Telegram?

**A:** Veja [Configurar alertas de congelamento automático](set-up-auto-freeze-broadcasts-tutorial.md). Nesta página, abra “configurações avançadas”, ative a “Notificação do Telegram” e informe o ID do grupo. Congelamento automático e aviso no Telegram são dois interruptores independentes.

### Q: Qual a diferença entre um-para-muitos e muitos-para-muitos?

**A:** No um-para-muitos, uma carteira de assinatura monitora todos os tokens selecionados; no muitos-para-muitos, a 1ª carteira corresponde ao 1º token e o número de carteiras marcadas não pode passar do de tokens selecionados.

### Q: No muitos-para-muitos posso marcar mais carteiras que tokens?

**A:** Não. A marcação acompanha a quantidade de tokens selecionados; ao remover um token, as carteiras acima do limite são desmarcadas automaticamente.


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
