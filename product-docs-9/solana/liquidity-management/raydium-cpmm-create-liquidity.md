---
description: "Auf der einheitlichen Seite für Liquidität den Raydium CPMM wählen: kein OpenBook nötig, Token-2022 unterstützt; Servicegebühr 0,08 SOL pro Pool."
---

# Raydium CPMM: Liquidität erstellen

Das Tool **Liquiditätspool erstellen** von GTokenTool bündelt das Anlegen von Pools mehrerer Plattformen auf einer Seite: Wallet verbinden, Pooltyp „**CPMM**“ wählen, Token-Paar und Mengen (oder Preis) eintragen, signieren – fertig. Der aktuelle Einstieg ist einheitlich [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); diese Seite beschreibt nur den Ablauf für **CPMM**. Die Servicegebühr der Plattform beträgt **0,08 SOL pro Pool** (einmalig beim Anlegen). On-chain kommen Anlegegebühren der Handelsplattform und Konto-Miete hinzu: etwa **0,26–0,28 SOL** On-Chain-Kosten (plus Netzwerkgebühr) – maßgeblich ist die Seite. Raydium **CPMM** (konstantes Produkt, neuer Standardpool). Laut Seite berechnet Raydium beim Anlegen eines neuen CPMM offiziell etwa **0,2 SOL** (inklusive On-Chain-Konten und GAS, maßgeblich ist die Seite).

## Video-Tutorial

{% embed url="https://youtu.be/LuwCsEjAEJg" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), verbunden mit **Solana Mainnet**.
2. In der Wallet die Plattformgebühr **0,08 SOL pro Pool** sowie die unten beschriebenen On-Chain-Anlegekosten einplanen; dazu etwas SOL für Netzwerkgebühren.
3. Den **Ziel-Token** für den Pool (fungibles SPL oder Token-2022; NFTs können keinen Pool bilden) und genug Quote-Token bereithalten.
4. Neben den 0,08 SOL Plattformgebühr kostet das CPMM-Anlegen on-chain etwa **0,26–0,28 SOL** (die Seite nennt auch offiziell etwa 0,2 SOL) – plane nach der Anzeige vor dem Absenden.
5. Stabile Netzwerkverbindung (bei Bedarf VPN/Beschleuniger).

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Prüfe oben rechts Chinesisch und **Solana Mainnet** und klicke auf „Connect“, um die Wallet mit den Token zu verbinden.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-cpmm.png" alt="CreatePool CPMM im leeren Zustand"><figcaption><p>Liquiditätspool erstellen · Raydium CPMM (Gebühr: 0,08 SOL pro Anlegen)</p></figcaption></figure>

### 2. Pooltyp „CPMM“ wählen

Wähle oben auf der Seite den Pooltyp **CPMM**. Die Optionen entsprechen unterschiedlichen DEX- und Pool-Verträgen; Positionen sind nicht austauschbar.

CPMM **braucht keine** OpenBook-Markt-ID, ist meist günstiger als der alte Weg mit manuell erstelltem Markt und besser für Token-2022 geeignet.

### 3. Token-Paar wählen und Parameter eintragen

* **Menge Basis-Token**: Menge des Ziel-Tokens
* **Menge Quote-Token**: Menge auf der Preisseite, z. B. SOL
* **Startpreis**: ergibt sich automatisch aus dem Mengenverhältnis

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

