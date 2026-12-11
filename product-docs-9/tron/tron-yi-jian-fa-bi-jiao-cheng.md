# Token auf Tron erstellen

Mit dem Tron-Token-Tool von GTokenTool bringst du auf TRON einen Standard-TRC-20- oder einen TRC-20-Token mit Transfersteuer heraus: Name, Kürzel, Dezimalstellen, Gesamtangebot und Admin-Adresse eintragen, mit der Wallet signieren und deployen – ganz ohne Code.

Die Deployment-Gebühr der Plattform liegt fest bei **500 TRX**. Die Energie, die du zum Erstellen brauchst, wird beim Klick auf „Erstellen“ automatisch zum Marktpreis gemietet – du musst also nichts vorher staken: Ein Standard-Token braucht rund **720.000** Energie, ein Token mit Steuer rund **950.000**. Die Seite zeigt die geschätzte Gesamtsumme zum aktuellen Kurs an.

## Videotutorial

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Vorbereitung

1. TronLink oder eine andere Browser-Wallet, die das TRON-Objekt bereitstellt.
2. Genug TRX in der Wallet: 500 TRX Plattformgebühr + Energiemiete + etwas Bandbreite; maßgeblich ist die Anzeige auf der Seite.
3. Name, Kürzel, Dezimalstellen und Gesamtangebot des Tokens. Die Dezimalstellen sind eine ganze Zahl von 0 bis 18, Standard ist 6.
4. Wähle im Netzwerk „Mainnet“. Zum Üben kannst du aufs Testnet wechseln – Token aus dem Testnet haben aber keinen Wert und laufen in einem völlig getrennten System.

## Schritte

### 1. Token-Seite öffnen und Wallet verbinden

Öffne die Seite: [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken)

Prüfe zuerst oben rechts, dass „Mainnet“ ausgewählt ist, und klicke dann auf „Wallet verbinden“; wähle im Wallet-Fenster TronLink und bestätige die Freigabe. Oben auf der Seite zeigt „Energie-Option“ Energie und Bandbreite der aktuellen Adresse. Fehlt Energie, musst du nichts vorher staken – beim Klick auf „Erstellen starten“ wird der fehlende Teil automatisch zum Marktpreis gemietet.

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Wallet verbinden"><figcaption><p>Oben rechts Netzwerk prüfen und Wallet verbinden</p></figcaption></figure>

### 2. Token-Typ wählen

Die Seite bietet zwei TRC-20-Verträge:

* **Standard-Token**: normales TRC-20 ohne Abzug bei Transfers; das Deployment braucht rund 720.000 Energie.
* **Token mit Steuer**: Bei jeder Überweisung werden eine Markt- und eine Burn-Gebühr abgezogen. Beide Sätze (je 0–100) legst du beim Deployment fest, danach sind sie unveränderlich; der Burn-Anteil geht an `0xdead`. Das Deployment braucht rund 950.000 Energie.

Wenn du nur einen normalen Token willst, nimm den Standard-Token.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Token-Typ wählen"><figcaption><p>Standard-Token oder Token mit Steuer wählen</p></figcaption></figure>

### 3. Token-Daten eintragen

* **Token-Name**: der vollständige Name, zum Beispiel `GToken`.
* **Kürzel**: das Symbol, das Wallet und Kursseiten anzeigen, zum Beispiel `GT`.
* **Dezimalstellen**: ganze Zahl von 0 bis 18, Standard 6.
* **Gesamtangebot**: wird beim Deployment einmalig komplett an die Admin-Adresse geprägt. Der Vertrag hat keine Mint-Funktion, das Angebot bleibt danach unverändert.
* **Admin-Adresse**: die Wallet-Adresse, die die Token halten soll, meist die verbundene Wallet. Sie wird als Owner im Vertrag eingetragen und hat nur zwei Rechte: Rechteübertragung (transferOwnership) und Verzicht (renounceOwnership). Es gibt keinen Schalter für Pause, Blacklist oder Steuersatz.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Token-Daten eintragen"><figcaption><p>Token-Daten eintragen</p></figcaption></figure>

