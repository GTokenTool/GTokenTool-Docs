---
description: Le 14 reti EVM supportate da GTokenTool e quali funzioni si possono usare su ogni chain.
---

# Supporto multi-chain

Le pagine di creazione e la maggior parte degli strumenti di GTokenTool seguono il selettore di rete in alto: quello che fai sulla BNB Chain funziona allo stesso modo su Ethereum, Base, Arbitrum e le altre reti. Le poche funzioni disponibili solo su chain specifiche sono elencate qui sotto.

Per il dettaglio su come creare un token e su ogni singolo passaggio, vedi [Token standard](../../chuang-jian-dai-bi/standard-token.md).

## Reti EVM (14)

Cambia rete dal menu in alto; puoi anche aprire direttamente la rete desiderata aggiungendo `?chainId=` nella barra degli indirizzi.

| Rete | chainId | Note |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20, la rete principale per creare token e per la maggior parte degli strumenti |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | L2 di Ethereum di Coinbase |
| Arbitrum One | 42161 | L2 di Ethereum |
| Polygon | 137 | Rete EVM |
| opBNB | 204 | L2 della BNB Chain |
| Core | 1116 | Compatibile EVM |
| X Layer (chain OKB) | 196 | Rete EVM di OKX |
| Conflux eSpace | 1030 | Spazio compatibile EVM di Conflux |
| ApeChain | 33139 | Rete EVM |
| Morph | 2818 | Rete EVM |
| ARC | 5042 | Rete EVM |
| Robinhood | 4663 | Rete EVM |
| BNB Chain Testnet | 97 | Testnet, i token non hanno valore reale |

Il gas si paga nella valuta nativa di ogni chain; il costo di deploy della piattaforma varia in base alla rete e al tipo di token (token standard: BSC 0.05 BNB, ETH/Base/ARB 0.02 ETH, Core 1 CORE, X Layer 0.2 OKB, Conflux 200 CFX). Per tutto il resto fa fede quanto mostrato nella pagina di creazione.

## Funzioni disponibili su più chain

Seguono il selettore di rete in alto e sono pronte appena cambi chain:

* Creazione e gestione dei token (7 tipi di token)
* Pool e liquidità: aggiunta/rimozione liquidità V2, creazione della liquidità e acquisto immediato
* Strumenti in blocco: invio in blocco, molti-a-molti, NFT in blocco, aumento dei possessori, controllo saldi in blocco, raccolta in blocco
* Blocco: blocco token, blocco LP, record di blocco
* Strumenti portafoglio: generazione in blocco, portafogli vanity, controllo saldi, trasferimento anonimo, migrazione asset
* Strumenti on-chain: gestione proprietà, indirizzo vanity del contratto, chiamate in blocco, inscriber, snapshot token, upload immagini
* Siti ufficiali, IDO, NFT, mining, pre-lancio

## Funzioni solo su BNB Chain

* **Pool stabile V3**: solo mainnet e testnet della BNB Chain.
* **Mercato interno e bundle**: creazione su FOUR / Flap, acquisto in bundle e vendita con un clic solo sulla mainnet della BNB Chain.
* **Bot capitalizzazione e copy trade**: il bot segue il menu delle reti ed è disponibile su ogni chain; l'**abbonamento capitalizzazione** si attiva solo sulla BNB Chain, ma una volta attivo vale su tutte le chain.

Se scegli la chain sbagliata la pagina resta consultabile, ma le operazioni vengono disattivate o compare l'invito a cambiare rete.

## Domande frequenti

### D: Perché alcune funzioni non sono disponibili sulle altre chain?

**R:** Il pool stabile V3 e il mercato interno con bundle esistono solo sulla BNB Chain; l'abbonamento capitalizzazione va attivato sulla BNB Chain. Tutte le altre funzioni seguono il selettore di rete.

### D: I costi sono gli stessi cambiando rete?

**R:** No. Il costo di deploy della piattaforma varia in base alla rete e al tipo di token, e anche il gas on-chain è diverso da chain a chain: fanno fede la pagina e la schermata di conferma del portafoglio.
