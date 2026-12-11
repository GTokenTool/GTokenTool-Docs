---
description: As 14 redes EVM suportadas pelo GTokenTool e quais funções funcionam em mais de uma rede
---

# Suporte a múltiplas redes

A página de criação e a maior parte das ferramentas do GTokenTool seguem a rede selecionada no topo da página: o que você faz na BNB Chain é o mesmo fluxo ao trocar para Ethereum, Base, Arbitrum e outras redes. As poucas funções restritas a redes específicas estão listadas abaixo.

Para o passo a passo de emissão, veja [Token padrão](../../chuang-jian-dai-bi/standard-token.md).

## Redes EVM (14)

Troque a rede no menu do topo; a barra de endereço com `?chainId=` também abre direto a rede desejada.

| Rede | chainId | Observação |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20, rede principal de emissão e da maioria das ferramentas |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | L2 da Ethereum, da Coinbase |
| Arbitrum One | 42161 | L2 da Ethereum |
| Polygon | 137 | Rede EVM |
| opBNB | 204 | L2 da BNB Chain |
| Core | 1116 | Compatível com EVM |
| X Layer (rede OKB) | 196 | Rede EVM da OKX |
| Conflux eSpace | 1030 | Espaço compatível com EVM da Conflux |
| ApeChain | 33139 | Rede EVM |
| Morph | 2818 | Rede EVM |
| ARC | 5042 | Rede EVM |
| Robinhood | 4663 | Rede EVM |
| BNB Chain Testnet | 97 | Testnet; as moedas não têm valor real |

O Gas é pago na moeda nativa de cada rede. A taxa de deploy da plataforma varia conforme a rede e o tipo de token (token padrão: BSC 0.05 BNB; ETH/Base/ARB 0.02 ETH; Core 1 CORE; X Layer 0.2 OKB; Conflux 200 CFX). Os demais valores são os exibidos na página de criação.

## Quais funções funcionam em várias redes

Seguem a rede selecionada e funcionam direto ao trocar:

* Emissão e gestão de tokens (7 tipos de token)
* Criação de pool e liquidez: adicionar/remover liquidez V2, criar liquidez e comprar
* Ferramentas em lote: envio, muitos-para-muitos, NFT em lote, aumentar holders, consulta de saldo em lote, coleta em lote
* Locks: lock de token, lock de LP, registros de lock
* Ferramentas de carteira: geração em lote, carteira vanity, consulta de saldo, transferência anônima, migração de ativos
* Ferramentas on-chain: gestão de autoridades, endereço vanity de contrato, chamadas em lote, inscrição, snapshot de token, upload de imagens
* Site oficial, IDO, NFT, mineração e pré-venda

## Funções exclusivas da BNB Chain

* **Pool estável V3**: só na mainnet e na testnet da BNB Chain.
* **Mercado interno e bundle**: criação FOUR / Flap, compra em bundle e venda com um clique, só na mainnet da BNB Chain.
* **Bot de valor de mercado e copy trade**: o bot acompanha o menu de redes e funciona em cada rede; a **assinatura do bot de valor de mercado** só pode ser contratada na BNB Chain e, depois, vale para todas as redes.

Se você estiver na rede errada, a página abre para consulta, mas as ações ficam desabilitadas ou pedem a troca de rede.

## Perguntas frequentes

### Q: Por que algumas funções não funcionam ao trocar de rede?

**A:** Pool estável V3 e mercado interno com bundle só existem na BNB Chain; a assinatura do bot de valor de mercado precisa ser contratada na BNB Chain. As demais funções acompanham a rede selecionada.

### Q: As taxas são iguais em todas as redes?

**A:** Não. A taxa de deploy varia conforme a rede e o tipo de token, e o Gas também muda de rede para rede. Vale o que a página mostra e o que aparece na confirmação da carteira.
