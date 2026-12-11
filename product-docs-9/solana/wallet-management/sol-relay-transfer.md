---
description: "SOL über lokal erzeugte Zwischenadressen in mehreren Sprüngen senden; Servicegebühr 0,0001 SOL pro Zwischenadresse."
---

# SOL über Zwischenwallets senden

Das Tool **Weiterleitungstransfer** von GTokenTool (in der Seitenleiste unter **Batch-Tools**) schickt SOL über mehrere lokal erzeugte Zwischenadressen vom Zahler-Wallet in mehreren Sprüngen an die endgültige Empfangsadresse. Praktisch, wenn der direkte Zusammenhang der Übertragung weniger offensichtlich sein soll.

Die Servicegebühr beträgt **0,0001 SOL pro Zwischenadresse**. Dazu kommen eine Basis-Netzwerkgebühr von etwa **0,000005 SOL pro Sprung** und optional ein Jito-Bribe-Trinkgeld (Standard 0,0001, alternativ schnell 0,0003, sehr schnell 0,0008 oder frei). Der ankommende Betrag entspricht ungefähr: eingegebener Betrag − Servicegebühr × Zahl der Zwischenadressen − Basisgebühr pro Sprung − Jito-Trinkgeld pro Sprung.

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) oder der private Schlüssel des Zahler-Wallets.
2. Die endgültige Empfangsadresse (mehrfach prüfen; nicht aus unklaren „letzten Überweisungen“ kopieren).
3. Genug SOL im Zahler-Wallet: für den Betrag selbst, Servicegebühr, Netzwerkgebühren und Jito-Trinkgeld.
4. Netzwerk **Solana Mainnet** wählen. Demo-Screenshots sind eventuell nicht wirklich verbunden – wähle in der Praxis Mainnet.

## Schritte

### 1. Seite öffnen und Zahlungsquelle wählen

Öffne: [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

Für das Zahler-Wallet stehen „Wallet“ oder „Privater Schlüssel“ zur Wahl. Nach Verbinden oder Import klickst du auf „Aktualisieren“.

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Zahlungsquelle"><figcaption><p>Zahlungsquelle: Wallet oder privater Schlüssel; rechts der Übertragungsweg</p></figcaption></figure>

### 2. Betrag, Anzahl der Sprünge und Endadresse eintragen

* **Übertragungsbetrag**: zum Beispiel standardmäßig 0,1 SOL.
* **Endgültige Empfangs-Wallet**: die Zieladresse.
* **Anzahl der Überweisungen**: Schnellwahl 10 / 50 / 100 / 200 / 500 oder eigene Zahl (entspricht der Zahl der Zwischenadressen).

Darunter zeigt die Seite geschätzten GAS-Verlust, geschätzte Servicegebühr und geschätzten ankommenden Betrag. Achte darauf, dass genug ankommt (zu kleine Beträge können scheitern).

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Übertragungsparameter"><figcaption><p>Betrag, endgültige Empfangs-Wallet und Anzahl der Überweisungen</p></figcaption></figure>

### 3. Jito-Trinkgeld und Transaktions-Rollback festlegen (optional)

Für das Bribe-Trinkgeld stehen Standard 0,0001, schnell 0,0003, sehr schnell 0,0008 oder ein eigener Wert zur Wahl. „Transaktions-Rollback“ ist standardmäßig aus; aktiviert kostet ein Fehlschlag kein Gas, verlangt aber ein höheres Jito-Bundle-Trinkgeld (laut Seite praktisch ab etwa 0,0008 SOL). In der Regel besser ausgeschaltet lassen.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Erweiterte Einstellungen"><figcaption><p>Transaktions-Rollback und Bribe-Trinkgeld</p></figcaption></figure>

### 4. Zwischen-Wallets erzeugen und Seed-Phrase unbedingt sichern

Klicke auf „Zwischen-Wallets erzeugen“. Das Tool erzeugt den Zwischenweg **lokal**.

{% hint style="danger" %}
Lade die Seed-Phrase der Zwischen-Wallets sofort herunter bzw. sichere sie offline. Die Seed-Phrase entspricht dem privaten Schlüssel. Wer ohne Sicherung weitermacht, riskiert bei einer Unterbrechung, dass SOL auf Zwischenadressen festsitzen und kaum zurückzuholen sind. Alternativ setzt du mit „Schon eine Seed-Phrase? Aufgabe wiederherstellen“ nach einer Unterbrechung fort.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Zwischen-Wallets erzeugen"><figcaption><p>Zwischen-Wallets erzeugen; mit „Aufgabe wiederherstellen“ lässt sich eine unterbrochene Übertragung fortsetzen</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Unterbrochene Aufgabe wiederherstellen"><figcaption><p>Unterbrochene Aufgabe wiederherstellen: 12/24 Wörter einfügen</p></figcaption></figure>

### 5. Weg prüfen und Übertragung starten

Der Weg sieht so aus: Start → N Zwischenadressen → Ziel. Wenn die Seed-Phrase gesichert und die Empfangsadresse geprüft ist, starte die Übertragung und signiere in der Wallet. Gebührenzeile: **0,0001 SOL pro Adresse**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Übertragungsweg und Gebührenschätzung"><figcaption><p>Übertragungsweg und Gebührenschätzung</p></figcaption></figure>

{% hint style="info" %}
Dieses Tool läuft lokal. Bewahre die Seed-Phrase der Zwischen-Wallets offline auf; die Plattform verwahrt sie nicht für dich.
{% endhint %}

## Ergebnis und Hinweise

* Wenn die Zieladresse ungefähr den geschätzten Betrag erhält und der Weg auf [Solscan](https://solscan.io) nachvollziehbar ist, ist alles abgeschlossen.
* Die tatsächlichen Netzwerkgebühren können leicht schwanken.
* Geht die Seed-Phrase verloren und die Aufgabe bricht ab, lässt sich die Übertragung eventuell nicht fortsetzen und festsitzendes Guthaben nicht zurückholen.

## FAQ

### F: Worin unterscheidet sich das von einer normalen Überweisung?

**A:** Eine normale Überweisung geht direkt von A nach B; der Weiterleitungstransfer läuft über mehrere lokal erzeugte Zwischenadressen zum Ziel.

### F: Muss ich jede Zwischenadresse vorab mit SOL aufladen?

**A:** Nein. Das Tool führt den Weg selbst aus; das Guthaben des Zahler-Wallets muss alle Gebühren und den Betrag abdecken.

### F: Was tun, wenn es mittendrin scheitert?

**A:** Wenn die Seed-Phrase gesichert ist, setzt du mit „Schon eine Seed-Phrase? Aufgabe wiederherstellen“ fort. Ohne Sicherung ist das Risiko sehr hoch.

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
