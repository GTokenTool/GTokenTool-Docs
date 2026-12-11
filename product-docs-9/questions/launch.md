---
description: Logo, Liquidität, Sperren, Marktkapitalisierung und Fragen nach dem Launch.
---

# Launch und Handel

Logo, Liquidität, Sperren, Marktkapitalisierung und typische Fragen nach dem Launch. Details in den jeweiligen Tutorials.

## Verwandte Tutorials

- [Liquidität und Pools](../evm/liquidity/README.md)
- [Sperren](../evm/lock/README.md)
- [Market-Cap-Bot](../evm/market/README.md)

Ein Token braucht Handel, um Wert zu schaffen – „fertig nach dem Erstellen“ stimmt nicht. Verwaltung, Handelsunterstützung und Fehlerbehebung entscheiden über den Projekterfolg.

### 1. Wo sind die Token nach der Ausgabe?

* Alle Token gehen an die „beim Erstellen verbundene Wallet-Adresse“.

### 2. Warum sehe ich den Token nicht in der Wallet?

* Manche Wallets zeigen ihn nicht automatisch; füge ihn manuell als benutzerdefinierten Token hinzu.

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. Wie verifiziere ich den Quellcode?

* Unterschiedlich je Chain: EVM (BSC, ETH, Base …) standardmäßig offen; X Layer manuell ([Anleitung](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng)); Solana, Sui, Ton derzeit nicht nötig; TRON manuell ([Anleitung](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. Wie wird der Token handelbar?

* Liquiditätspool anlegen. Anleitungen: [Raydium AMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity), [Raydium CPMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity), [CLMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity), [PumpSwap](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy), [Meteora DLMM](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity), [BSC Pool + 100 % Vorabkauf](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy), [Cetus Stable-Pool auf Sui](https://docs.gtokentool.com/sui/create-cetus-stable-pool).

### 5. Kann ich ohne Pool überweisen?

* Ja, Überweisungen hängen nicht vom Pool ab.

### 6. Warum meldet der Risiko-Check hohes Risiko?

* Standard-Token sind risikofrei. Viele Plattformen bewerten Rechte, Poolgröße und Verteilung; komplexe Funktionen (Prägen, Blacklist) werden öfter markiert. Dasselbe Token kann bei OKX sauber und bei Binance auffällig sein. Wer Risiko vermeiden will, nimmt einen **Standard-Token**.

### 7. Warum fehlt das Logo?

* Regeln je Wallet/Chain/Plattform: kostenpflichtig (Ave, TP), automatisch (OKX bei Solana), manuell mit Website und Socials (BSC, ETH), Datenübernahme von CMC/CG (PancakeSwap, Trust). Logo-Anfragen an den Gruppenadmin [@xuxugege](https://t.me/xuxugege).

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. Warum gibt es keinen Preis?

* Die Plattform entscheidet: Ave, Dextool, GMGN zeigen nach Pool und Trades; OKX eventuell; TP oft erst bei hohem Volumen, vielen Holdern und großem Pool.

### 9. Brauche ich Website und Whitepaper?

* Empfohlen. Ein reifes Projekt hat Website, Whitepaper, Telegram, X, Medium und Discord; optional Audit, CMC- und CG-Listung.

### 10. Kann ich den Token mit einem realen Unternehmen verbinden?

* Hängt vom Aufwand ab und ist selten; es braucht Technik und regulatorische Konformität.

### 11. Kann der Token auf anderen Chains genutzt werden?

* Technisch nur mit einer Cross-Chain-Bridge.

### 12. Kein Geld für Pool oder Logo – geht Presale?

* Ja, ein Presale sammelt vorab Kapital mit deinem Token für Marketing. [Runes-Presale](https://www.gtokentool.com/createInscription), [IDO](https://www.gtokentool.com/idov2?chainId=56).

### 13. Wer kann den Pool erstellen?

* Jede Adresse mit Token; meist das Projekt selbst. Bei „Handel manuell starten“ kann nur das Projekt den Pool anlegen.

### 14. Wo handeln Nutzer nach dem Pool?

* Dort, wo der Pool entstand: BSC auf PancakeSwap, ETH auf Uniswap, Solana auf Raydium usw.

### 15. Geht der Token im OKX-Web3- oder TP-Swap?

* Nicht immer; Wallets nutzen aggregierte DEX und haben eigene Anforderungen. Bei Problemen den Wallet-Support fragen.
