---
description: "Auf der einheitlichen Seite für Liquidität Raydium CLMM mit konzentrierter Liquidität wählen; Servicegebühr 0,08 SOL pro Pool."
---

# Stablecoin-Liquidität (CLMM)

Das Tool **Liquiditätspool erstellen** von GTokenTool bündelt das Anlegen von Pools mehrerer Plattformen auf einer Seite: Wallet verbinden, Pooltyp „**CLMM Stable-Pool**“ wählen, Token-Paar und Mengen (oder Preis) eintragen, signieren – fertig. Der aktuelle Einstieg ist einheitlich [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); diese Seite beschreibt nur den Ablauf für den **CLMM Stable-Pool**. Die Servicegebühr der Plattform beträgt **0,08 SOL pro Pool** (einmalig beim Anlegen). On-chain kommen Anlegegebühren der Handelsplattform und Konto-Miete hinzu: offiziell etwa **0,15 SOL**, empfohlen sind etwa **0,25 SOL** Puffer. Raydium **CLMM** (konzentrierte Liquidität). Geeignet für Liquidität rund um einen festgelegten Preisbereich; auch Single-Asset-Pools (nur der Ziel-Token) sind möglich.

## Video-Tutorial

{% embed url="https://youtu.be/cGobK9dgxZ4" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), verbunden mit **Solana Mainnet**.
2. In der Wallet die Plattformgebühr **0,08 SOL pro Pool** sowie die unten beschriebenen On-Chain-Anlegekosten einplanen; dazu etwas SOL für Netzwerkgebühren.
3. Den **Ziel-Token** für den Pool (fungibles SPL oder Token-2022; NFTs können keinen Pool bilden) und genug Quote-Token bereithalten.
4. Die offizielle CLMM-Anlegegebühr liegt bei etwa **0,15 SOL**; empfohlen sind insgesamt etwa **0,25 SOL** plus 0,08 SOL Plattformgebühr – maßgeblich ist die Seite.
5. Stabile Netzwerkverbindung (bei Bedarf VPN/Beschleuniger).

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Prüfe oben rechts Chinesisch und **Solana Mainnet** und klicke auf „Connect“, um die Wallet mit den Token zu verbinden.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-clmm-stable.png" alt="CreatePool CLMM im leeren Zustand"><figcaption><p>Liquiditätspool erstellen · Raydium CLMM Stable-Pool (Gebühr: 0,08 SOL pro Anlegen)</p></figcaption></figure>

### 2. Pooltyp „CLMM Stable-Pool“ wählen

Wähle oben auf der Seite den Pooltyp **CLMM Stable-Pool**. Die Optionen entsprechen unterschiedlichen DEX- und Pool-Verträgen; Positionen sind nicht austauschbar.

Bei CLMM trägst du **Startpreis** und Einzahlungsmenge ein und solltest den Preisbereich verstehen: Nur solange der Preis in deinem Bereich liegt, verdienst du laufend Gebühren.

### 3. Token-Paar wählen und Parameter eintragen

* **Startpreis**: wie viel Quote-Token ein Ziel-Token wert ist
* **Einzahlungsmenge**: gemäß Seitenvorgabe; optional als Single-Asset-Pool nur mit dem Ziel-Token
* **Gebührenstufe**: aus den auf der Seite angebotenen Stufen wählen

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

### F: Was ist ein Single-Asset-Pool?

**A:** Du kannst zunächst nur den Ziel-Token einzahlen und einen Preisbereich festlegen; die andere Seite entsteht durch Trades. Das bindet weniger Kapital, funktioniert aber nur, solange der Preis im Bereich bleibt.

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

