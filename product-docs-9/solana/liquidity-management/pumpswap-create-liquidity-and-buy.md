---
description: "Auf der einheitlichen Seite für Liquidität einen PumpSwap-Pool wählen; Servicegebühr 0,08 SOL pro Pool, on-chain etwa 0,01 SOL."
---

# PumpSwap: Liquidität erstellen und kaufen

Das Tool **Liquiditätspool erstellen** von GTokenTool bündelt das Anlegen von Pools mehrerer Plattformen auf einer Seite: Wallet verbinden, Plattform-Tab „**PumpSwap**“ wählen, Token-Paar und Mengen (oder Preis) eintragen, signieren – fertig. Der aktuelle Einstieg ist einheitlich [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); diese Seite beschreibt nur den Ablauf für **PumpSwap**. Die Servicegebühr der Plattform beträgt **0,08 SOL pro Pool** (einmalig beim Anlegen). On-chain kommen Anlegegebühren der Handelsplattform und Konto-Miete hinzu: etwa **0,01 SOL** On-Chain-Gebühren plus Netzwerkgebühr. **PumpSwap**-Pool. Nach dem Anlegen verwaltest du PumpSwap-LP mit dem Entfernen-, Verbrennen- oder Batch-Tool.

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), verbunden mit **Solana Mainnet**.
2. In der Wallet die Plattformgebühr **0,08 SOL pro Pool** sowie die unten beschriebenen On-Chain-Anlegekosten einplanen; dazu etwas SOL für Netzwerkgebühren.
3. Den **Ziel-Token** für den Pool (fungibles SPL oder Token-2022; NFTs können keinen Pool bilden) und genug Quote-Token bereithalten.
4. Die On-Chain-Anlegekosten bei PumpSwap liegen bei etwa **0,01 SOL**, dazu **0,08 SOL** Plattformgebühr und Netzwerkgebühren.
5. Stabile Netzwerkverbindung (bei Bedarf VPN/Beschleuniger).

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Prüfe oben rechts Chinesisch und **Solana Mainnet** und klicke auf „Connect“, um die Wallet mit den Token zu verbinden.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-pumpswap.png" alt="CreatePool PumpSwap im leeren Zustand"><figcaption><p>Liquiditätspool erstellen · PumpSwap (Gebühr: 0,08 SOL pro Anlegen)</p></figcaption></figure>

### 2. Plattform-Tab „PumpSwap“ wählen

Wähle oben auf der Seite die Plattform **PumpSwap** (aktuell ein eigener Plattform-Tab, kein Text „AMM PumpSwap“). Unterschiedliche Plattformen entsprechen unterschiedlichen DEX- und Pool-Verträgen; Positionen sind nicht austauschbar.

Trage wie auf der Seite angezeigt Mengen für Basis- und Quote-Token ein und speichere nach dem Anlegen Pool- und LP-Informationen. Erwähnt ältere Dokumentation eine kombinierte Funktion „Erstellen und kaufen“, richten sich die tatsächlichen Buttons und Optionen nach dem aktuellen CreatePool (ohne verbundene Wallet keine privaten Schlüssel eingeben).

### 3. Token-Paar wählen und Parameter eintragen

* **Menge Basis-Token**: Menge des Ziel-Tokens
* **Menge Quote-Token**: Menge auf der Preisseite
* **Startpreis**: ergibt sich aus dem Mengenverhältnis – vor dem Signieren prüfen

### 4. Gebühren prüfen, anlegen und signieren

Die Gebührenzeile zeigt die Plattformgebühr (**0,08 SOL pro Pool**). Wenn Startpreis und Mengen stimmen, klicke auf Anlegen/Bestätigen und signiere in der Wallet.

{% hint style="warning" %}
Der Pool ist sofort handelbar. Setze beim ersten Mal nur Geld ein, dessen Verlust du verkraftest; bringt Token-2022 Erweiterungen mit, die die Plattform nicht unterstützt, blockiert die Seite vor der Signatur.
{% endhint %}

### 5. Pool-Informationen speichern

Nach dem Anlegen speicherst du **Pool-Adresse** und Transaktionssignatur, prüfst, dass die Wallet LP-Token bzw. das Positions-NFT erhalten hat, und denkst dann erst über zusätzliche Liquidität oder Sperren/Verbrennen nach.

## Ergebnis und Hinweise

* Plattformgebühr **0,08 SOL** pro Pool, dazu On-Chain-Anlegekosten und Netzwerkgebühr.
* Anlegen ist keine dauerhafte Sperre: Später kannst du mit [Liquidität entfernen](remove-liquidity.md) abziehen; willst du belegen, dass „nicht abziehbar“ gilt, nutze [Liquidität verbrennen](burn-liquidity.md) oder [Sperre erstellen](../lock/create-lock.md).
* Eine auf Plattform A erstellte Position ist im Einstieg von Plattform B nicht sichtbar.

## FAQ

### F: Wie viel kostet das Erstellen eines Liquiditätspools?

**A:** Die Plattform berechnet einmalig **0,08 SOL pro Pool**. Dazu kommen On-Chain-Anlegekosten/Konto-Miete der gewählten DEX und Netzwerkgebühren – Details unter „Vorbereitung“ auf dieser Seite und in den Hinweisen der Seite.

### F: Wird Token-2022 unterstützt?

**A:** Fungibles SPL und Token-2022 werden unterstützt, aber jede Handelsplattform akzeptiert nur Erweiterungen von ihrer Whitelist; nicht unterstützte Erweiterungen werden vor dem Anlegen abgelehnt. NFTs (0 Dezimalstellen, Gesamtmenge 1) können keinen Pool bilden.

### F: Muss ich zuerst eine OpenBook-Markt-ID erstellen?

**A:** Bei **AMM V4** entsteht sie automatisch beim Anlegen; eine Markt-ID musst du nicht vorab eintragen. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca nutzen keinen OpenBook-Markt.

### F: Sperrt das Anlegen die Token dauerhaft?

**A:** Nein. Du erhältst LP-Token oder ein Positions-NFT und kannst die Liquidität später entfernen. Erst das Verbrennen der LP oder ein Sperr-Tool schränkt die Rückholung ein.

### F: Wie ziehe ich PumpSwap-Pools im Batch ab?

**A:** Mit [Liquidität im Batch entfernen](batch-remove-liquidity.md), 0,001 SOL pro Position.

## Verbinde dich mit GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram**: [offizielle Gruppe beitreten](https://t.me/gtokentool)
* **Twitter (X)**: [Neuigkeiten folgen](https://x.com/gtokentool)
* **Offizielle Doku**: [GitBook-Dokumentation](https://docs.gtokentool.com/)
* **Open Source**: [GitHub-Repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [YouTube-Kanal abonnieren](https://www.youtube.com/@GTokenTool)

> **Risikohinweis und Haftungsausschluss**
>
> GTokenTool behält sich das Recht vor, diese Ankündigung jederzeit und aus beliebigem Grund zu ändern, zu ersetzen oder zu widerrufen, ohne vorherige Ankündigung.
>
> Die Angaben dienen nur zur Information; GTokenTool empfiehlt keine virtuellen Assets, Produkte oder Aktionen dieser Plattform und übernimmt dafür keine Garantie. Virtuelle Assets schwanken stark; Investieren und Handeln birgt hohe Risiken. **Investiere vorsichtig.**
