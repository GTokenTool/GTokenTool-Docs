---
description: Entenda os tipos de endereço on-chain mais comuns na Solana e confira mint, ATA, pool e assinatura de transação no explorador ou nas ferramentas.
hidden: true
---

# Mapear endereços on-chain Solana

Ao emitir token, criar pool ou bloquear ativos na Solana, você esbarra em vários “endereços”: endereço de carteira, mint do token, conta de token associada (ATA), pool de liquidez, Market ID, assinatura de transação e por aí. Entender esse mapa reduz o risco de mandar para a conta errada ou procurar no pool errado.

## Tutorial em vídeo

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Antes de começar

1. Abra o [Solscan](https://solscan.io) ou o [Solana Explorer](https://explorer.solana.com) no navegador.
2. Tenha em mãos o texto a conferir (copiado do pop-up de sucesso do GTokenTool ou da atividade da carteira).
3. Rede **Mainnet** selecionada.

## Passo a passo

### 1. Diferencie os tipos de endereço

| Tipo                        | O que é                                          | Uso típico                                                       |
| --------------------------- | ------------------------------------------------ | ---------------------------------------------------------------- |
| Endereço de carteira        | Conta do usuário                                 | Receber, conectar DApps                                          |
| Mint                        | Identificador do “contrato” do token             | Resultado da emissão, escolha do token na criação do pool        |
| ATA                         | Conta de token de um mint dentro de uma carteira | Posição, recuperação de aluguel                                  |
| Pool / AMM ID               | Conta do pool de liquidez                        | Negociar, remover pool, queimar                                  |
| OpenBook Market ID          | Mercado de livro de ofertas (se ainda aparecer)  | AMM oficial antigo; no AMM V4 do GTokenTool costuma ser automático |
| Assinatura de transação     | O ID de uma transação                            | Consultar detalhes no explorador                                 |

### 2. Cole no explorador de blocos

Cole o endereço ou a assinatura na busca do Solscan:

* A página do Mint mostra oferta, autoridades e holders.
* A página da transação mostra a lista de instruções e as contas internas (onde normalmente aparecem o mercado ou a conta do pool recém-criados).
* A página da conta mostra o saldo de tokens e o owner.

### 3. Compare com a página do GTokenTool

* Emissão concluída → guarde o **mint**.
* CreatePool concluído → guarde o **endereço do pool / LP** (se o detalhe da transação mostrar uma conta de Market, guarde também).
* Bloqueio → confira a conta de bloqueio na gestão de bloqueios e no detalhe da transação.
* Recuperação de aluguel, migração e outras ferramentas operam sobre a **ATA / conta de token**, não sobre o mint em si.

### 4. Assistente de carteiras local (opcional)

Se você usa o [assistente de carteiras local](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant), guarde as chaves privadas criptografadas apenas em dispositivos confiáveis, para facilitar o uso em várias ferramentas; o backup continua sendo responsabilidade sua.

## Resultado e cuidados

* Endereços Solana são Base58, com algo entre 32 e 44 caracteres; **mudar um caractere pode gerar um endereço “parecido” e válido, mas sem volta**, então confira o endereço inteiro antes de transferir. Veja [Cuidados com endereços Solana](../solana-basic-knowledge/precautions-for-using-solana-addresses.md).
* Não mande tokens para o “endereço do pool” como se fosse depósito; para adicionar liquidez, use sempre a instrução de criação de pool da plataforma/ferramenta.

## Perguntas frequentes

### Q: Por que a entrada mostrada no vídeo é diferente da atual?

**A:** Depois do redesenho do produto, algumas ferramentas foram unificadas (a criação de pool, por exemplo, foi para o CreatePool). Valem as URLs atuais e a tabela desta página; o vídeo serve como referência conceitual.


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
