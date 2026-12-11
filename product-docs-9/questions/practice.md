---
description: "Von der Erstellungsseite bis zum erfolgreichen Deployment: Wallet verbinden, Parameter ausfüllen, Gebühren bestätigen."
---

# Token erstellen in der Praxis

Von der Erstellungsseite bis zum Deployment: Wallet verbinden, Parameter ausfüllen, Gebühren bestätigen. Details in den jeweiligen Tutorials.

## Verwandte Tutorials

- [Standard-Token](../chuang-jian-dai-bi/standard-token.md)
- [Token-Typen im Vergleich](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Servicegebühren](../fu-wu-fei-yong.md)

Dieser Abschnitt erklärt den technischen Ablauf – von der Chain-Wahl bis zum Deployment – in einfacher Sprache.

### 1. Basisdaten

* **Name:** Vollständiger Token-Name, z. B. „GToken Demo“; Deutsch, Englisch oder gemischt.
* **Symbol:** Kürzel, z. B. `GTD`; üblich sind 3–5 Großbuchstaben.
* **Gesamtangebot:** Maximale Menge, empfohlen 1–10 Mrd. (einmalige Prägung, keine Mining-Ausschüttung).
* **Dezimalstellen:** Kleinste Einheit; Standard beibehalten.
* **Bild:** Manche Chains erlauben ein Logo (Solana), andere nicht (BSC); ein hochgeladenes Logo wird nicht überall angezeigt.

### 2. Erweiterte Funktionen

* **Nachprägen:** Beliebig viele zusätzliche Token.
* **Blacklist:** Adressen können Token weder senden noch verkaufen.
* **Whitelist:** Adressen erhalten Ausnahmen, z. B. bei Steuer oder Halte-Limit.
* **Burn-Gebühr:** Ein Teil jeder Transaktion geht an die Burn-Adresse (Deflation).
* **Marketing-Gebühr:** Ein Teil geht automatisch an die Marketing-Wallet.
* **Liquiditäts-Gebühr:** Ein Teil fließt automatisch in den Pool.
* **Holder-Dividende:** Ein Teil kauft das Dividenden-Token und verteilt es an Holder.
* **LP-Dividende:** Ein Teil kauft das Dividenden-Token und verteilt es an LP-Halter.
* **Max. Haltevolumen:** Obergrenze pro Wallet gegen „Whale“-Kontrolle.
* **Empfehlungsbonus:** Airdrop verknüpft Ebenen; bei Trades der unteren Ebene erhält die obere eine Provision. Bis 3 Ebenen, Einheit %.
* **Handel manuell starten:** Nach dem Pool muss dies aktiviert werden, sonst kein Handel.
* **Holder-Adressen erhöhen:** Pro Trade geht die kleinste Einheit an zufällige Adressen, maximal 10.
* **Bot-Killer:** Käufe innerhalb weniger Sekunden nach dem Start werden als Bot gesperrt.
* **Standard-Token:** keine Funktionen, Steuern oder Rechte; reiner Token, Risiko-Check grün.
* **Holder-Dividende:** Holder erhalten ein anderes Token (USDT, BNB usw.).
* **Marketing-Token:** Steuer legt automatisch Liquidität an und schafft Marketingertrag.
* **LP-Dividende:** Wer Liquidität stellt und LP hält, erhält zusätzliche Belohnungen.
* **Zins-Token:** Halten erzeugt automatisch Zinseszins, der Saldo wächst (Ertrag aus Prägung, nicht aus Trades).
* **NFT + LP:** Das Dividenden-Token braucht einen passenden Pool (U-Pool zahlt U, BNB-Pool zahlt WBNB).
* **Blackhole-Dividende:** Wer Token an die Burn-Adresse sendet, qualifiziert sich für Dividenden.
* **Protokoll 314:** Token-Vertrag, der ohne Swap handelbar ist.
* **Runes:** Nutzer senden BNB/ETH an die Presale-Adresse und minten (Frühfinanzierung).
* **Pool-Burn:** Der Pool verbrennt regelmäßig Token; bei konstanter Gegenseite steigt der Preis.
* **LP-Mining:** Wer Liquidität stellt, erhält Mining-Belohnungen.

### 3. Unterschiede je Chain

* **EVM (BSC, ETH, Base, X Layer …)**: reichste Funktionen für komplexe Verträge; höhere Kosten und Komplexität; meist kein Logo.
* **Solana**: hohe Reichweite, Logo möglich, preisstabile Token; einfache Funktionen (Standard, Token-2022 mit Gebühr, Holder-Dividende); Blacklist, Prägen, Metadaten.
* **Sui**: Logo und preisstabile Token; nur ein Typ ohne Steuer; Blacklist, Prägen, Metadaten.
* **TRON**: Logo und Beschreibung änderbar; teuer, nur Standard und reine Gebührentoken; Namen wie URLs, Fake- oder chinesische Token werden leicht gesperrt.
* **TON**: Logo; nur ein Typ; Prägen und Metadaten möglich.
