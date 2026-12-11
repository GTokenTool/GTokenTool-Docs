---
description: Token-2022 mit Transfergebühr anlegen, ohne Code – Satz, Obergrenze und Abhebungsadresse frei wählbar.
---

# Token-2022 mit Transfergebühr erstellen

Token-2022 ist die nächste Generation des Solana-Token-Standards. Anders als ein normaler SPL-Token kann er auf Contract-Ebene eine „Transfergebühr“ tragen: Bei jeder Übertragung wird automatisch ein Teil nach deinem Satz einbehalten und später von der Abhebungsadresse abgehoben – nutzbar für Dividenden, Rückkäufe oder Marketing. GTokenTool macht daraus ein Formular, Code schreibst du keinen.

Brauchst du nur einen gewöhnlichen Token ohne Gebühr, nimm [Token auf Solana in einem Klick erstellen](token-creation.md); wie du die Gebühren abhebst, steht unter [Token-2022-Gebühren abheben](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).

## Videotutorial

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## Vorbereitung

1. Ein Rechner oder Handy.
2. Ein Solana-Wallet ([Phantom-Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Die Servicegebühr der Plattform beträgt 0,05 SOL. Mit Kontenmiete, Netzwerkgebühr und Kleinigkeiten obendrauf brauchst du im Wallet mehr als 0,05 SOL, meist rund 0,07 SOL. Maßgeblich ist, was die Seite vor dem Absenden anzeigt.
4. VPN oder Beschleuniger bereithalten, damit die Verbindung stabil bleibt.

## Schritte

### 1. Phantom-Wallet verbinden

Öffne die Token-Erstellungsseite: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klicke auf „Wallet verbinden“, bestätige die Verbindung im Wallet und wähle als Netzwerk **Main** (Mainnet). Der Screenshot zeigt das Testnet – für echte Token bitte **Main** wählen.

<figure><img src="../../.gitbook/assets/en-soltokb-create-picker.png" alt=""><figcaption><p>Wallet auswählen und mit dem Mainnet verbinden</p></figcaption></figure>

### 2. Modus wählen, Token-Daten und Gebühren eintragen

Wähle unter „Token-Modus“ zuerst „Gebührentoken“ und fülle dann die Basisdaten aus:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-details.png" alt=""><figcaption><p>Token-Daten eintragen</p></figcaption></figure>

**Token-Name**: der vollständige Name (z. B. GTOKENTOOL); Englisch, Chinesisch oder gemischt, maximal 32 Zeichen.

**Symbol**: das Kürzel (z. B. GTOKEN); Englisch, Chinesisch oder gemischt, maximal 10 Zeichen.

**Dezimalstellen**: die Nachkommastellen, Standard 9. Sie begrenzen das maximale Gesamtangebot.

**Gesamtangebot**: die gesamte Ausgabemenge. Bei 9 Dezimalstellen höchstens 10 Milliarden, bei 8 höchstens 100 Milliarden, und so weiter.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Referenzwerte für die Parameter</p></figcaption></figure>

**Beschreibung (optional)**: eine kurze Vorstellung des Tokens.

**Logo**: das Token-Bild, das im Wallet und anderswo erscheint; die Datei darf höchstens 2 MB groß sein.

Danach die Gebühreneinstellungen:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-rate.png" alt=""><figcaption><p>Transfergebühr einstellen</p></figcaption></figure>

**Transfergebühr**: der Anteil, der bei jeder Transaktion oder Übertragung einbehalten wird, in Prozent.

**Maximale Gebühr**: die Obergrenze je Übertragung oder Transaktion. Bleibt das Feld leer, gilt das Gesamtangebot als Obergrenze.

**Owner-Adresse**: die Adresse mit allen Rechten am Token; vorbelegt ist das verbundene Wallet.

**Abhebungs-Wallet**: die Adresse, die die einbehaltenen Gebühren abheben darf; vorbelegt ist das verbundene Wallet.

### 3. Kontaktdaten hinzufügen (optional)

Wenn du Social Links des Projekts zeigen willst, schalte „`Kontaktdaten hinzufügen`“ ein und fülle die gewünschten Felder aus.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Kontaktdaten hinzufügen</p></figcaption></figure>

**Website**: Link zur Projektseite.

**Telegram**: Telegram-Link.

**Twitter**: Twitter-(X-)Link.

**Discord**: Discord-Link.

### 4. Erweiterte Einstellungen (optional)

{% hint style="warning" %}
Wenn dir die folgenden Funktionen nichts sagen, lass sie auf den Standardwerten und ändere nichts.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltokb-fee-advanced.png" alt=""><figcaption><p>Erweiterte Einstellungen</p></figcaption></figure>

**Rechte-Delegation**: überträgt die Token-Rechte an eine andere Adresse, die dann beliebig viele Token verbrennen oder übertragen kann.

**Zinssatz % (0,00 - 100)**: gibt dem Token einen Zins, ähnlich einer Anleihe – Halter erhalten während der Haltedauer Zinsen. Vorher muss die Transfergebühr gesetzt sein.

**Nicht übertragbar (Soulbound-Token)**: standardmäßig aus. Danach lässt sich der Token nicht an andere Adressen übertragen; üblich für Projekte wie Achievement-Nachweise.

### 5. Erweiterte Optionen: Vanity-Contract und Berechtigungen (optional)

**Vanity-Contract**: Wenn dir das Aussehen der Contract-Adresse wichtig ist, generiere zuerst mit der Vanity-Funktion eine Adresse und erstelle den Token damit.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Vanity-Contract generieren</p></figcaption></figure>

**Berechtigungen**: Hier entscheidest du, ob du beim Erstellen auf folgende Rechte verzichtest:

* **Update-Recht aufgeben**: Danach lassen sich die Metadaten (Name, Symbol, Logo) nicht mehr ändern.
* **Freeze-Recht aufgeben**: Danach kannst du Token in Holder-Wallets nicht mehr einfrieren.
* **Mint-Recht aufgeben**: Danach können keine neuen Token mehr geprägt werden, das Gesamtangebot ist fix. Der Verzicht wirkt auf Investoren meist beruhigend.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Berechtigungen einstellen</p></figcaption></figure>

### 6. Auf „Bestätigen“ klicken und den Token erstellen

Prüfe alle Angaben und klicke auf „Bestätigen“. Das Wallet fragt die Transaktion ab; bestätige dort mit `Confirm` und bezahle die Gebühr – damit ist der Token angelegt.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Bestätigung im Wallet</p></figcaption></figure>

### 7. Token ansehen

Nach dem Erstellen erscheint ein Fenster mit Token-Adresse und Transaktionshash – kopiere beides und bewahre es auf.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Contract-Adresse und Hash</p></figcaption></figure>

Die Adresse kannst du außerdem im Solana-Explorer [https://solscan.io](https://solscan.io) suchen und dort die Token-Daten ansehen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Token-Daten im Block-Explorer</p></figcaption></figure>

## Ergebnis und Hinweise

* Erscheint die Token-Adresse im Fenster und findest du den Token auf Solscan, ist er angelegt.
* Einbehaltene Transfergebühren landen nicht automatisch bei dir; die Abhebungsadresse muss sie abheben. Wie das geht, steht unter [Token-2022-Gebühren abheben](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).
* Aufgegebene Update-, Freeze- und Mint-Rechte lassen sich nicht wiederherstellen – überlege dir das vor dem Erstellen.
* Bei Fragen komm in die offizielle Telegram-Gruppe: [https://t.me/gtokentool](https://t.me/gtokentool)

## FAQ

### F: Muss der Contract für einen Solana-Token Open Source sein?

**A:** Nein. Ein Token auf Solana ist ein Konto, das von dem offiziellen, bereits veröffentlichten Programm angelegt wird – alle SPL-Token nutzen dasselbe Programm.

### F: Warum zeigt das Wallet nach dem Erstellen einen unbekannten Token oder kein Logo?

**A:** Phantom aktualisiert Token-Infos mit Verzögerung; Logo und Name erscheinen erst nach einer Weile. Suche die Token-Adresse solange im Solana-Explorer.

### F: Kostet der Logo-Upload etwas?

**A:** Nein. Die Plattform speichert auf IPFS, der Upload ist kostenlos.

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
