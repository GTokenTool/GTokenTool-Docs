---
description: Antes de emitir token ou criar pool na Solana, entenda os tipos de pool, o que cada autoridade faz e a diferença entre mercado interno e emissão com um clique.
---

# Essenciais para iniciantes em Solana

Antes de mexer com tokens e liquidez na Solana, vale separar os tipos de pool, o significado de cada autoridade e a diferença entre “mercado interno” e “emissão com um clique”. Isso evita boa parte dos problemas.

## Antes de começar

1. Uma carteira instalada (veja [Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Um pouco de SOL na carteira para a tarifa de rede e a taxa de serviço das ferramentas.
3. Clareza sobre o que você quer: emissão padrão + pool próprio, ou o modelo de mercado interno tipo Pump.

## Pontos principais

### Tipos de pool mais comuns (no universo Raydium)

* **AMM / AMM V4 (o que muita gente chama de V2 padrão)**: ligado ao mercado OpenBook; no CreatePool do GTokenTool, ao escolher AMM V4 o mercado é criado automaticamente. O caminho tradicional tem suporte fraco a Token-2022.
* **CPMM**: pool de multiplicação constante mais novo, em geral **não precisa** de OpenBook próprio e lida melhor com Token-2022.
* **CLMM**: liquidez concentrada (na linha do Uniswap V3), com faixa de preço configurável, parâmetros mais complexos e possibilidade de uma faixa de market making mais “estável”.

No GTokenTool, todas essas entradas ficam no [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).

### O que cada autoridade faz

* **Renunciar à autoridade de atualização**: não dá mais para mudar nome, logo e outros metadados.
* **Renunciar à autoridade de congelamento**: não dá mais para congelar as contas de token dos holders; muitas DEX exigem que o congelamento já tenha sido renunciado para criar o pool.
* **Renunciar à autoridade de mint**: não dá mais para emitir novos tokens, a oferta fica fixa.

Depois de renunciar, em geral **não há como voltar atrás**; planeje antes de emitir.

### Mercado interno vs emissão com um clique

| Tipo                                  | Pool de liquidez                                                                       | Dono do token                            | Controle            |
| ------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------- | ------------------- |
| Emissão em mercado interno (tipo Pump) | Normalmente tratado pela curva/protocolo do mercado interno                            | O projeto nem sempre segura toda a oferta circulante no início | Muitas regras do mecanismo |
| Emissão com um clique (SPL)            | Você mesmo faz o [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) | O token geralmente cai primeiro na sua carteira | Mais autonomia sobre autoridades e pool |

### Preciso colocar a oferta inteira no pool?

Não. A primeira injeção pode ser só parte da oferta; quanto reservar é decisão sua (sem passar do saldo da carteira e do limite da oferta total).

### O pool pode ser “comprado até zero”?

Na multiplicação constante, o token no pool diminui a cada compra e o preço sobe; teoricamente tende a zero, mas não é “comprado até acabar”. **Não** transfira tokens direto para o endereço do pool como depósito: um envio errado pode gerar prejuízo.

### O dinheiro de quem compra vai para a carteira de quem?

O valor das compras entra na **reserva do pool**, não na carteira do projeto. Para transformar liquidez em dinheiro, o projeto precisa [remover liquidez](../liquidity-management/remove-liquidity.md) conforme as regras (desde que tenha LP e ele não tenha sido queimado nem bloqueado).

## Perguntas frequentes

### Q: Como evito que o pool seja retirado?

**A:** Você pode [queimar liquidez](../liquidity-management/burn-liquidity.md) ou [bloquear o LP](../lock/create-lock.md). Os dois não são a mesma coisa: queimar abre mão do direito para sempre, bloquear apenas impede o uso antes do vencimento.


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
