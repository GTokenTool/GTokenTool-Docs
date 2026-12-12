---
description: "Auf der einheitlichen Seite für Liquidität den Raydium AMM V4 wählen: OpenBook-Markt wird automatisch erstellt und Liquidität eingebracht; Servicegebühr 0,08 SOL pro Pool."
---

# Raydium AMM: Liquidität erstellen

Das Tool **Liquiditätspool erstellen** von GTokenTool bündelt das Anlegen von Pools mehrerer Plattformen auf einer Seite: Wallet verbinden, Pooltyp „**AMM V4**“ wählen, Token-Paar und Mengen (oder Preis) eintragen, signieren – fertig. Der aktuelle Einstieg ist einheitlich [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); diese Seite beschreibt nur den Ablauf für **AMM V4**. Die Servicegebühr der Plattform beträgt **0,08 SOL pro Pool** (einmalig beim Anlegen). On-chain kommen Anlegegebühren der Handelsplattform und Konto-Miete hinzu: Auf dem Mainnet sind neben der Quote-Liquidität üblicherweise insgesamt etwa **0,80 SOL** einzuplanen (inklusive automatisch erstelltem Markt); im Testnetz können es wegen höherer Raydium-Anlegegebühren etwa **1,65 SOL** sein. Raydium **AMM V4** (in Dokumenten oft AMM V2/V4 oder Standardpool genannt – im Kern derselbe AMM-Typ).

## Videotutorial

{% embed url="https://youtu.be/N6rQNz1uoxw" %}

{% embed url="https://youtu.be/Gbt3ew_FLyk" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), verbunden mit **Solana Mainnet**.
2. In der Wallet die Plattformgebühr **0,08 SOL pro Pool** sowie die unten beschriebenen On-Chain-Anlegekosten einplanen; dazu etwas SOL für Netzwerkgebühren.
3. Den **Ziel-Token** für den Pool (fungibles SPL oder Token-2022; NFTs können keinen Pool bilden) und genug Quote-Token bereithalten.
4. Neben der Quote-Liquidität braucht AMM V4 etwa **0,65 SOL** (OpenBook-/Pool-Konto-Miete, Plattformgebühr und Gas); auf dem Mainnet sind insgesamt etwa **0,80 SOL** üblich (plus die eingebrachte Quote-Währung) – maßgeblich ist die Seite.
5. Stabile Netzwerkverbindung (bei Bedarf VPN/Beschleuniger).

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Prüfe oben rechts Chinesisch und **Solana Mainnet** und klicke auf „Connect“, um die Wallet mit den Token zu verbinden.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-amm-v4.png" alt="CreatePool AMM V4 im leeren Zustand"><figcaption><p>Liquiditätspool erstellen · Raydium AMM V4 (Gebühr: 0,08 SOL pro Anlegen)</p></figcaption></figure>

### 2. Pooltyp „AMM V4“ wählen

Wähle oben auf der Seite den Pooltyp **AMM V4**. Die Optionen entsprechen unterschiedlichen DEX- und Pool-Verträgen; Positionen sind nicht austauschbar.

AMM V4 **erstellt beim Anlegen automatisch den OpenBook-Markt**; eine separate Markt-ID musst du weder anlegen noch eintragen.

### 3. Token-Paar wählen und Parameter eintragen

* **Menge Basis-Token**: Menge des Ziel-Tokens, nicht mehr als das Guthaben
* **Menge Quote-Token**: Menge auf der Preisseite (SOL/USDC usw.), nicht mehr als das Guthaben
* **Startpreis**: ergibt sich automatisch aus dem Mengenverhältnis – vor dem Signieren unbedingt prüfen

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

### F: Unterstützt Raydium AMM Token-2022?

**A:** Das klassische AMM V4 ist vor allem für Standard-SPL gedacht; für Token-2022 wählst du besser **CPMM** oder einen anderen unterstützten Pooltyp.

### F: Was passiert bei zu wenig Startliquidität?

**A:** Eine zu kleine Quote-Seite kann Raydium ablehnen (z. B. Fehler 0x39); erhöhe beide Seiten oder zumindest die Preisseite.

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
