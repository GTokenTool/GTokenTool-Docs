---
description: Soluções para os erros mais comuns de conexão de carteira, Gas, transações travadas e contratos não verificados.
---

# Solução de erros comuns

Abaixo estão os problemas mais frequentes, organizados por situação, cada um com o passo a passo de verificação e a solução possível. Em uma urgência, comece conferindo esta página; se ainda não resolver, peça ajuda na comunidade no [grupo oficial do Telegram](https://t.me/gtokentool).

{% hint style="warning" %}
Antes de qualquer operação de "Reset" ou "Remove", confirme que você tem o backup correto da frase de recuperação/chave privada! Qualquer clique errado pode fazer os ativos serem perdidos para sempre.
{% endhint %}

### 1. Problema de conexão da carteira

**O que acontece:** o DApp não conecta a carteira ou o pop-up de autorização não aparece.

**Como checar:** 1. Confirme que a carteira está desbloqueada e aberta no navegador (ou app) correto. 2. Verifique se está na rede certa (veja o seletor de rede no topo da MetaMask). 3. Feche e reabra a extensão do navegador ou o app; se continuar, troque a RPC (use um nó público alternativo). 4. Se usa extensão, limpe o cache da página ou teste em uma janela anônima/outro navegador. 5. Veja se algum bloqueador de anúncios ou extensão de privacidade está barrando o pop-up (desative e tente de novo).

### 2. Transação falhou / revert (contrato reverteu)

**O que acontece:** a transação é incluída no bloco, mas termina com status de falha (reverted), com mensagem de revert ou erro interno.

**Como checar:** 1. Veja no explorador de blocos o motivo detalhado da falha daquela tx (às vezes vem a string do revert). 2. Confira os parâmetros: endereço de destino, quantidade e nome do método do contrato estão corretos? 3. Em transferência ERC20: confirme que quem envia já deu approve de saldo suficiente para o contrato. 4. Se for chamada de contrato, verifique a lógica dele (whitelist, saldo mínimo, pausa etc.) e fale com o desenvolvedor ou leia a documentação pública do contrato. 5. Se a falha foi na criação/deploy do token, confira os parâmetros de inicialização e o constructor.

**Solução recomendada:**

* Reproduza primeiro na testnet (altamente recomendado).

* Se for questão de allowance, chame approve antes e depois faça a transferência/swap.
* Se o motivo é a lógica do próprio contrato, só o desenvolvedor resolve, ou siga o que o contrato exige.

### 3. Gas insuficiente / falha na estimativa de Gas

**O que acontece:** o envio é recusado (insufficient funds), a estimativa de Gas falha ou a transação fica em pending para sempre.

**Como checar:** 1. Confirme que a conta tem moeda nativa suficiente (a moeda de Gas da rede, como ETH/BNB/OKB/XPL) — saldo de token não conta. 2. Em redes que aceitam pagamento por terceiros ou stablecoin, veja se não é preciso um pouco de moeda nativa para a taxa mínima. 3. Se a transação está pending há muito tempo, use no app da carteira "Speed up" (substituir com taxa maior) ou "Cancel" (enviar uma tx vazia com o mesmo nonce e Gas maior). 4. Se a carteira não consegue estimar o Gas, troque a RPC (Infura/Alchemy/nó público) e envie de novo. 5. Se a estimativa falha com frequência, pode ser problema do nó da RPC ou um contrato com cálculo pesado que estoura o tempo; nesse caso use um nó pago ou chame o contrato em etapas (menos complexidade por chamada).

### 4. Transação travada em pending

**O que acontece:** a transação fica em pending e não confirma nem falha.

**Como checar:** 1. No explorador, compare o Gas Price da sua tx com a média atual da rede. 2. Se estiver abaixo, use o Speed Up da carteira com um Gas Price maior, ou "Replace transaction" em carteiras avançadas (mesmo nonce, taxa maior). 3. Para cancelar, envie uma tx de "cancelamento" com o mesmo nonce, Gas Price maior e sem efeito real (lembre-se do risco e confirme o backup da frase de recuperação antes). 4. Se o nó da RPC estiver dessincronizado, troque de nó e consulte de novo.

### 5. Transferência feita mas o saldo não aparece / contrato não verificado

**O que acontece:** a tx aparece como sucesso, mas o saldo do token não aparece na carteira, ou o contrato está sem verificação no explorador.

**Como checar:** 1. Confirme que está olhando o saldo na rede certa (às vezes o token foi para outra chain). 2. Se o token é novo, adicione manualmente na carteira ("Importar token") usando o endereço do contrato e o padrão de token da rede. 3. Contrato não verificado: procure o endereço no explorador (Etherscan / BaseScan / BscScan / PlasmaScan); se não estiver verificado, fale com o emissor ou envie o código-fonte seguindo as instruções do explorador. 4. Se o endereço do contrato é 0x... e a tx deu sucesso com evento Transfer no log, a transferência existe on-chain: o que falta é a carteira mostrar os metadados do token.

**Solução recomendada:**

* Adicione manualmente o contrato do token e as casas decimais (decimals).

* Recomendamos que o projeto publique e verifique o código-fonte on-chain: isso aumenta a confiança de quem compra.

### 6. Approve e risco de roubo

**O que acontece:** você deu permissão ao contrato e não consegue revogar, ou tem medo de ser roubado.

**Como checar e resolver:** 1. Use o Revoke.cash ou o Etherscan Token Approvals para ver e revogar permissões grandes ou que você não usa mais. 2. Nunca dê approve "unlimited" (ilimitado) para contratos que você não conhece; prefira o valor mínimo ou uma autorização única. 3. Revise a lista de permissões de tempos em tempos e revogue as de maior risco.

### 7. Carteira mostra "rede incompatível" ou parâmetros de rede errados

**O que acontece:** a MetaMask avisa "conectado à rede errada" ou a transação falha dizendo que o chain ID não confere.

**Como checar:** 1. Confira se a RPC URL e o Chain ID nas configurações de rede da carteira são os da rede em que você quer operar. 2. Se usa RPC personalizada, confirme que RPC, Chain ID e Symbol batem. 3. Em redes novas (como Plasma e X Layer), verifique se é preciso ter a moeda de Gas específica (OKB, XPL etc.).

### 8. Carteira física (Ledger/Trezor): problemas comuns

**O que acontece:** a assinatura fica esperando ou o dispositivo não recebe o pedido de assinatura.

**Como checar:** 1. Garanta que o firmware da carteira física e o app de gestão (Ledger Live) estão atualizados. 2. Ao conectar a carteira física, use o software ponte oficial (Ledger Live ou a extensão correspondente do navegador). 3. Se a assinatura foi recusada, veja se o dispositivo mostra os detalhes da transação corretamente (valor, endereço de destino, rede). 4. Algumas chamadas de contrato mais complexas exigem confirmar dados extras no dispositivo; leia com calma antes de confirmar.

### 9. Comandos rápidos de autossocorro (usuários avançados)

* Trocar de RPC: adicione/troque para um nó estável nas configurações de rede da carteira (Infura/Alchemy/QuickNode).
* Resetar a conta MetaMask (limpa só o histórico local de transações, não apaga ativos): "Settings → Advanced → Reset Account". Antes de resetar, confirme o backup da frase de recuperação.
* Ver nonce e substituir transação: consulte o nonce mais recente no explorador e envie uma tx nova com o mesmo nonce para sobrescrever a antiga.

***Atenção:** no GTokenTool, 90% dos problemas vêm de **configuração da carteira** ou de **problema de rede**.

{% hint style="success" %}
1. Recarregue a página e troque de rede.
2. Limpe o cache da carteira (MetaMask: Settings > Advanced > Reset).
3. Confira o status do Tx Hash no explorador.
{% endhint %}

### Lista rápida de erros e soluções

| Mensagem de erro | Causa | Solução |
| :--- | :--- | :--- |
| **Out of Gas** | Gas Limit baixo demais | Aumente o Gas Limit na mão para 500k ou mais. O valor padrão do GTokenTool já é seguro. |
| **Nonce Too Low/High** | Conflito de Nonce | A carteira está esperando a confirmação anterior, ou defina o próximo Nonce na mão (consulte no explorador). |
| **Insufficient Funds** | Saldo insuficiente | Confirme a moeda de Gas (BNB/ETH/OKB) e deixe uns 0.1 de folga. |
| **Replacement Transaction** | Assinatura repetida | Cancele a anterior ou acelere (aumentando o Priority Fee). |
| **RPC Error / Network Not Found** | RPC fora do ar | Troque para outra RPC da sua lista de reserva. |
| **User Rejected** | Assinatura recusada | Confira o pop-up, ele costuma estar certo, e reconecte a carteira. |
| **Contract Deployment Failed** | Problema no código do contrato | Confira os parâmetros (supply total > 0, sem caracteres especiais) e teste na testnet. |
| **Low Gas Price** | Gorjeta baixa | Suba o Priority Fee para 1 Gwei ou mais. |
| **Execution Reverted** | Lógica do contrato | Veja os detalhes da Tx; é comum quando o pool de LP não existe. |
| **MetaMask Stuck** | Bug na estimativa de Gas | Ative o "Advanced Gas" e informe os valores na mão. |

**Ainda sem solução?** Entre no [grupo oficial do Telegram](https://t.me/gtokentool) e mande um print do erro.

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
