---
description: Was Token-Ausgabe ist, welche Chain passt und ob Code nötig ist – Grundlagen vor dem ersten Token.
---

# Grundlagen

Was Token-Ausgabe bedeutet, welche Chain passt und ob Code nötig ist – die Basics vor dem ersten Token. Details stehen in den jeweiligen Funktions-Tutorials.

## Verwandte Tutorials

- [Funktionsübersicht](../functions.md)
- [Multi-Chain-Unterstützung](../evm/start/duo-lian-zhi-chi.md)
- [Token-Typen im Vergleich](../chuang-jian-dai-bi/dai-bi-lei-xing.md)

Dieser Abschnitt erklärt die Kernbegriffe und Logik der Token-Ausgabe, damit Einsteiger nicht in Begriffsfallen tappen. Zentrale Fragen:

### 1. Was heißt „Token ausgeben“ genau?

* **Token-Ausgabe:** Einen Token auf einer Blockchain anlegen; Name und Menge bestimmst du, du bist der Gründer.

### 2. Welche Chain passt für Einsteiger?

* **Technische Eignung:** Nach Aufwand und Kosten sind **BSC und Solana** für den Einstieg am besten; GTokenTool unterstützt mehrere große Chains.

### 3. Wie gebe ich einen Token aus?

* Normalerweise schreibt ein Entwickler den Vertrag und deployt ihn. Ohne Programmierkenntnisse nutzt du eine Ein-Klick-Plattform wie GTokenTool und zahlst eine kleine Servicegebühr.

### 4. Hat die Plattform eine Hintertür?

* Die Plattform verdient an der Servicegebühr pro Erstellung. Die GTokenTool-Verträge sind offen und im Block-Explorer verifizierbar; bei Bedenken prüfe den Code selbst.

### 5. Wie viel Servicegebühr fällt an?

* Je Chain unterschiedlich, meist in der nativen Währung: BNB auf BNB Chain, SOL auf Solana. Siehe [Gebührenseite](https://docs.gtokentool.com/fu-wu-fei-yong).

### 6. Kann ich nach der Ausgabe handeln?

* Ja, sobald ein Liquiditätspool für den Token existiert.

### 7. Kommt der Token auf Binance oder OKX?

* Theoretisch nein, außer die Börse unterstützt ihn.

### 8. Zeigt der Token einen Preis?

* Manche Plattformen (Ave, GMGN, Dextool) zeigen ihn, andere nicht; frage beim jeweiligen Support.

### 9. Sehe ich Logo und Beschreibung?

* Regeln unterscheiden sich je Plattform und Wallet: direkt sichtbar, kostenpflichtig oder gar nicht.

### 10. Erscheint mein Token bei GMGN und DexScreener?

* Ja; nach Liquidität und ersten Trades ist er dort sowie bei Ave und Dextool auffindbar.

### 11. Ist mein Token im Risiko-Check komplett grün?

* Das hängt von Chain und Funktionen ab. Ohne Risiko nimm einen Standard-Token; jede Zusatzfunktion kann als Risiko gelten.

### 12. Was ist ein „interner Pool“ und wie unterscheidet er sich?

| Typ | Pool | Token-Besitz | Funktionen | Kontrolle |
| --- | --- | --- | --- | --- |
| Interner Launch | Kein Pool nötig | Muss gekauft werden, keine Start-Token | Keine | Kaum Kontrolle |
| Ein-Klick-Ausgabe | Pool manuell anlegen | Alle Token in deiner Wallet | Funktionen möglich | Mehr Kontrolle |

* Interner Launch: kein Pool nötig, aber du hast keine Token und musst kaufen; keine Funktionen, kaum Kontrolle.
* Ein-Klick-Ausgabe: alle Token gehen an deine Adresse, Pool legst du selbst an; mehr Kontrolle und verschiedene Token-Typen.

Neben der [Ein-Klick-Ausgabe](https://sol.gtokentool.com/zh-CN/Token/createToken) unterstützt GTokenTool den [Pump-Innenpool](https://sol.gtokentool.com/zh-CN/pump/bundle) und [LetsBonk](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken) mit mehreren Bundle-Tools.

### 13. Wer hat die Rechte am Token? Wie ändere ich Funktionen?

* Manche Token haben Rechte, manche nicht (Standard). Falls ja, liegen sie bei der Wallet, die die Gebühr gezahlt hat. Über Konsole oder Rechte-Tool nutzt oder verzichtest du darauf.
* [Solana-Token verwalten](https://sol.gtokentool.com/), [BSC-Multi-Chain-Konsole](https://www.gtokentool.com/managetokens).

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-17-34.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-20-46.png" alt=""><figcaption></figcaption></figure>

### 14. Welche Wallet brauche ich?

* **Wallet (Software/Erweiterung):** Am PC Chrome plus Wallet-Erweiterung, empfohlen MetaMask oder OKX Web3. Am Handy OKX, TP oder MetaMask.
* **Assets:** Die Wallet-Adresse braucht Guthaben für die Gebühren. Für BSC mindestens 0,05 BNB.
