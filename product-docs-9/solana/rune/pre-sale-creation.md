# Presale auf Solana erstellen

## Kurzüberblick

* **Was das Tool macht**: Es ist der Baustein für faire Token-Launches und Presales auf Solana. Du legst die Verkaufsregeln fest, die Ausgabe läuft danach automatisch.
* **Wie die Parameter zusammenspielen**:
  * **Preis**: „Preis pro Anteil (SOL)“ und „Menge pro Anteil (Token)“ festlegen.
  * **Gesamtmenge**: „Anzahl der Anteile“ eintragen; das Guthaben im Wallet muss mindestens Anzahl × Menge pro Anteil abdecken.
  * **Kauflimit**: „Limit pro Adresse“ in Anteilen, damit nicht ein einzelner Großabnehmer alles abräumt.
  * **Modus**: ein Schalter. **An** = Sofort-Modus, die Token kommen mit der Zahlung; **Aus** = Presale-Modus, die Ausgabe erfolgt manuell bzw. später.
* **Was du vorher brauchst**: die Token-Adresse, genug Token im Wallet für die Verteilung und SOL für das Gas.

## Videotutorial

{% embed url="https://youtu.be/yozU3RQlW3I" %}

## Schritte

### 1. Wallet verbinden

Öffne den Presale-Ersteller: [https://sol.gtokentool.com/zh-CN/presale](https://sol.gtokentool.com/zh-CN/presale)

Klicke auf der Runes-Seite oben rechts auf `Connect`, verbinde dein Wallet und wähle als Netzwerk **Main**. Für die Demo hier reicht Testnet.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-04-35.png" alt=""><figcaption><p>Wallet verbinden und Netzwerk wählen</p></figcaption></figure>

### 2. Parameter eintragen

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-10-27.png" alt=""><figcaption><p>Parameter eintragen</p></figcaption></figure>

**Name:** der Titel der Aktion, die du aufsetzt.

**Token-Adresse:** die Adresse des Tokens, für den du den Presale erstellst. Token mit Transfergebühr werden nicht unterstützt.

**Preis pro Anteil (SOL):** Preis je Anteil; Vielfache davon sind möglich.

**Menge pro Anteil:** wie viele Token ein Anteil enthält.

**Anzahl der Anteile:** Gesamtzahl der Anteile. Im Wallet müssen genug Token für Anzahl × Menge pro Anteil liegen, sonst schlägt die Erstellung fehl – das Risiko liegt bei dir.

**Kauflimit pro Adresse:** wie viele Anteile eine einzelne Adresse höchstens kaufen darf.

**Token sofort erhalten:** Schalter an heißt Runes (Ausgabe direkt bei Zahlung), Schalter aus heißt Presale.

### 3. Auf „Bestätigen“ klicken und den Presale anlegen

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-13-17.png" alt=""><figcaption><p>Erste Bestätigung im Wallet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-14-53.png" alt=""><figcaption><p>Zweite Bestätigung im Wallet</p></figcaption></figure>

Nach dem Anlegen erscheint die Meldung „Erstellt“. Den Stand des Presales siehst du anschließend unter „`Runes verwalten`“.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-15-08.png" alt=""><figcaption><p>Meldung: erfolgreich erstellt</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-16-41.png" alt=""><figcaption><p>Liste der Runes</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-17-20.png" alt=""><figcaption><p>Runes im Detail</p></figcaption></figure>

## FAQ

### F: Wo finde ich meine bereits erstellten Runes?

**A:** Unter [Runes verwalten](https://sol.gtokentool.com/zh-CN/presale/managementPresale). Achte darauf, dass du das passende Wallet verbunden hast.

### F: Kann ich Name oder Angebot nach dem Anlegen noch ändern?

**A:** Nein. Was on-chain steht, bleibt unverändert.

### F: Was kostet das Anlegen?

**A:** Rund 0,5 SOL für die Solana-Transaktion; von jedem verkauften Anteil werden 2 % des Erlöses einbehalten.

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
