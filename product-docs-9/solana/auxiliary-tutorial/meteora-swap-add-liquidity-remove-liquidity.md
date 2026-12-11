---
description: "Ergänzendes Tutorial zum Erstellen und Abziehen von DLMM-/DAMM-Liquidität in der Meteora-Oberfläche oder mit GTokenTool."
---

# Meteora Swap: Liquidität hinzufügen/entfernen

Meteora stellt Liquiditätsinfrastruktur für Solana bereit (darunter dynamische Pools und DLMM). Nach dem Erstellen eines Pools können Token über Aggregatoren wie Jupiter geroutet werden (die Anzeige hängt von den Jupiter-Regeln und der Poolqualität ab).

## Vorbereitung

1. Solana-Wallet mit genug Ziel- und Quote-Token (SOL/USDC usw.).
2. Für eine leichtere Aufnahme durch Aggregatoren musst du deren Anforderungen an Liquiditätsgröße usw. erfüllen (maßgeblich ist die Jupiter-Dokumentation).
3. Alternativ wählst du direkt in GTokenTool CreatePool **DLMM** oder **DAMM V2**.

## Schritte

### Empfohlen: GTokenTool

Öffne [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), wähle **DLMM** oder **DAMM V2** und fülle das Formular gemäß dem jeweiligen Tutorial aus. Plattformgebühr **0,08 SOL pro Pool**.

### Offizielle Oberfläche (ergänzend)

1. Öffne die Meteora-App: [https://app.meteora.ag](https://app.meteora.ag) (die Einstiege je Pooltyp richten sich nach der Navigation der Website). Suche Create Pool / Pool erstellen:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Wähle Create Pool / Pool erstellen und je nach Projekt den Pooltyp (Volatiler Pool / Stable-Pool usw.; manche Meme-Optionen sperren Liquidität eventuell dauerhaft – lies die Hinweise genau).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Wähle Base (dein Token) und Quote (SOL/USDC usw.) und gib die Startmengen ein, um den Preis festzulegen.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. Nach der Bestätigung in der Wallet öffnet sich die Pool-Seite, auf der du mit Deposit / Withdraw / Swap arbeitest.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### Liquidität abziehen

Wähle auf der offiziellen Pool-Seite **Withdraw** oder nutze bei GTokenTool [Liquidität entfernen](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) (bei DAMM V2 usw. den richtigen Pooltyp wählen).

## FAQ

### F: Brauche ich unbedingt 500 US-Dollar Liquidität?

**A:** Das ist ein Erfahrungswert aus älteren Dokumenten für „leichter auf Jupiter“, keine harte On-Chain-Bedingung fürs Anlegen; maßgeblich sind die aktuellen Listing-/Routing-Anforderungen von Jupiter.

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
