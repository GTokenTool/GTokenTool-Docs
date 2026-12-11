---
description: Die 14 EVM-Netzwerke von GTokenTool und welche Funktionen kettenübergreifend laufen
---

# Multi-Chain-Unterstützung

Erstellungsseite und die meisten Tools von GTokenTool folgen dem Netzwerk-Schalter oben auf der Seite: Was du auf BNB Chain machst, läuft auf Ethereum, Base oder Arbitrum mit exakt denselben Schritten. Die wenigen Funktionen, die nur auf bestimmten Chains offen sind, stehen unten separat.

Wie du einen Token ausgibst und was jeder Schritt bedeutet, steht in [Standard-Token](../../chuang-jian-dai-bi/standard-token.md).

## EVM-Netzwerke (14 Chains)

Das Netzwerk wechselst du im Menü oben; mit `?chainId=` in der Adresszeile öffnest du eine Chain auch direkt.

| Netzwerk | chainId | Hinweis |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20, Hauptnetz für Token-Ausgabe und fast alle Tools |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | Ethereum-L2 von Coinbase |
| Arbitrum One | 42161 | Ethereum-L2 |
| Polygon | 137 | EVM-Chain |
| opBNB | 204 | L2 von BNB Chain |
| Core | 1116 | EVM-kompatibel |
| X Layer (OKB-Chain) | 196 | EVM-Netzwerk von OKX |
| Conflux eSpace | 1030 | EVM-kompatible Umgebung von Conflux |
| ApeChain | 33139 | EVM-Chain |
| Morph | 2818 | EVM-Chain |
| ARC | 5042 | EVM-Chain |
| Robinhood | 4663 | EVM-Chain |
| BNB Chain Testnet | 97 | Testnetz, die Token haben keinen realen Wert |

Gas zahlst du in der nativen Währung der jeweiligen Chain. Die Deployment-Gebühr hängt von Netzwerk und Token-Typ ab (Standard-Token: BSC 0,05 BNB, ETH/Base/ARB 0,02 ETH, Core 1 CORE, X Layer 0,2 OKB, Conflux 200 CFX); für alles andere gilt, was die Erstellungsseite anzeigt.

## Welche Funktionen Multi-Chain laufen

Diese Funktionen folgen dem Netzwerk-Schalter und sind nach dem Chain-Wechsel sofort nutzbar:

* Token-Ausgabe und Token-Verwaltung (7 Token-Typen)
* Pools und Liquidität: V2-Liquidität hinzufügen/entfernen, Liquidität erstellen und kaufen
* Batch-Tools: Batch-Versand, Viele-zu-viele-Überweisung, NFTs im Batch, Holder-Adressen im Batch erhöhen, Guthaben im Batch prüfen, Guthaben im Batch einsammeln
* Sperren: Token-Sperre, LP-Sperre, Sperr-Einträge
* Wallet-Tools: Wallets im Batch erzeugen, Vanity-Wallet, Guthaben-Abfrage, verdeckte Überweisung, Wallet-Vermögen migrieren
* On-Chain-Tools: Ownership-Verwaltung, Contract-Vanity-Adresse, Batch-Aufrufe, Inschriften, Token-Snapshot, Bilder-Upload
* Website, IDO, NFT, Staking-Mining, Launches

## Nur auf BNB Chain verfügbar

* **V3-Stable-Pool**: nur BNB Chain Mainnet und Testnetz.
* **Interne Pools und Bundles**: Anlegen, Bundle-Kauf und Ein-Klick-Verkauf bei FOUR / Flap, nur BNB Chain Mainnet.
* **Marktkapitalisierungs-Bot, Copy-Trading**: Die Bots folgen dem Netzwerk-Menü und laufen auf jeder Chain; die **Marktkapitalisierungs-Mitgliedschaft** lässt sich nur auf BNB Chain buchen, gilt danach aber auf allen Chains.

Bist du auf der falschen Chain, kannst du die Seite zwar weiter ansehen, die Aktionen sind aber gesperrt oder fordern dich zum Wechseln auf.

## FAQ

### F: Warum funktionieren manche Funktionen auf anderen Chains nicht?

**A:** V3-Stable-Pools sowie interne Pools und Bundles gibt es nur auf BNB Chain; die Marktkapitalisierungs-Mitgliedschaft wird auf BNB Chain gebucht. Alles andere folgt dem Netzwerk-Schalter.

### F: Kosten die Funktionen nach dem Chain-Wechsel gleich viel?

**A:** Nein. Die Plattformgebühr hängt von Netzwerk und Token-Typ ab, und Gas unterscheidet sich je Chain – maßgeblich sind die Anzeige auf der Seite und die Bestätigung in der Wallet.
