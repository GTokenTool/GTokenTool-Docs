---
description: Auf der Seite für Marktkapitalisierung Token-Paar und DEX wählen, Wallets importieren und dann Pump, Dump, Volumen oder Anti-Sandwich-Volumen im Batch ausführen.
---

# Market-Cap-Bot

Mit dem Market-Cap-Management legst du Handelsaufträge vorab fest und lässt sie auf dem gewählten DEX im Batch ausführen. Die Tutorials zu Anti-Sandwich-Volumen und Multithread-Dump sowie der Raydium-Einstieg öffnen alle dieselbe Seite „Market-Cap-Management“ – nur der Standard-DEX oder der behandelte Modus unterscheidet sich.

Diese Anleitung startet über den Einstieg „Market Cap“, dort ist PumpFun AMM der Standard-DEX; als vollständiges Beispiel dient „Pump“. Hinweise zu Anti-Sandwich-Volumen, Dump mit Multithreading und zum Raydium-Einstieg stehen in den Links am Ende.

## Videotutorial

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Vorbereitung

1. Ein Rechner oder Handy mit Solana-Wallet ([Phantom-Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Die Adresse des Ziel-Tokens. Das Basis-Token (Wert-Token) ist beim Öffnen SOL.
3. Die Wallets, die handeln sollen. Füge sie über „Wallet importieren“ in der „Wallet-Liste“ hinzu. Gib deinen privaten Schlüssel niemandem weiter und zeige ihn nicht in Chats oder Screenshots.
4. Die importierten Wallets brauchen eigenes SOL für Servicegebühr, Netzwerkgebühr und Gas-Prioritätsgebühr; zum Kaufen zusätzlich genug Basis-Token.
5. Gebühren: 0,001 SOL Servicegebühr pro Wallet-Transaktion, für Mitglieder 0,0001 SOL; dazu pro Transaktion Solana-Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage. Das verbundene Wallet dient der Prüfung des Mitgliedsstatus und der Bestandsanzeige, signiert wird von den importierten Wallets.
6. Während des Laufs muss die Seite offen bleiben. Nach dem Schließen des Tabs bestellt kein Server weiter.

## Schritte

### 1. Seite öffnen und Netzwerk prüfen

Öffne die Seite: [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

Links steht „Market Cap“, rechts „dieses Modul · Market-Cap-Management“. Der Seitentitel lautet „Market-Cap-Management“, Standard-DEX ist PumpFun AMM. Die alte Adresse `https://sol.gtokentool.com/zh-CN/market/marketManagement` leitet hierher um.

Klicke oben rechts auf **Connect** und prüfe Netzwerk **Solana Mainnet** und Sprache Deutsch. Die Screenshots hier zeigen den leeren Zustand ohne verbundenes Wallet.

Oben auf der Seite gibt es die Tabs „Market-Cap-Management“ und „Laufhistorie“ sowie „Vollbild“. Darunter folgen „Datenbericht“ (mit dem Hinweis „Die Daten aktualisieren sich alle 40 Sekunden automatisch“) und „Bestand prüfen“.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Seite Market-Cap-Management, links Market Cap, Standard-DEX PumpFun AMM"><figcaption><p>Über „Market Cap“ ins Market-Cap-Management, Wallet verbinden und Netzwerk Solana Mainnet prüfen</p></figcaption></figure>

### 2. Token-Paar und DEX wählen

Klicke im „Token-Paar“ (01) auf „Ziel-Token wählen“ und trage den Ziel-Token ein. „Basis-Token (Wert-Token)“ ist standardmäßig SOL (im Screenshot als So11...1112). Ein Klick öffnet das Fenster „Basis-Token wählen“ mit der Liste: SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Token-Paar: Ziel-Token wählen, Basis-Token SOL, DEX PumpFun AMM"><figcaption><p>Ziel- und Basis-Token wählen. Beim Einstieg „Market Cap“ ist PumpFun AMM der Standard-DEX</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Fenster Basis-Token wählen"><figcaption><p>Basis-Token wählen: SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

Die „DEX-Auswahl“ steht beim Einstieg „Market Cap“ auf PumpFun AMM. Das Dropdown hat 11 Einträge, in dieser Reihenfolge: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe. Es gibt dort weder Letsbonk noch LetsBonk noch Optionen namens Raydium Auto, RaydiumV2 oder RaydiumV3, und auf der Seite existiert kein eigenes Bedienelement „Pool-Typ“.

Der Seitentext erwähnt, Raydium Auto wähle automatisch unter AMM v4 / CPMM / CLMM – das steht nur im Text, im Dropdown gibt es keinen Eintrag „Raydium Auto“. In den FAQ heißt es: Laufen mehrere Token in einem Durchgang, müssen sie denselben Pool-Typ nutzen.

Unter dem Token-Paar warnt „Vor der Nutzung lesen“: Slippage beim Kauf nicht zu hoch und nicht zu schnell kaufen, sonst drohen Sandwich-Angriffe; gibt es mehrere Pools, den passenden DEX wählen. Für Verluste durch falsche Einstellungen oder Pool-Wahl haftet die Plattform nicht. Maßgeblich sind die Hinweise auf der Seite.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Erste Hälfte des DEX-Dropdowns"><figcaption><p>Erste Hälfte der DEX-Auswahl: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="Zweite Hälfte des DEX-Dropdowns"><figcaption><p>Zweite Hälfte der DEX-Auswahl: PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Wallets importieren

In der „Wallet-Liste“ (06) findest du „Wallet importieren“, „Wallets aktualisieren“, „Alle löschen“, „Alles verkaufen“ sowie „Überweisen“ und „Zusammenführen“. Die Spalten sind: #, Adresse, SOL-Bestand, Aktion, Kauf, Verkauf. Im leeren Zustand steht: noch keine Wallets importiert, „Wallet importieren“ klicken. Unten stehen die Zahlen der importierten und der angehakten Wallets.

„Alles verkaufen“ verkauft den Ziel-Token aus den gewählten Wallets. Hier wird nur der Zweck erklärt, „Alles verkaufen“ wurde nicht ausgelöst. Klicke vor jeder Nutzung auf „Wallets aktualisieren“, um die aktuellen Bestände zu sehen. Klebe private Schlüssel nicht in Tutorials oder Chats.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Wallet-Liste im leeren Zustand"><figcaption><p>„Wallet importieren“ klicken. Ohne Import ist die Liste leer</p></figcaption></figure>

### 4. Erst die vier Modi ansehen, dann „Pump“ als Beispiel einstellen

„Modus“ (02) hat vier Optionen: Pump, Dump, Volumen-Generierung, Anti-Sandwich-Volumen. Der Raydium-Einstieg bietet dieselben vier Modi.

* **Pump:** Der Betrag ist standardmäßig „Fest“ 0,01 SOL, alternativ „Alles“, „Zufällig“ oder „Zufälliger Prozentsatz“. Das Ausführungsintervall (Sekunden) liegt standardmäßig bei 0 bis 1, die Slippage (%) bei 10, GAS steht auf „Standard“ mit 500000 (nicht auf „Schnell“). Die erweiterten Einstellungen sind aus: Multithreading, mehrere Token gleichzeitig, Kaufobergrenze, Runden, sofortiger Wiederverkauf. Ein Feld „Zielpreis“ gibt es nicht.
* **Dump:** Der Betrag ist standardmäßig „Fest“ 1000 (im Screenshot ohne SOL-Suffix). Intervall, Slippage und GAS sind wie bei Pump. Ausgeschaltet sind: Multithreading, mehrere Token gleichzeitig, Runden. Die Details stehen unter [Schneller Multithread-Dump](market-cap-multi-threaded-rapid-market-dumping.md).
* **Volumen-Generierung:** Kaufwahrscheinlichkeit (%) standardmäßig 50, Verkaufswahrscheinlichkeit (%) 50, Kaufbetrag (SOL) 0,01 bis 0,02, Verkaufsanteil (%) 40 bis 60, Mindestmenge zu verkaufender Token () 1. Ausführungsparameter wie oben. Ausgeschaltet sind: Multithreading, mehrere Token gleichzeitig, Runden.
* **Anti-Sandwich-Volumen:** Betragsoptionen wie bei Pump, standardmäßig „Fest“ 0,01 SOL. Ausgeschaltet sind: Multithreading, mehrere Token gleichzeitig, Token als Gebühr, Flash Loan, Runden. Details unter [Anti-Sandwich-Volumen](pump.fun-market-cap-anti-pinch-brush-amount.md).

Der Text zu den erweiterten Einstellungen lautet: „Alle optionalen Funktionen sind hier gesammelt, standardmäßig eingeklappt – nicht anfassen, wenn du sie nicht brauchst.“

Diese Anleitung nutzt „Pump“ als Beispiel: Modus auf „Pump“ prüfen, Betrag, Intervall, Slippage und GAS kontrollieren und dann bei Bedarf die erweiterten Einstellungen öffnen.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Standardbetrag, Ausführungsparameter und erweiterte Einstellungen im Modus Pump"><figcaption><p>„Pump“ als Beispiel: standardmäßig fest 0,01 SOL, Intervall 0 bis 1 Sekunde, Slippage 10 %, GAS standardmäßig 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Standardparameter im Modus Dump"><figcaption><p>Modus Dump im Überblick. Vollständige Schritte im Tutorial Schneller Multithread-Dump</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="Standardparameter der Volumen-Generierung"><figcaption><p>Volumen-Generierung im Überblick: Kauf- und Verkaufswahrscheinlichkeit, Kaufbetragsbereich, Verkaufsanteil</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Standardparameter von Anti-Sandwich-Volumen"><figcaption><p>Anti-Sandwich-Volumen im Überblick. Vollständige Schritte im Tutorial Anti-Sandwich-Volumen</p></figcaption></figure>

### 5. Auf „Start“ klicken und das Laufprotokoll ansehen

Im „Laufprotokoll“ (07) gibt es „Start“ und „Stop“. Ohne gewählten Token zeigt „Aktueller Preis“ unter Umständen $ NaN. Zusätzlich gibt es „Log leeren“ und „Liquiditätspool abfragen“ (hier nur genannt, nicht ausgelöst). Rechts steht „Gebühr: 0,001 SOL“.

Nach „Start“ lässt du die Seite offen, zum Beenden klickst du auf „Stop“. Ergebnisse erscheinen im Protokoll. Screenshots von Ergebnissen gibt es hier nicht.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Laufprotokoll: Start, Stop, Gebühr 0,001 SOL"><figcaption><p>„Start“ klicken. Gebühr 0,001 SOL. Ohne gewählten Token kann der aktuelle Preis als $ NaN erscheinen</p></figcaption></figure>

## Ergebnis und Hinweise

* Der Einstieg „Market Cap“, der Raydium-Einstieg sowie die Tutorials zu Anti-Sandwich-Volumen und Dump nutzen dieselbe Seite „Market-Cap-Management“.
* Pro Wallet-Transaktion fallen 0,001 SOL Servicegebühr an, für Mitglieder 0,0001 SOL; dazu Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage.
* Slippage beim Kauf nicht zu hoch und nicht zu schnell kaufen, sonst drohen Sandwich-Angriffe. Hat der Token mehrere Pools, wähle den passenden DEX.
* Während des Laufs muss die Seite offen bleiben. Nach dem Schließen des Tabs bestellt kein Server weiter.
* Jede Transaktion geht echt on-chain von deinen importierten Wallets aus und hinterlässt einen öffentlichen Eintrag.
* Formular und Hilfe der aktuellen Seite enthalten keinen Text zu Token2022, Ultra, GMGN, RPC oder intelligenter Slippage; diese Anleitung übernimmt solche Aussagen aus älteren Tutorials nicht.

## FAQ

### F: Muss ich ein Wallet verbinden? Reicht der Import privater Schlüssel?

**A:** Das verbundene Wallet prüft den Mitgliedsstatus und zeigt Bestände; signiert wird von den importierten Wallets. Diese brauchen eigenes SOL für Netzwerk- und Prioritätsgebühr, zum Kaufen auch Basis-Token. Gib deinen privaten Schlüssel niemandem weiter.

### F: Was kostet ein Durchlauf ungefähr?

**A:** 0,001 SOL Servicegebühr pro Wallet-Transaktion, für Mitglieder 0,0001 SOL, dazu Netzwerkgebühr, Prioritätsgebühr, Gebühren der Handelsplätze und Slippage. Maßgeblich sind „Gebühr: 0,001 SOL“ auf der Seite und die Hinweise unter „Kosten und Absenden“.

### F: Warum fehlt „Raydium Auto“ im Dropdown?

**A:** Der Seitentext erwähnt, Raydium Auto wähle automatisch unter AMM v4 / CPMM / CLMM – im Dropdown „DEX-Auswahl“ gibt es diesen Eintrag aber nicht. Wähle nach den Menülabels, etwa Raydium AMM, Raydium CPMM oder Raydium CLMM.

### F: Was passiert beim Aktualisieren oder Schließen der Seite?

**A:** Die Schleife läuft in der Seite. Verlässt du sie, stoppt sie. Parameter und Laufhistorie können lokal bleiben, aber nach dem Schließen des Tabs bestellt kein Server weiter. Lass den Tab während des gesamten Laufs offen.

### F: Werden diese Transaktionen öffentlich on-chain sichtbar?

**A:** Ja. Jede ist ein echter On-Chain-Swap mit echten Gebühren und einem öffentlichen Eintrag.

### F: Wie nutze ich Anti-Sandwich-Volumen, Dump, Bonk und den Raydium-Einstieg?

**A:** Alles liegt auf derselben Seite „Market-Cap-Management“. Siehe [Anti-Sandwich-Volumen](pump.fun-market-cap-anti-pinch-brush-amount.md), [Schneller Multithread-Dump](market-cap-multi-threaded-rapid-market-dumping.md) und [Raydium Market-Cap-Bot](raydium-volume-bot.md). Bonk ist eine Option in der „DEX-Auswahl“, keine eigene Seite.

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
