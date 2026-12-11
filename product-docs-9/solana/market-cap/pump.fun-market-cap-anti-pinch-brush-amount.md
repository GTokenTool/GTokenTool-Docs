---
description: Anti-Sandwich-Volumen – der Modus auf der Seite für Marktkapitalisierung, inklusive Token als Gebühr und Flash Loan.
---

# Anti-Sandwich-Volumen

„Anti-Sandwich-Volumen“ ist ein Modus auf der Seite für Marktkapitalisierung, keine eigene URL. Token-Paar wählen, Wallets importieren, Intervall setzen und Log ansehen funktionieren wie in [Market-Cap-Bot](jup-volume-bot.md). Hier kommen nur die Felder dazu, die dieser Modus zusätzlich hat.

Der Einstieg führt über [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) oder den [Raydium-Einstieg](raydium-volume-bot.md); danach unter „Modus“ auf „Anti-Sandwich-Volumen“ klicken.

## Videotutorial

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Vorbereitung

1. Ein Rechner oder Handy mit Solana-Wallet ([Phantom-Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Zuerst nach [Market-Cap-Bot](jup-volume-bot.md) Ziel-Token, Basis-Token und DEX wählen und Wallets importieren.
3. Die importierten Wallets brauchen eigenes SOL für Servicegebühr, Netzwerkgebühr und Gas-Prioritätsgebühr; zum Kaufen zusätzlich genug Basis-Token.
4. Gebühren wie in den anderen Modi: 0,001 SOL Servicegebühr pro Wallet-Transaktion, für Mitglieder 0,0001 SOL; dazu Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage.
5. Während des Laufs muss die Seite offen bleiben.

## Schritte

### 1. Ins Market-Cap-Management, Token, DEX und Wallets wählen

Öffne [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) (Standard-DEX ist PumpFun AMM) oder nutze den [Raydium-Einstieg](raydium-volume-bot.md). Klicke oben rechts auf **Connect** und prüfe Netzwerk **Solana Mainnet**. Die Screenshots hier zeigen den leeren Zustand ohne verbundenes Wallet.

Wähle unter „Token-Paar“ Ziel- und Basis-Token, in der „DEX-Auswahl“ den passenden Pool und klicke dann in der „Wallet-Liste“ auf „Wallet importieren“. Screenshots und Erläuterungen dazu stehen im Haupttutorial.

### 2. „Anti-Sandwich-Volumen“ wählen und die Felder prüfen

Klicke unter „Modus“ auf „Anti-Sandwich-Volumen“. Die Betragsoptionen sind wie bei „Pump“: standardmäßig „Fest“ 0,01 SOL, alternativ „Alles“, „Zufällig“ oder „Zufälliger Prozentsatz“. Das Ausführungsintervall (Sekunden) liegt standardmäßig bei 0 bis 1, die Slippage (%) bei 10, GAS steht auf „Standard“ mit 500000.

Die Seite empfiehlt, GAS bei Anti-Sandwich-Volumen niedriger zu setzen; wirst du gesandwicht, kannst du GAS auf 2 bis 3 Millionen erhöhen. Passe die Werte an deine Situation an und übernimm nicht einfach die Standardwerte.

Die erweiterten Einstellungen sind aus: Multithreading, mehrere Token gleichzeitig, Token als Gebühr, Flash Loan, Runden. „Token als Gebühr“ und „Flash Loan“ sind die Optionen, die Anti-Sandwich-Volumen gegenüber „Pump“ zusätzlich bietet. Der Text dazu lautet: „Alle optionalen Funktionen sind hier gesammelt, standardmäßig eingeklappt – nicht anfassen, wenn du sie nicht brauchst.“

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Modus Anti-Sandwich-Volumen: Betrag, Ausführungsparameter sowie Token als Gebühr und Flash Loan"><figcaption><p>„Anti-Sandwich-Volumen“ wählen. In den erweiterten Einstellungen erscheinen „Token als Gebühr“ und „Flash Loan“, standardmäßig aus</p></figcaption></figure>

### 3. Auf „Start“ klicken und die Seite offen lassen

Klicke im „Laufprotokoll“ auf „Start“, zum Beenden auf „Stop“. Ohne gewählten Token zeigt „Aktueller Preis“ unter Umständen $ NaN. Rechts steht „Gebühr: 0,001 SOL“. Während des Laufs bleibt die Seite offen. Screenshots von Ergebnissen gibt es hier nicht.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Laufprotokoll: Start, Stop, Gebühr 0,001 SOL"><figcaption><p>„Start“ klicken. Gebühr 0,001 SOL</p></figcaption></figure>

## Ergebnis und Hinweise

* „Anti-Sandwich-Volumen“ ist ein Modus auf derselben Seite, kein eigenes Tool und ohne eigene URL.
* Slippage beim Kauf nicht zu hoch und nicht zu schnell kaufen. Auch mit „Token als Gebühr“ oder „Flash Loan“ hängt das tatsächliche Risiko an Slippage und Einzelbetrag.
* Pro Wallet-Transaktion fallen 0,001 SOL Servicegebühr an, für Mitglieder 0,0001 SOL; dazu Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage.
* Während des Laufs muss die Seite offen bleiben. Jede Transaktion geht echt on-chain.
* Formular und Hilfe der aktuellen Seite enthalten keinen Text zu Token2022, Ultra, GMGN, RPC oder intelligenter Slippage. Die Schlussformel älterer Tutorials („vor allem die PUMP-Innenpool-Token“) übernimmt diese Anleitung nicht, weil sie auf der aktuellen Seite nicht steht.

## FAQ

### F: Worin unterscheidet sich „Anti-Sandwich-Volumen“ von „Volumen-Generierung“?

**A:** „Volumen-Generierung“ ordert nach Kauf- und Verkaufswahrscheinlichkeit und nutzt Kaufbetragsbereich, Verkaufsanteil und eine Mindestmenge zu verkaufender Token. „Anti-Sandwich-Volumen“ hat dieselben Betragsoptionen wie „Pump“ und bietet zusätzlich „Token als Gebühr“ und „Flash Loan“. Beide Modi liegen auf derselben Seite für Marktkapitalisierung.

### F: Geht Anti-Sandwich-Volumen nur über den Jup-Einstieg?

**A:** Nein. Auch der Raydium-Einstieg bietet „Anti-Sandwich-Volumen“. Der Seitentext behauptete früher, der Modus erscheine nur im Aggregator-Einstieg, aktuell ist er aber in beiden Einstiegen sichtbar.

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
