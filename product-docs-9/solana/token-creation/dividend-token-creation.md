---
description: "Dividenden-Token auf Token-2022-Basis: Transfergebühr einziehen und anteilig an die Holder ausschütten."
hidden: true
---

# Holder-Dividenden-Token erstellen

Der Dividenden-Token baut auf Token-2022 auf: Beim Erstellen legst du eine Transfergebühr fest, und die bei jeder Übertragung einbehaltene Gebühr wird automatisch anteilig an die Holder verteilt – „Handel gleich Dividende“. Der ganze Ablauf läuft über eine Oberfläche, einen Smart Contract musst du nicht schreiben.

Willst du die Gebühr lieber selbst abheben, nimm [Token-2022 mit Transfergebühr erstellen](token-2022-creation.md).

## Videotutorial

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

## Vorbereitung

1. Ein Rechner oder Handy.
2. Ein Solana-Wallet, etwa Phantom ([Phantom-Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Die Servicegebühr der Plattform beträgt 0,05 SOL. Mit Kontenmiete, Netzwerkgebühr und Kleinigkeiten obendrauf brauchst du im Wallet mehr als 0,05 SOL. Maßgeblich ist, was die Seite vor dem Absenden anzeigt.
4. VPN oder Beschleuniger bereithalten, damit die Verbindung zum Solana-Mainnet stabil bleibt.

## Schritte

### 1. Phantom-Wallet verbinden

Öffne die Token-Erstellungsseite: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klicke auf „Wallet verbinden“, bestätige die Verbindung im Wallet und wähle als Netzwerk **Main** (Mainnet). Der Screenshot zeigt das Testnet – für echte Token bitte **Main** wählen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-20-20.png" alt=""><figcaption><p>Wallet verbinden und Netzwerk wählen</p></figcaption></figure>

### 2. Modus wählen, Token-Daten und Gebühren eintragen

Wähle unter „Token-Modus“ zuerst „Holder-Dividende“ und fülle dann die Basisdaten aus:

{% hint style="warning" %}
Nach der Auswahl von „Holder-Dividende“ weist die Seite darauf hin: Dieser Token funktioniert nur auf der Raydium-V3-Börse, andere DApps unterstützen ihn nicht. Bitte nur mit Bedacht einsetzen.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-13-14.png" alt=""><figcaption><p>Basisdaten des Tokens eintragen</p></figcaption></figure>

**Token-Name**: der vollständige Name (z. B. GTOKEN); Englisch, Chinesisch oder gemischt, maximal 32 Zeichen.

**Symbol**: das Kürzel (z. B. G); Englisch, Chinesisch oder gemischt, maximal 10 Zeichen.

**Dezimalstellen**: die Nachkommastellen, Standard 9. Sie begrenzen das maximale Gesamtangebot.

**Gesamtangebot**: die gesamte Ausgabemenge. Bei 9 Dezimalstellen höchstens 10 Milliarden, bei 8 höchstens 100 Milliarden, und so weiter.

**Beschreibung (optional)**: eine kurze Vorstellung des Tokens.

**Logo**: das Token-Bild, das im Wallet und anderswo erscheint; die Datei darf höchstens 2 MB groß sein.

Danach die Gebühreneinstellungen:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-18-30.png" alt=""><figcaption><p>Transfergebühr einstellen</p></figcaption></figure>

**Transfergebühr**: der Anteil, der bei jeder Transaktion oder Übertragung einbehalten wird, in Prozent.

**Maximale Gebühr**: die Obergrenze je Übertragung oder Transaktion.

**Rechte-Wallet**: die Adresse mit allen Rechten am Token; vorbelegt ist das verbundene Wallet.

### 3. Kontaktdaten hinzufügen (optional)

Wenn du Social Links des Projekts zeigen willst, schalte „`Kontaktdaten hinzufügen`“ ein und fülle die gewünschten Felder aus.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-23-45.png" alt=""><figcaption><p>Kontaktdaten hinzufügen</p></figcaption></figure>

**Website**: Link zur Projektseite.

**Telegram**: Telegram-Link.

**Twitter**: Twitter-(X-)Link.

**Discord**: Discord-Link.

### 4. Erweiterte Einstellungen (optional)

{% hint style="warning" %}
Wenn dir die folgenden Funktionen nichts sagen, lass sie auf den Standardwerten und ändere nichts.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-19-34.png" alt=""><figcaption><p>Erweiterte Einstellungen</p></figcaption></figure>

**Rechte-Delegation**: überträgt die Token-Rechte an eine andere Adresse, die dann beliebig viele Token verbrennen oder übertragen kann.

**Zinssatz % (0,00 - 100)**: gibt dem Token einen Zins, ähnlich einer Anleihe – Halter erhalten während der Haltedauer Zinsen. Vorher muss die Transfergebühr gesetzt sein.

**Nicht übertragbar (Soulbound-Token)**: standardmäßig aus. Danach lässt sich der Token nicht an andere Adressen übertragen; üblich für Projekte wie Achievement-Nachweise.

### 5. Erweiterte Optionen: Vanity-Contract und Berechtigungen (optional)

**Vanity-Contract**: Wenn dir das Aussehen der Contract-Adresse wichtig ist, generiere zuerst mit der Vanity-Funktion eine Adresse und erstelle den Token damit.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-24-43.png" alt=""><figcaption><p>Vanity-Contract generieren</p></figcaption></figure>

**Berechtigungen**: Hier entscheidest du, ob du beim Erstellen auf folgende Rechte verzichtest:

* **Update-Recht aufgeben**: Danach lassen sich die Metadaten (Name, Symbol, Logo) nicht mehr ändern.
* **Freeze-Recht aufgeben**: Danach kannst du Token in Holder-Wallets nicht mehr einfrieren.
* **Mint-Recht aufgeben**: Danach können keine neuen Token mehr geprägt werden, das Gesamtangebot ist fix. Der Verzicht wirkt auf Investoren meist beruhigend.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_10-49-34.png" alt=""><figcaption><p>Berechtigungen einstellen</p></figcaption></figure>

### 6. Auf „Confirm“ klicken und den Token erstellen

Prüfe alle Angaben und klicke auf `Confirm`. Das Wallet fragt die Transaktion ab; bestätige dort mit `Confirm` und bezahle die Gebühr – damit ist der Token angelegt.

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>Bestätigung im Wallet</p></figcaption></figure>

### 7. Token ansehen

Nach dem Erstellen erscheint zuerst ein Fenster mit dem „Abhebungs-Wallet“, danach die Token-Adresse.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>Privater Schlüssel des Abhebungs-Wallets</p></figcaption></figure>

{% hint style="danger" %}
Im Fenster „Abhebungs-Wallet“ steht der private Schlüssel des Abhebungs-Wallets – und zwar nur dieses eine Mal. Kopiere ihn, bewahre ihn sicher auf und gib ihn an niemanden weiter. Schließe das Fenster erst, wenn du ihn gesichert hast.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>Contract-Adresse des Tokens</p></figcaption></figure>

Anschließend findest du den Token unter „`Token verwalten`“ in der Liste der Dividenden-Token und kannst ihn dort weiter betreuen; alternativ gibst du die Token-Adresse oben in die Suche ein.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>Token-Liste</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>Suchergebnis zum Token</p></figcaption></figure>

Die Token-Adresse kannst du außerdem im Solana-Explorer [https://solscan.io](https://solscan.io) suchen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>Token-Daten im Block-Explorer</p></figcaption></figure>

## Ergebnis und Hinweise

* Erscheint die Token-Adresse im Fenster und findest du den Token in der Dividenden-Liste unter „Token verwalten“ oder auf Solscan, ist er angelegt.
* Der private Schlüssel des Abhebungs-Wallets wird nur einmal angezeigt – sichere ihn, bevor du das Fenster schließt.
* Der Dividenden-Token läuft nur auf der Raydium-V3-Börse, andere DApps unterstützen ihn nicht.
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
