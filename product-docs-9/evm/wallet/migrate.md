---
description: Native Währung und Token aus mehreren alten Wallets auf eine neue Adresse umziehen – Token zuerst, die Hauptwährung zuletzt.
---

# Wallet-Vermögen migrieren

Die Migration zieht Token und Hauptwährung aus alten Wallets auf eine neue Adresse: erst Assets scannen, Liste prüfen, dann Überweisungen bestätigen. Die Hauptwährung kommt zuletzt und behält eine Gas-Reserve.

## Vorbereitung

1. Die Seite für das EVM-Wallet-Tool: [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. Private Schlüssel der Quell-Wallets, einen pro Zeile – mehrere alte Wallets in einem Durchgang sind möglich.
3. Zieladresse: dorthin fließen die Bestände aller Quell-Wallets.
4. Wenn die Quell-Wallets nur noch Token und keine Hauptwährung mehr haben: eine Wallet bereithalten, die das Gas vorstreckt.
5. Servicegebühr: 0,0001 BNB pro Token, dazu das On-Chain-Gas.

## Schritte

### 1. Schlüssel und Zieladresse eintragen

Unter „Private Schlüssel der Quell-Wallets“ einen Schlüssel pro Zeile eintragen, unter „Zieladresse“ die neue Wallet. Eine Adresse, die du aus der Binance-Auszahlungsseite kopierst, funktioniert auch ohne `0x` beim Einfügen.

<figure><img src="../../.gitbook/assets/wallet-migrate-form.png" alt=""><figcaption><p>Private Schlüssel der Quell-Wallets und Zieladresse eintragen</p></figcaption></figure>

### 2. Bei Bedarf Gas vorstrecken lassen

Haben die Quell-Wallets nur noch Token und keine Hauptwährung für Gas, „Gas von Spender-Wallet vorstrecken“ aktivieren. Die Spender-Wallet legt nur gerade so viel Hauptwährung nach, wie gebraucht wird; signiert und gesendet wird weiter aus der Quell-Wallet, deren Schlüssel nie zur Spender-Seite geht.

### 3. Scanbedingungen setzen und scannen

* **Nur Werte ≥ (U) umziehen**: 0 heißt alles; Token ohne Kursangabe fallen nicht unter den Filter.
* **Wie viel BNB in der Quell-Wallet lassen**: 0 heißt keinen Rest; für Kleingeld einen Wert eintragen.
* **Token-Verträge ergänzen**: fehlende Token per Vertragsadresse manuell nachtragen.
* **Riskante Token einbeziehen**: standardmäßig bleiben Airdrop-Müll und Honeypots draußen; aktiviert geht alles mit.

Auf „Assets scannen“ klicken; die Seite listet Token, Guthaben, Dezimalstellen und Servicegebühr.

<figure><img src="../../.gitbook/assets/wallet-migrate-scan.png" alt=""><figcaption><p>Nach dem Scan die Asset-Liste prüfen</p></figcaption></figure>

### 4. Liste prüfen und migrieren

Punkt für Punkt prüfen, was mitkommt; riskante Token sind standardmäßig ausgeschlossen und kommen nach der Prüfung wieder per Häkchen dazu. Danach wie angezeigt signieren: erst die Token, zuletzt die Hauptwährung.

## Ergebnis und Hinweise

* Ein Asset, eine Transaktion; die Servicegebühr richtet sich nach der Zahl der Token. Die native Währung geht zuletzt raus, damit vorher jede Transaktion ihr Gas bezahlen kann.
* Der Scan listet die Token, die an der Adresse je aufgetaucht sind; die Liste wird Punkt für Punkt on-chain geprüft. Fehlende Token per Vertragsadresse nachtragen.
* Schlüssel werden nur lokal im Browser zum Signieren genutzt, ohne Upload; nutze Wallets speziell für die Migration und tausche sie danach aus.
* Riskante Token gehen standardmäßig nicht mit; bei Unsicherheit erst klein testen.

## FAQ

### F: Wie werden die Assets gefunden?

**A:** Der Index-Dienst liefert die Token, die an der Adresse aufgetaucht sind; die Liste wird anschließend on-chain geprüft. Fehlende Token kannst du per Vertragsadresse nachtragen.

### F: Kann ich auswählen, welche Token mitkommen?

**A:** Ja, jede Zeile lässt sich anhaken; riskante Token sind standardmäßig ausgeschlossen und kommen erst nach der Prüfung dazu.

### F: Eine Transaktion oder mehrere?

**A:** Ein Asset pro Transaktion; die Servicegebühr richtet sich nach der Zahl der Token. Die native Währung geht zuletzt raus.

### F: Was, wenn in der Quell-Wallet kein BNB für Gas ist?

**A:** „Gas von Spender-Wallet vorstrecken“ aktivieren – eine gefüllte Wallet legt gerade so viel Hauptwährung nach, wie gebraucht wird.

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
