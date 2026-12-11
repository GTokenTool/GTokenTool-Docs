---
description: "Mit importierten Wallets laufend kleine Kaufaufträge auf einen pump.fun-Token setzen und Betragsspanne, Reihenfolge und Abstand selbst steuern."
---

# Pump: Mikro-Trading

„Mikro-Trading“ setzt mit importierten Wallets wiederholt kleine Kaufaufträge auf den gewählten Token. Du legst die Spanne pro Kauf, das Intervall, die Reihenfolge der Wallets und optional eine Rundenbegrenzung fest. Ob der Token auf der Pump-Startseite erscheint, entscheiden die Plattformregeln – das Tool kann keine Sichtbarkeit garantieren. Lass die Seite während des Betriebs geöffnet.

## Videotutorial

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)), Netzwerk **Solana Mainnet**.
2. Die Adresse eines Tokens, der auf der gewählten Handelsplattform noch handelbar ist (Standardplattform ist **Pump**; im Dropdown stehen auch Raydium, PumpSwap, BonkFun und weitere).
3. Die importierten Wallets für das Mikro-Trading; jedes Wallet bringt Kaufbetrag und Netzwerkgebühren selbst mit und zahlt die Servicegebühr pro Auftrag.
4. **Gebühren (maßgeblich ist die aktuelle Anzeige auf der Seite)**: **0,001 SOL pro Auftrag**, zusammen mit dem jeweiligen Kauf abgezogen und vom ausführenden Wallet gezahlt.

## Schritte

### 1. Seite „Mikro-Trading“ öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

Der Seitentitel lautet „Mikro-Trading“. Klicke auf **Connect**, um die Wallet zu verbinden.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Ganze Seite „Mikro-Trading“ ohne verbundene Wallet"><figcaption><p>Ganze Seite ohne Verbindung: Trading-Token, Wallet-Liste, Einstellungen und leeres Ausführungsprotokoll</p></figcaption></figure>

### 2. Token und Handelsplattform wählen

Trage unter „01 Trading-Token“ gemäß „Token-Adresse auswählen oder eingeben“ den Token ein und prüfe die Handelsplattform (im Screenshot **Pump**). Das Dropdown enthält unter anderem Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora und Orca. Hat der Token die Bonding-Curve bereits verlassen, kommt die Seite eventuell nicht weiter – dann musst du die tatsächliche Plattform wählen.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="Leeres Token-Feld und Plattformauswahl"><figcaption><p>Adresse des Trading-Tokens eintragen und Handelsplattform prüfen (Beispiel: Pump)</p></figcaption></figure>

### 3. Trading-Wallets importieren

Klicke unter „02 Wallet-Liste“ auf „Wallet importieren“. Der Leerzustand meldet: Noch keine Wallets importiert, zum Hinzufügen auf „Wallet importieren“ klicken. Die Tabelle enthält die Spalten #, Adresse, SOL-Guthaben, Anzahl der Käufe und Aktion. Die Summen zeigen Anzahl der Adressen, SOL-Guthaben und GTOKENTOOL-Guthaben.

{% hint style="warning" %}
Klebe private Schlüssel nie in Chats. Nach dem Import kannst du die Guthaben mit Aktualisieren prüfen; liegt ein Guthaben unter dem Betrag eines Kaufs plus Puffer, wird das Wallet eventuell übersprungen.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Leerzustand der Wallet-Liste im Mikro-Trading"><figcaption><p>Wallets für das Mikro-Trading importieren; ohne Import bleibt die Liste leer</p></figcaption></figure>

### 4. Parameter festlegen

Konfiguriere unter „03 Einstellungen“ (Aufgabe noch nicht gestartet):

* **Kaufbetrag pro Auftrag**: als Spanne möglich (Standardbeispiel auf der Seite etwa 0,01–0,02); gleiche Werte ergeben einen festen Betrag. „Zufällig“ lässt sich umschalten.
* **Intervall (Sekunden)**
* **Reihenfolge der Wallets**: „Der Reihe nach“ oder „Zufällig“
* **Gas (Miner-Gebühr)**: „Standard“ oder „Schnell“ usw.
* **Anzahl der Runden**: aus bedeutet Dauerbetrieb bis zum manuellen Stopp; an erlaubt eine feste Rundenzahl mit automatischem Ende

Ohne Verbindung zeigt der Button **Connect**; nach dem Verbinden und Anhaken der Wallets startest du über den Button auf der Seite. Die Gebühr wird mit **0,001 SOL pro Auftrag** angezeigt. Willst du Parameter ändern, stoppe zuerst und starte dann neu.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="Einstellungen und Gebühr"><figcaption><p>Kaufbetrag pro Auftrag, Intervall, Reihenfolge der Wallets, Gas und Rundenzahl einstellen; Gebühr 0,001 SOL pro Auftrag</p></figcaption></figure>

### 5. Ausführungsprotokoll prüfen

Das „Ausführungsprotokoll“ ist im Ruhezustand 0. Der Leerzustand meldet: Jede Ausführung erscheint hier mit Wallet, Zeitpunkt und Transaktionshash. Dieses Tutorial zeigt nur das leere Protokoll und keine echten Hashes.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Leeres Ausführungsprotokoll"><figcaption><p>Vor dem Start ist das Ausführungsprotokoll leer; danach erscheinen pro Auftrag Zeitpunkt, Wallet und Hash</p></figcaption></figure>

## Ergebnis und Hinweise

* Jeder Auftrag ist ein echter On-Chain-Trade; Schließen oder Neuladen der Seite unterbricht die Schleife.
* Laut Seite haben erst Aufträge ab etwa 0,01 SOL bessere Chancen auf die Pump-Startseite – garantiert ist das nie.
* Ein fehlgeschlagener Auftrag betrifft in der Regel nur diesen; die Schleife läuft nach dem Intervall weiter. Wallets mit zu wenig Guthaben werden eventuell übersprungen.
* Die Wallets finanzierst du selbst; On-Chain-Analysen können sie trotzdem als Gruppe einordnen.

## FAQ

### F: Garantiert Mikro-Trading einen Platz auf der Pump-Startseite?

**A:** Nein. Über die Sortierung entscheidet Pump. Wiederholte kleine Käufe erhöhen nur die öffentlich sichtbare Handelsaktivität, sie sind keine Ergebnisgarantie.

### F: Was kostet ein Auftrag wirklich?

**A:** 0,001 SOL Servicegebühr pro Auftrag plus Netzwerk- und Prioritätsgebühr; das eingesetzte SOL wird zu Token im jeweiligen Wallet. Wirklich weg sind nur Gebühren und Slippage.

### F: Was passiert bei zu wenig Guthaben im Wallet?

**A:** Laut Leitfaden auf der Seite wird ein Wallet übersprungen, dessen Guthaben unter Kaufbetrag plus Puffer liegt, und es geht mit dem nächsten weiter; die Runde bricht dadurch nicht ab.

### F: Werden private Schlüssel hochgeladen?

**A:** Laut Seite werden importierte Wallets lokal im Browser entschlüsselt und signiert; nur die signierten Transaktionen gehen on-chain. Sichere die Schlüssel selbst und gib sie niemals weiter.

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
