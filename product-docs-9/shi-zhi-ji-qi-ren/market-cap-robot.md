---
description: "Market-Cap-Bot: mit eigenen Batch-Wallets Volumen erzeugen, kaufen, verkaufen, Swing-Trading – auf mehreren EVM-Chains."
---

# Market-Cap-Bot

Der Market-Cap-Bot handelt deinen eigenen Token über eine Reihe selbst erzeugter oder importierter Wallets: Volumen und Aktivität kommen aus Wallets, die dir gehören – nicht aus gemieteten. Strategien: Buy, Sell, Volumen erzeugen und Swing-Trading (inklusive Anti-MEV-Volumen). Betragsbereich, Takt und Slippage sind einstellbar, jede Transaktion landet im Lauf-Log.

## Video-Tutorial

{% embed url="https://youtu.be/wogKatGN3Ls" %}

Der Bot läuft im eigenen Browser-Tab und schickt nichts an einen Server; das Netzwerk folgt dem Menü oben, jede EVM-Chain des Hauptangebots funktioniert.

## Vorbereitung

1. Eine Browser-Wallet: MetaMask oder eine beliebige EVM-Wallet als Haupt-Wallet der Seite. Installation: [MetaMask installieren](../fu-zhu-xin-xi/metamask-installation.md).
2. Lauf-Wallets: unter „Bot-Wallets“ eine Reihe erzeugen oder bestehende Schlüssel importieren. Die Schlüssel bleiben im lokalen Browser, eine Entsperrmethode lässt sich setzen; jedes Wallet muss einzeln aufgeladen werden: Kaufbetrag pro Transaktion plus etwas Gas.
3. Gebühren: Die Servicegebühr pro Transaktion hängt an der Chain (auf BSC 0,0001 BNB pro Transaktion, auf Ethereum 0,00003 ETH pro Transaktion, maßgeblich ist die Anzeige). Mit Market-Cap-Mitgliedschaft kostet der gemeinsame Plattform-Node nichts pro Transaktion. **Die Mitgliedschaft gibt es nur auf der BNB Chain**, danach gilt sie auch auf anderen Chains.
4. Der Token hat einen Pool: Nach Eingabe der Vertragsadresse listet das Panel die handelbaren Pools (Pool-Typ, Kurswährung, Fee-Tier).

## Schritte

### 1. Netzwerk wählen und Wallet verbinden

Öffne [Market-Cap-Bot](https://www.gtokentool.com/bot/robot?chainId=56), wähle im Netzwerkmenü oben die Chain und klick rechts oben auf „Wallet verbinden“, dann **Injected** (Browser-Erweiterung wie MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Beim Verbinden Injected wählen</p></figcaption></figure>

### 2. Token-Adresse eintragen und Pool wählen

Unter „1 · Handelsziel“ die Token-Vertragsadresse einfügen; das Panel liest die handelbaren Pools automatisch. Der Node ist standardmäßig der Plattform-Node (mit Mitgliedschaft kostet der gemeinsame Node nichts); beim Pool wählst du „automatisch nach Liquidität“ oder „manuell festlegen“.

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Token-Adresse eintragen, Node und Pool wählen</p></figcaption></figure>

### 3. Strategie wählen und Parameter setzen

Unter „2 · Strategie“ eine Strategie wählen: Buy, Sell, Volumen, Swing-Trading oder Anti-MEV-Volumen. Danach Betragsbereich pro Transaktion, Abstand zwischen den Chargen und Slippage einstellen; unter „Erweitert“ kommen Zielpreis und Wallet-Zuteilung dazu.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Strategie wählen, Betrag, Abstand und Slippage einstellen</p></figcaption></figure>

### 4. Wallets vorbereiten und starten

Unter „3 · Lauf“ auf „Wallets verwalten“ klicken und Lauf-Wallets erzeugen oder importieren; dann „Wallets vorbereiten“ (jedem Wallet Gas und Kaufbetrag nachfüllen) und anschließend „Vorab freigeben“.

Als Ausführungsart „Sicher“ oder „Schnell“ wählen und die Zahl der Wallets pro Runde setzen. Beim ersten Lauf besser 1 Wallet pro Runde mit kleinem Betrag, die Fills und Fehlergründe im Log prüfen und dann hochskalieren.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Bot-Wallets: Batch-Wallets erzeugen oder importieren</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Ausführungsart und Wallets pro Runde setzen, dann starten</p></figcaption></figure>

### 5. Lauf-Log ansehen und stoppen

Das Log zeigt jede Runde und jede Transaktion; Transaktions-Hashes öffnen direkt den Block-Explorer. Seitenwechsel stoppt den Bot nicht, Schließen oder Neuladen schon. Nach dem Stopp sammelst du Token und native Währung auf derselben Seite auf eine Adresse ein.

## Ergebnis und Hinweise

* Der feste Verlust pro Runde „Kauf + Verkauf“: Kaufsteuer + Verkaufssteuer + Poolgebühr × 2 + Preisschock × 2 + Gas × 2. In einem Pool ohne Steuer sind das rund 0,6 %–1 %, bei 5 %/5 % Steuer liegt ein Hin und Zurück schon über 10 %.
* Zu schnell bedeutet Sandwich-Risiko (Frontrunning); besser mit 1 Wallet pro Runde und etwas längerem Abstand starten.
* Die Schlüssel liegen nur im lokalen Browser; pass auf Exporte auf, wer sie hat, kommt an die Coins.
* Der Bot hängt am Tab: Schließen oder Neuladen beendet laufende Aufgaben.
* Die Mitgliedschaft gibt es nur auf der BNB Chain; danach nutzen die Bots auch auf anderen Chains den gemeinsamen Node ohne Gebühr pro Transaktion.

## FAQ

### F: Geht es nur mit Mitgliedschaft?

**A:** Nein, es läuft auch ohne – mit niedrigeren Limits und höherer Servicegebühr pro Transaktion. Mit Mitgliedschaft kostet der gemeinsame Node nichts pro Transaktion; abschließen lässt sie sich nur auf der BNB Chain, danach gilt sie auf allen Chains.

### F: Wo liegen die Wallet-Schlüssel?

**A:** Die erzeugten Wallets liegen in deinem Browser, ein Reload löscht sie nicht, und du kannst sie jederzeit exportieren; optional mit Entsperrmethode verschlüsselt.

### F: Welche Chains laufen?

**A:** Was im Netzwerkmenü steht – die EVM-Chains des Hauptangebots: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, Robinhood und weitere.

### F: Warum werde ich gesandwicht?

**A:** Ein Sandwicher sieht deinen Kauf und legt davor und danach je eine Transaktion ein, um die Differenz abzugreifen. Nimm die Strategie „Anti-MEV-Volumen“ oder verlängere den Abstand und senke die Wallets pro Runde.

### F: Was kostet das Volumen?

**A:** Die festen Verluste pro Kauf-und-Verkauf-Runde stehen oben unter „Ergebnis und Hinweise“; Ziel ist, den strukturellen Verlust klein zu halten – nicht, Gewinn zu machen.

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

