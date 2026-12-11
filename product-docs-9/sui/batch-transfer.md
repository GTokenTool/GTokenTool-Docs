---
description: "SUI oder Token auf Sui im Batch senden: eine Wallet, viele Empfänger."
---

# Token auf Sui im Batch senden

Das Verteil-Tool von GTokenTool hat vier Modi: **einer an viele, viele an einen, viele an viele und Ketten-Transfer**. Diese Anleitung zeigt den häufigsten Fall „einer an viele“: SUI oder Token von einer Wallet an viele Adressen senden. Adressen einfügen oder eine Excel-/CSV-/TXT-Liste hochladen, einheitlicher Betrag oder Zufall im Bereich.

Die Plattformgebühr beträgt **2 SUI pro Vorgang** (maßgeblich ist die Anzeige auf der Seite), Netzwerk-Gas kommt extra.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Genug SUI in der Wallet: neben den Beträgen auch für Gebühr und Netzwerk-Gas.
3. Eine Liste der Empfängeradressen (eine Adresse pro Zeile, optional mit Betrag).

## Schritte

### 1. Batch-Transfer-Seite öffnen

Batch-Transfer: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

Prüfe oben rechts „Mainnet“ und klicke auf „Wallet verbinden“. Rechts unter „Dieses Modul“ wechselst du zwischen den vier Modi; aktuell ist „einer an viele“ aktiv.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token zum Senden wählen

Klicke unter „Airdrop-Objekt“ auf den Token und wähle SUI oder den konkreten Token; rechts erscheinen Token-Typ, Dezimalstellen und Wallet-Guthaben.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Airdrop-Token wählen"><figcaption><p>Airdrop-Objekt: Token wählen und Guthaben prüfen</p></figcaption></figure>

### 3. Empfängeradressen eintragen

Trage unter „Empfängeradressen“ zeilenweise Adresse und Betrag ein (`Adresse,Betrag`). Alternativ:

* **Datei hochladen**: Excel / CSV / TXT importieren (Tabelle mit den Spalten Adresse und Betrag);
* **Direkt einfügen**: eine Adresse pro Zeile oder durch Komma/Leerzeichen getrennt;
* Bei reinen Adressen füllst du die Beträge rechts über „Einheitlicher Betrag“ nach.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Empfängeradressen eintragen"><figcaption><p>Empfängeradressen: Datei hochladen oder Adressen und Beträge zeilenweise eintragen</p></figcaption></figure>

### 4. Betrag festlegen

Wähle im Bereich „Betrag“ „Einheitlicher Betrag“ oder „Zufällig im Bereich“, gib den Betrag ein und klicke auf „Auf alle N anwenden“:

* **Einheitlicher Betrag**: alle Adressen bekommen denselben Betrag;
* **Zufällig im Bereich**: jeder Adresse wird ein Zufallsbetrag zwischen Minimum und Maximum zugewiesen.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Betrag festlegen"><figcaption><p>Betrag: einheitlich oder Zufall im Bereich, dann auf alle anwenden</p></figcaption></figure>

### 5. Senden und in der Wallet bestätigen

Prüfe Empfängeradressen und Beträge (die Anzahl muss Zeile für Zeile zu den Adressen links passen), klicke auf die Senden-Schaltfläche und bestätige die Transaktion in der Wallet.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Kosten und Senden"><figcaption><p>Kostenbereich: Summe und Gebühr prüfen, dann senden</p></figcaption></figure>

## Ergebnis und Hinweise

* Die Seite meldet Erfolg und Suiscan findet die Transaktion – der Batch ist raus.
* Die Gebühr beträgt **2 SUI pro Vorgang** (maßgeblich ist die Anzeige auf der Seite), Netzwerk-Gas extra.
* Adressen und Beträge müssen Zeile für Zeile zusammenpassen; weicht die Anzahl ab, schlägt die Prüfung fehl.
* Excel-, CSV- und TXT-Listen und direktes Einfügen sind möglich; prüfe die Adressen vor dem Absenden auf der Seite.
* Bei vielen Adressen wird in Batches verarbeitet – jede Charge muss in der Wallet bestätigt werden.

## FAQ

### F: Kann jede Adresse einen anderen Betrag bekommen?

**A:** Ja. Trage zeilenweise „Adresse,Betrag“ ein oder erzeuge mit „Zufällig im Bereich“ unterschiedliche Beträge.

### F: Welche Listenformate werden unterstützt?

**A:** Direktes Einfügen, Excel, CSV und TXT; die Tabelle braucht die Spalten Adresse und Betrag, eine Vorlage gibt es auf der Seite.

### F: Wo sind die anderen drei Modi?

**A:** Rechts unter „Dieses Modul“ wechselst du zu „viele an einen“, „viele an viele“ und „Ketten-Transfer“.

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
