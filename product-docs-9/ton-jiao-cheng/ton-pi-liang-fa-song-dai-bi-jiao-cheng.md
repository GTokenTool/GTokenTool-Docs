---
description: TON-Token in Batches senden – die komplette Anleitung
---

# Token auf TON im Batch senden

Mit dem Batch-Tool schickst du TON oder Jetton in einem Durchgang an viele Adressen. Token-Adresse eintragen, Empfängerliste einfügen oder hochladen, Vorschau prüfen und dann Batch für Batch in der Wallet signieren. Pro Batch sind bis zu 100 Adressen möglich, die Plattformgebühr beträgt 0,02 TON pro Adresse, Gas on-chain kommt extra.

## Videotutorial

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Vorbereitung

1. Tonkeeper-Wallet ([Tonkeeper installieren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Beim Senden von TON: Betrag und Gas bereithalten. Beim Senden von Jetton: Gas gemäß den Hinweisen auf der Seite reservieren – nicht verbrauchtes Gas wird automatisch zurückerstattet.
3. Empfängerliste: zwei Spalten mit Adresse und Betrag; direktes Einfügen, CSV, TXT und XLSX werden unterstützt, alternativ „Vorlage herunterladen“.
4. Pro Batch bis zu 100 Adressen, Plattformgebühr 0,02 TON pro Adresse.
5. Standard ist das TON-Mainnet; fürs Testnet hängst du `?testnet` an die URL.

## Schritte

### 1. Wallet verbinden

Öffne die Batch-Seite [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), klicke oben rechts auf „Wallet verbinden“, wähle Tonkeeper und bestätige.

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>Oben rechts auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Sendeobjekt wählen

* **TON senden**: Token-Adresse leer lassen.
* **Andere Token (Jetton) senden**: Hauptvertragsadresse des Tokens eintragen – Name, Kürzel und Dezimalstellen liest die Seite automatisch aus.

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>Leere Token-Adresse bedeutet: TON senden</p></figcaption></figure>

### 3. Empfängeradressen eintragen

Drei Wege – nimm, was dir passt:

* **Direkt einfügen:** eine Adresse pro Zeile; Komma oder Leerzeichen als Trenner funktionieren ebenfalls.
* **Liste hochladen:** CSV / TXT / XLSX mit zwei Spalten „Adresse, Betrag“; eine Vorlage gibt es über „Vorlage herunterladen“.
* **Erst Adressen, dann Beträge:** Bei vielen Adressen trägst du zuerst nur die Adressen ein und füllst die Beträge rechts über „Einheitlicher Betrag“ nach.

Pro Batch sind bis zu 100 Adressen möglich; mehr wird automatisch aufgeteilt.

### 4. Beträge eintragen

Adressen und Beträge entsprechen sich Zeile für Zeile und müssen gleich viele sein:

* **Einheitlicher Betrag:** alle bekommen denselben Betrag; nach der Eingabe auf „Auf alle anwenden“ klicken.
* **Zufällig im Bereich:** Minimal- und Maximalwert eintragen, jeder Adresse wird ein Zufallsbetrag zugewiesen.

Oben in beiden Spalten steht die Zahl der gültigen Zeilen; falsch formatierte Adressen und Zeilen ohne Betrag werden rot markiert – korrigiere sie, bevor du weitermachst.

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>Adressen und Beträge Zeile für Zeile, darunter die Vorschau der Paare</p></figcaption></figure>

### 5. Vorschau prüfen und senden

Die „Paar-Vorschau“ listet Adresse, Betrag und Status pro Zeile. Prüfe vor der Signatur:

* Stimmen Zahl der gültigen Adressen und Gesamtbetrag?
* Passt die Gebühr zur Adresszahl (0,02 TON pro Adresse)?

Klicke dann auf „Senden“ und bestätige in der Wallet Batch für Batch:

* TON senden: eine Bestätigung pro Batch, dann geht es direkt raus.
* Jetton senden: zwei Bestätigungen pro Batch – erst die Freigabe des Batch-Betrags für den Batch-Vertrag, dann der eigentliche Versand.

Der Batch-Vertrag reserviert Gas; nicht Verbrauchtes wird automatisch zurückerstattet.

### 6. Kosten im Überblick

* **Plattformgebühr:** 0,02 TON pro Adresse.
* **Gas on-chain:** maßgeblich ist der Betrag auf der Bestätigungsseite der Wallet.
* **Beispiel:** 100 Adressen = 2 TON Gebühr (ohne Gas) und werden in einem Batch gesendet.

## Ergebnis und Hinweise

* Nach der Bestätigung in der Wallet zeigt die Seite die Ergebnisse Batch für Batch; im TON-Block-Explorer kannst du sie über Transaktions-Hash oder Empfängeradresse prüfen.
* Mehr als 100 Adressen werden automatisch aufgeteilt, jeder Batch wird einmal bestätigt; beim Senden von Jetton braucht jeder Batch zwei Bestätigungen (Freigabe und Versand).
* Die Gebühr richtet sich nach der tatsächlichen Adresszahl: 0,02 TON pro Adresse; nicht verbrauchtes reserviertes Gas wird automatisch zurückerstattet.
* Adressen und Beträge müssen Zeile für Zeile zusammenpassen; Zeilen mit abweichender Anzahl oder falschem Format werden rot markiert – nicht einfach ignorieren und trotzdem senden.

## FAQ

### F: Läuft der Batch-Versand von TON und Jetton gleich ab?

**A:** Liste und Vorschau sind identisch, aber Jetton braucht zuerst die Freigabe des Batch-Betrags für den Batch-Vertrag und dann den Versand – daher zwei Bestätigungen pro Batch. TON geht direkt raus und braucht nur eine Bestätigung.

### F: Was passiert bei mehr als 100 Adressen?

**A:** Das Tool teilt automatisch in Batches zu 100 Adressen auf und fragt die Signatur Batch für Batch ab. Die Gebühr richtet sich nach der tatsächlichen Adresszahl: 0,02 TON pro Adresse.

### F: Warum zeigt die Wallet mehr an als die Gebühr?

**A:** Der Betrag in der Wallet-Bestätigung enthält zusätzlich das Gas on-chain und die Reserve für den Batch-Vertrag. Die Plattformgebühr ist nur ein Teil davon; nicht verbrauchtes Gas wird meist automatisch zurückerstattet.

### F: Warum braucht der Jetton-Versand zwei Bestätigungen?

**A:** Die erste Freigabe erlaubt dem Batch-Vertrag, das Token-Budget dieses Batches zu nutzen; die zweite bestätigt die eigentliche Verteilung an die Adressen. Erst mit beiden ist der Versand abgeschlossen.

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
