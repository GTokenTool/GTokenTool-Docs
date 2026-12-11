---
description: Monitore as ordens de compra de um token e venda automaticamente conforme regras predefinidas.
---

# Bot de venda follow-up Solana

O bot de venda follow-up monitora as ordens de compra dos tokens Solana que você escolher e vende seguindo as suas regras. Dá para deixar uma única carteira monitorando todos os tokens selecionados ou casar carteira e token um a um, na ordem. Depois de iniciar, mantenha a página aberta.

## Antes de começar

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. O endereço do token a monitorar. Nas “Regras de venda” desta página, a rota do pool é RAYDIUM CLMM (o suporte atual) e a moeda base é USDC.
3. A carteira que vai executar as vendas, importada em “Carteira de execução”. A página informa “sessão local · chave privada não custodiada”. Não envie a chave privada a ninguém nem deixe aparecer em conversa ou print.
4. SOL suficiente na carteira de execução (tarifa de rede e taxa de prioridade), os tokens a vender e um pouco de USDC.
5. Se quiser receber o resultado das vendas no Telegram, prepare o ID do grupo conforme [Configurar alertas de venda follow-up](set-up-follow-up-selling-broadcasts-tutorial.md).
6. A página mostra taxa de venda de 5%.

## Passo a passo

### 1. Abra a página do bot e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Clique em **Connect** no canto superior direito e confirme a rede **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Página do bot de venda follow-up, com Connect e Solana Mainnet no canto superior direito"><figcaption><p>Entre na página do bot, conecte a carteira e confirme a rede Solana Mainnet</p></figcaption></figure>

### 2. Escolha o modo de monitoramento e adicione tokens

Em “Tokens monitorados”, escolha o modo. O padrão é “monitoramento muitos-para-muitos”: carteira e token se correspondem, a 1ª carteira para o 1º token, e assim por diante. Em “monitoramento um-para-muitos”, basta uma carteira para acompanhar todos os tokens selecionados.

Sem tokens ainda, a lista mostra “nenhum token. Adicione um endereço de token para criar a primeira tarefa de monitoramento.”

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="Tokens monitorados: um-para-muitos e muitos-para-muitos, com a lista vazia"><figcaption><p>Escolha “um-para-muitos” ou “muitos-para-muitos” e adicione os tokens</p></figcaption></figure>

Clique em “+ Adicionar token” e preencha em “Adicionar monitoramento de token”, seguindo “informe o endereço do token, um por linha”. O rodapé mostra quantos endereços sobraram depois de remover duplicados. Use “Limpar” para recomeçar ou “Confirmar” para adicionar.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Janela de adição de monitoramento de token"><figcaption><p>Informe um endereço de token por linha e confirme para adicionar</p></figcaption></figure>

### 3. Ajuste as regras de venda

Em “Regras de venda”, a rota do pool aparece como RAYDIUM CLMM, marcada como “suportada hoje”, e a moeda base é USDC.

“Filtrar pelo tamanho da ordem de compra” e “zerar e passar a seguir” são opcionais. Com o filtro ativo, você define “valor mínimo em USDC” e “quantidade mínima de tokens”; deixar em branco significa sem limite. Com “zerar e passar a seguir” ativo, você define o “limite em USDC”: ao atingir o valor, o bot vende a posição inteira uma vez e depois continua seguindo as próximas ordens. Sem filtro, toda ordem de compra detectada é monitorada.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Regras de venda: RAYDIUM CLMM, moeda base USDC"><figcaption><p>Regras de venda: rota do pool RAYDIUM CLMM, moeda base USDC</p></figcaption></figure>

### 4. Configure a notificação do Telegram (opcional)

