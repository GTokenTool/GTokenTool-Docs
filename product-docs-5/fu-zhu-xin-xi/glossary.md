---
description: Glossário de termos de blockchain, tokens, DEX e segurança que aparecem nos tutoriais do GTokenTool.
---

# Glossário de termos

{% hint style="success" %}
**Observação**: os exemplos deste documento usam a BNB Chain, mas valem para qualquer rede compatível com EVM, incluindo Base, Ethereum mainnet, X Layer, Polygon e outras L2.

A lógica e a forma de interagir dessas redes é praticamente a mesma. Basta trocar a configuração de rede e a moeda nativa pela rede que você está usando para entender os conceitos da mesma forma.
{% endhint %}

### Conceitos básicos

| Termo | Descrição |
| --- | --- |
| Transação (Tx) | Operação que muda o estado da blockchain (transferir ou chamar um contrato). |
| **Hash da transação (Tx Hash)** | **Identificador único da transação, usado para consultar o status.** |
| Nonce | Contador de transações já enviadas pela conta; dá para substituir uma tx não confirmada usando o mesmo Nonce e um Gas maior. |
| Gas / Gas Price / Gas Limit | Custo de execução / limite de preço unitário; a unidade mais usada é Gwei. |
| Unidades de BNB | 1 BNB = 10^9 Gwei = 10^18 Wei. |
| Nó RPC | Porta de entrada para interagir com a rede (HTTP/WS). |
| Confirmações | Quantos blocos foram adicionados depois; quanto mais confirmações, mais seguro. |
| EOA / Conta de contrato | Conta externa controlada por chave privada; conta de contrato controlada por código. |

### Tokens e padrões

| Termo | Descrição |
| --- | --- |
| **BEP-20** | **Padrão de token fungível da BSC (parecido com ERC-20).** |
| **BEP-721 / 1155** | **Padrão de NFT e padrão misto (parecidos com ERC-721/1155).** |
| BEP-2 (BNB Beacon Chain) | Padrão de token da BNB Beacon Chain (não é EVM), incompatível com BEP-20; precisa de bridge para converter. |
| WBNB (Wrapped BNB) | BNB nativo embrulhado como token BEP-20, para facilitar a interação com contratos. |
| Decimals (casas decimais) | Precisão do token; o mais comum é 18. |
| Mint / Burn | Emitir / destruir unidades do token. |
| BEP-95 (queima de taxas) | A rede queima parte do Gas em tempo real, criando o mecanismo deflacionário do BNB (não tem relação com o contrato do token). |
| Tokenomics | Desenho econômico do token: taxas, distribuição, desbloqueios etc. |

### Transações e permissões

| Termo | Descrição |
| --- | --- |
| Approve / Allowance (autorização/limite) | Permite que um contrato gaste seus tokens; pode ser revogado com Revoke a qualquer momento. |
| Permit (EIP-2612) | Autorização por assinatura, sem precisar de um approve on-chain. |
| Slippage (derrapagem) | Faixa de variação de preço que você aceita. |
| Substituir transação (Speed Up/Cancel) | Sobrescrever uma tx não confirmada com mais Gas e o mesmo Nonce. |
| Revert (reversão) | Execução falhou, mas o Gas foi cobrado do mesmo jeito. |
| Batch/Multicall (chamada em lote) | Executar várias operações de uma vez. |

### DEX e liquidez (AMM)

| Termo | Descrição |
| --- | --- |
| AMM | Modelo de formador de mercado automático (como o de produto constante), sem livro de ofertas. |
| Pool de liquidez (LP Pool) | Dois ativos depositados em proporção para servir às negociações. |
| Token LP | Representa sua fatia no pool e o direito às taxas geradas. |
| Router/Factory | Porta de entrada das trocas e o contrato que cria os pares. |
| Multi-Hop (vários saltos) | Passar por vários pools para conseguir um preço melhor. |
| Price Impact (impacto de preço) | Efeito imediato do tamanho da sua ordem no preço do pool; quanto maior, mais longe do esperado sai a execução. |
| Impermanent loss (IL) | Perda potencial de fornecer liquidez em comparação a só segurar os ativos. |

### Segurança: leitura obrigatória

| Termo | Descrição |
| --- | --- |
| **Frase de recuperação / chave privada** | **Credencial raiz dos seus ativos; nunca tire print, cole ou envie para ninguém.** |
| **Risco de approve ilimitado** | **Uma autorização no valor máximo pode ser usada para roubar seus tokens; prefira autorizar um valor fixo e revogar com frequência.** |
| Limite máximo de transação/posição (MaxTx / MaxWallet) | Alguns tokens limitam o valor por transação e a posição por endereço; acima do limite a operação falha ou a venda não passa. Confira os valores atuais e os limites antes de comprar. |
| Rug Pull | Remover a liquidez ou emitir e despejar tokens até o preço desabar. |
| Blacklist / taxa / trava de negociação | O administrador pode alterar; confira as permissões do contrato. |
| Proxy atualizável | Permite trocar o contrato de lógica; exige multisig + timelock. |
| Contrato falso | Confie só em fontes oficiais e nos canais oficiais do projeto. |
| MEV / sanduíche | Ser atacado por uma tx antes e outra depois por causa de slippage alto demais. |
| Airdrop / Dusting | Tokens desconhecidos caem na sua carteira para te induzir a interagir ou autorizar; não interaja nem dê approve em tokens de origem desconhecida. |

{% hint style="info" %}
**Checklist mínimo:**

* O contrato está verificado?

* As permissões permitem mudar taxa/blacklist/pausar/emitir mais?
* A liquidez (LP) está bloqueada?
* Usa multisig + timelock?
{% endhint %}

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