### 4. Kosten prüfen und erstellen

Unten im Formular siehst du laufend die Kosten dieses Deployments:

* **Deployment-Gebühr**: pauschal 500 TRX, eingezogen vom Plattformvertrag.
* **Energiemiete**: Die benötigte Energie wird zum aktuellen Marktpreis automatisch gemietet – ab etwa 63 TRX beim Standard-Token, beim Token mit Steuer mehr; maßgeblich ist die Anzeige auf der Seite.
* **Bandbreite**: Halte zusätzlich etwas TRX für das Verbrennen von Bandbreite bereit.

Prüfe, dass die Summe unter „Voraussichtlich benötigt“ in deinem Wallet-Guthaben liegt, klicke auf „Erstellen starten“ und kontrolliere die Transaktion im TronLink-Fenster. Nach der Bestätigung on-chain zeigt die Seite die Vertragsadresse des neuen Tokens und den Quellcode, der für dieses Deployment verwendet wurde.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Kosten prüfen und erstellen"><figcaption><p>Kosten prüfen und auf „Erstellen starten“ klicken</p></figcaption></figure>

### 5. Optional: Vertrag offenlegen

Die Seite stellt den Solidity-Quellcode bereit, der beim Deployment verwendet wurde (Solidity v0.8.6, Optimizer aktiv, 200 Durchläufe, MIT-Lizenz). Wenn du diesen Code bei TronScan verifizierst, gilt der Vertrag als Open Source; die Schritte stehen in der Anleitung „Token offenlegen“.

{% hint style="info" %}
Die Energiemiete schwankt mit dem Markt. Orientiere dich vor dem Absenden an der Summe, die unter „Voraussichtlich benötigt“ angezeigt wird.
{% endhint %}

## Ergebnis und Hinweise

* Die Seite zeigt die Vertragsadresse und der Vertrag ist in [TronScan](https://tronscan.org) auffindbar – das Deployment war erfolgreich.
* Das Gesamtangebot wird beim Deployment einmalig geprägt; danach ist kein Nachprägen möglich.
* Markt- und Burn-Gebühr des Tokens mit Steuer werden beim Deployment fixiert und lassen sich später nicht ändern; der Burn-Anteil geht an `0xdead`.
* Der Owner hat nur Rechteübertragung und Verzicht – keinen Schalter für Pause, Blacklist oder Gebührenänderung.
* Testnet und Mainnet sind zwei getrennte Chains: Token aus dem Testnet erscheinen nicht im Mainnet.

## FAQ

### F: Muss ich vor dem Erstellen Energie staken?

**A:** Nein. Beim Klick auf „Erstellen starten“ wird die fehlende Energie automatisch zum Marktpreis gemietet. In der Wallet musst du nur genug TRX für Plattformgebühr, Miete und Bandbreite haben.

### F: Wie viel TRX brauche ich insgesamt?

**A:** 500 TRX Plattformgebühr plus Energiemiete und etwas Bandbreite. Die Seite zeigt die Summe unter „Voraussichtlich benötigt“; einen festen TRX-Mindestbetrag gibt es nicht.

### F: Kann ich nach dem Deployment weitere Token prägen?

**A:** Nein. Sowohl Standard- als auch Steuer-Token prägen das gesamte Angebot nur im Konstruktor; der Vertrag hat keine Mint-Funktion.

### F: Standard-Token oder Token mit Steuer – was passt?

**A:** Ohne Transfersteuer nimmst du den Standard-Token. Wenn bei jeder Überweisung Markt- und Burn-Gebühr abgezogen werden sollen, nimm den Token mit Steuer; beide Sätze legst du beim Deployment fest, danach sind sie fest.

### F: Wie mache ich den Vertrag auf TronScan Open Source?

**A:** Reiche den Solidity-Quellcode von der Seite (v0.8.6, Optimizer mit 200 Durchläufen, MIT-Lizenz) zur Verifizierung bei TronScan ein. Nach erfolgreicher Prüfung wird der Vertrag als Open Source angezeigt.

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