“Notificações e infraestrutura” é opcional: sem preencher, o monitoramento continua funcionando. Na página de follow-up a “Notificação do Telegram” já vem ativada. Preencha em “ID do grupo” o ID do seu grupo do Telegram; o campo mostra a dica “informe o ID do seu grupo do Telegram”. Para descobrir o ID e convidar o bot, veja [Configurar alertas de venda follow-up](set-up-follow-up-selling-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Notificação do Telegram e ID do grupo"><figcaption><p>A página de follow-up já vem com a notificação do Telegram ativada; preencha o “ID do grupo”</p></figcaption></figure>

### 5. Importe as carteiras de execução

Em “Carteira de execução”, clique em “Importar carteira”. Também há “Atualizar carteira”, “Excluir tudo”, “Transferir” e “Coletar”. As colunas são: #, endereço, saldo em SOL, saldo em USDC e ações. O estado vazio avisa: “nenhuma carteira importada; clique em importar carteira para adicionar”. A página explica: “importe conforme a necessidade; carteiras repetidas são aceitas”.

Antes de cada uso, clique em “Atualizar carteira” para ver os saldos mais recentes. Não cole chaves privadas em tutoriais nem em conversas.

No modo um-para-muitos, uma carteira monitora todos os tokens selecionados. No muitos-para-muitos, a 1ª carteira corresponde ao 1º token; o FAQ da página exige que o número de carteiras marcadas seja igual ao de tokens selecionados, e o guia de uso diz que não pode ser maior.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="Carteiras de execução vazias"><figcaption><p>Importe as carteiras de execução; sem importação, a lista fica vazia</p></figcaption></figure>

### 6. Confira a checagem inicial e clique em “Iniciar tokens não monitorados”

Em “Iniciar monitoramento”, veja a “Checagem antes de iniciar”. Se algo estiver pendente, aparece: token “selecione ao menos um”, carteira “importe a carteira” e, no lado das regras, “toda ordem de compra detectada”. Passando as checagens, clique em “Iniciar tokens não monitorados”. Para parar, clique em “Parar selecionados”.

Enquanto tokens e carteiras não estiverem prontos, “Iniciar tokens não monitorados” fica indisponível.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Checagem inicial, iniciar tokens não monitorados e parar selecionados"><figcaption><p>Depois de conferir a checagem inicial, clique em “Iniciar tokens não monitorados”</p></figcaption></figure>

### 7. Mantenha a página aberta e acompanhe o log

Depois de iniciar, mantenha a página aberta. Sem eventos, o log mostra: “nenhum evento. Depois de iniciar o monitoramento, as ordens capturadas, os resultados das vendas e os links das transações aparecem aqui”. Use “Limpar log” para apagar o registro. No rodapé do log aparecem “taxa de venda · 5%” e “sessão local · chave privada não custodiada”.

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Log de execução vazio, com taxa de venda de 5% no rodapé"><figcaption><p>Log de execução; no rodapé, taxa de 5% e sessão local sem custódia da chave privada</p></figcaption></figure>

Se você configurou o Telegram, as mensagens de venda também chegam no grupo. A imagem abaixo serve só para comparar o formato — não é o resultado desta operação.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Exemplo de mensagem de venda no Telegram"><figcaption><p>Exemplo do formato de alerta no Telegram (não é o resultado desta operação)</p></figcaption></figure>

## Resultado e cuidados

* Cada venda é uma transação on-chain de verdade. Antes de iniciar, confira o modo de monitoramento, as regras, os limites e o pareamento das carteiras.
* Com o bot rodando, a página precisa continuar aberta; fechada, o monitoramento pode parar.
* A taxa de venda é de 5%.
* Um-para-muitos e muitos-para-muitos pareiam carteiras de formas diferentes; confirme o modo antes de importar ou marcar carteiras.

## Perguntas frequentes

### Q: Como o bot cobra?

**A:** A página mostra 5% de taxa de serviço (taxa de venda de 5%).

### Q: Quais carteiras o bot usa?

**A:** No um-para-muitos, uma carteira monitora todos os tokens selecionados; no muitos-para-muitos, a 1ª carteira corresponde ao 1º token e o número de carteiras marcadas precisa ser igual ao de tokens selecionados.

### Q: O bot vende sozinho?

**A:** Sim. Quando a regra de venda é acionada, ele executa a venda automaticamente. Cada venda é uma transação on-chain real, então confira as condições de disparo, os limites e o pareamento das carteiras antes de iniciar.

### Q: Quais pools são suportados agora?

**A:** Nas “Regras de venda” atuais, a rota do pool é RAYDIUM CLMM (suportada hoje) e a moeda base é USDC.

### Q: Como configuro o alerta no Telegram?

**A:** Veja [Configurar alertas de venda follow-up](set-up-follow-up-selling-broadcasts-tutorial.md). Nesta página, ative a “Notificação do Telegram” e informe o ID do grupo.

### Q: A plataforma guarda a minha chave privada?

**A:** A página informa “sessão local · chave privada não custodiada”. Faça tudo apenas no “Importar carteira” da página oficial e nunca envie a chave privada a ninguém.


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
