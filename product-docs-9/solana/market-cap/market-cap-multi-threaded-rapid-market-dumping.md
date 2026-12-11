---
description: Der Modus „Dump“ auf der Seite für Marktkapitalisierung und das Multithreading aus den erweiterten Einstellungen.
---

# Schneller Multithread-Dump

„Dump“ ist ein Modus auf der Seite für Marktkapitalisierung, „Multithreading“ eine Option in deren erweiterten Einstellungen – beides sind keine eigenen Tools. Wie du Token-Paar wählst, Wallets importierst und das Log liest, steht unter [Market-Cap-Bot](jup-volume-bot.md). Du kannst auch über den [Raydium-Einstieg](raydium-volume-bot.md) hinein und dann „Dump“ wählen.

## Vorbereitung

1. Ein Rechner oder Handy mit Solana-Wallet ([Phantom-Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Zuerst nach dem Haupttutorial Ziel-Token, Basis-Token und DEX wählen und Wallets importieren. Dump ist ein Verkauf: Die Wallets brauchen genug Ziel-Token und SOL für die Gebühren.
3. Gebühren wie in den anderen Modi: 0,001 SOL Servicegebühr pro Wallet-Transaktion, für Mitglieder 0,0001 SOL; dazu Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage.
4. Während des Laufs muss die Seite offen bleiben.
5. „Alles verkaufen“ in der „Wallet-Liste“ ist ein eigener Button und verkauft den Ziel-Token aus den gewählten Wallets. Hier geht es um den Modus „Dump“; „Alles verkaufen“ wurde nicht ausgelöst.

## Schritte

### 1. Ins Market-Cap-Management, Token und Wallets wählen

Öffne [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) oder den [Raydium-Einstieg](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0). Klicke oben rechts auf **Connect** und prüfe Netzwerk **Solana Mainnet**. Die Screenshots hier zeigen den leeren Zustand ohne verbundenes Wallet.

Wähle unter „Token-Paar“ Ziel- und Basis-Token, in der „DEX-Auswahl“ den passenden Pool und klicke dann in der „Wallet-Liste“ auf „Wallet importieren“. Die vollständigen Schritte stehen unter [Market-Cap-Bot](jup-volume-bot.md).

### 2. „Dump“ wählen und den Betrag setzen

Klicke unter „Modus“ auf „Dump“. Der Betrag ist standardmäßig „Fest“ 1000, im Screenshot ohne SOL-Suffix; alternativ „Alles“, „Zufällig“ oder „Zufälliger Prozentsatz“. Trage die Menge ein, die du verkaufen willst, und halte 1000 nicht für einen sinnvollen Standardwert für jeden Token.

Ein Feld „Zielpreis“ gibt es hier nicht, ebenso wenig RaydiumV2, RaydiumV3 oder ein eigenes Bedienelement „Pool-Typ“.

Das Ausführungsintervall (Sekunden) liegt standardmäßig bei 0 bis 1, die Slippage (%) bei 10, GAS steht auf „Standard“ mit 500000. Die erweiterten Einstellungen sind aus: Multithreading, mehrere Token gleichzeitig, Runden. Der Text dazu lautet: „Alle optionalen Funktionen sind hier gesammelt, standardmäßig eingeklappt – nicht anfassen, wenn du sie nicht brauchst.“

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Standardparameter im Modus Dump, Multithreading aus"><figcaption><p>„Dump“ wählen. Standardbetrag fest 1000, Multithreading standardmäßig aus</p></figcaption></figure>

### 3. Für parallele Transaktionen „Multithreading“ einschalten

Nach dem Einschalten zeigt der Bereich „1 aktiv“. Es erscheinen „Multithreading (mehrere Transaktionen gleichzeitig)“ mit Standardwert 4 und „Abstand zwischen Aufgaben (Sekunden)“ mit Standard 3 bis 4. Der Seitentext erklärt: Bei aktivem Multithreading greifen mehrere Worker unabhängig voneinander zufällige Wallets und führen sie in zufälligen Abständen aus.

Brauchst du keine parallelen Transaktionen, lass „Multithreading“ aus.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Multithreading im Modus Dump aktiviert, Standard 4, Abstand 3 bis 4 Sekunden"><figcaption><p>Nach dem Einschalten von „Multithreading“ steht dort 1 aktiv, standardmäßig 4 parallel, Abstand 3 bis 4 Sekunden</p></figcaption></figure>

### 4. Auf „Start“ klicken und die Seite offen lassen

Klicke im „Laufprotokoll“ auf „Start“, zum Beenden auf „Stop“. Ohne gewählten Token zeigt „Aktueller Preis“ unter Umständen $ NaN. Rechts steht „Gebühr: 0,001 SOL“. Während des Laufs bleibt die Seite offen. Screenshots von Ergebnissen gibt es hier nicht.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Laufprotokoll: Start, Stop, Gebühr 0,001 SOL"><figcaption><p>„Start“ klicken. Gebühr 0,001 SOL</p></figcaption></figure>

## Ergebnis und Hinweise

* „Dump“ und „Multithreading“ liegen auf derselben Seite für Marktkapitalisierung, keine eigenen Tools.
* Der aktuelle Dump-Modus hat kein Feld „Zielpreis“, kein RaydiumV2, kein RaydiumV3 und kein eigenes Bedienelement „Pool-Typ“.
* Pro Wallet-Transaktion fallen 0,001 SOL Servicegebühr an, für Mitglieder 0,0001 SOL; dazu Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage.
* Während des Laufs muss die Seite offen bleiben. Nach dem Schließen des Tabs bestellt kein Server weiter.
* Jede Transaktion geht echt on-chain. Prüfe vor dem Start Verkaufsmenge, Slippage und Wallet-Bestände.

## FAQ

### F: Welche Einheit hat der Standardbetrag 1000 im Dump-Modus?

**A:** Standard ist „Fest“ 1000, und das Eingabefeld trägt im Screenshot kein SOL-Suffix. Trage die Menge ein, die du verkaufen willst, und halte 1000 nicht für einen für alle Token passenden Standardwert. Alternativ „Alles“, „Zufällig“ oder „Zufälliger Prozentsatz“.

### F: Welchen Standardwert hat Multithreading?

**A:** Nach dem Einschalten steht „Multithreading (mehrere Transaktionen gleichzeitig)“ auf 4 und „Abstand zwischen Aufgaben (Sekunden)“ auf 3 bis 4. Brauchst du keine parallelen Transaktionen, lass es aus.

### F: Sind „Alles verkaufen“ und „Dump“ dasselbe?

**A:** Nein. „Alles verkaufen“ ist ein Button in der „Wallet-Liste“ und verkauft den Ziel-Token aus den gewählten Wallets. „Dump“ ist ein Modus unter „Modus“, bei dem du Betrag, Intervall und bei Bedarf Multithreading einstellst.

### F: Was kostet es, und was passiert beim Schließen der Seite?

**A:** 0,001 SOL Servicegebühr pro Wallet-Transaktion, für Mitglieder 0,0001 SOL, dazu Netzwerkgebühr, Prioritätsgebühr, Gebühren der Handelsplätze und Slippage. Verlässt du die Seite, stoppt der Auftrag; kein Server bestellt weiter.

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
