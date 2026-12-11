---
description: Holder-Adressen und Bestände eines Solana-Tokens kostenlos als xlsx exportieren – nach Rang oder Mindestbestand gefiltert, ohne Wallet-Verbindung.
---

# Token-Snapshot auf Solana

Das Snapshot-Tool von GTokenTool liest die Verteilung eines Tokens zum aktuellen Zeitpunkt, filtert Holder-Adressen nach deinen Bedingungen und exportiert sie als xlsx. Die Nutzung ist kostenlos, ein Wallet musst du nicht verbinden.

Snapshots braucht man vor allem für Airdrops sowie für Abstimmungs- oder Belohnungslisten; sie zeigen aber auch, wie konzentriert ein Token verteilt ist und wer die großen Halter sind.

## Videotutorial

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## Vorbereitung

1. Die Contract-Adresse (Mint Address) des Tokens, den du erfassen willst.
2. Kein Wallet nötig, keine Kosten.

## Schritte

### 1. Snapshot-Seite öffnen und Mainnet wählen

Öffne [Token-Snapshot](https://sol.gtokentool.com/zh-CN/Token/Snapshot) und wähle als Netzwerk **Main** (Mainnet). Ein Wallet musst du nicht verbinden.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-page.png" alt=""><figcaption><p>Snapshot-Seite öffnen und Mainnet wählen</p></figcaption></figure>

### 2. Token-Adresse eingeben

Füge unter „Token-Adresse“ die Adresse des Tokens ein. Ist sie erkannt, erscheinen darunter Name und Icon – prüfe, ob es wirklich der gesuchte Token ist.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-token.png" alt=""><figcaption><p>Token-Adresse eingeben, Daten werden angezeigt</p></figcaption></figure>

### 3. Filter setzen und auf „Jetzt Snapshot“ klicken

Unter „Snapshot-Daten filtern“ legst du den Umfang fest:

* **Halte-Rang**: TOP100, TOP500, TOP1000, TOP2000 und so weiter wählen oder unter „Anzahl“ die Zahl der Adressen eintragen.
* **Mindestbestand**: optional. Ist das Feld gefüllt, bleiben nur Adressen mit mindestens diesem Bestand übrig.

Danach auf „Jetzt Snapshot“ klicken.

### 4. Ergebnis ansehen und herunterladen

Ist der Snapshot fertig, kannst du das Ergebnis auf der Seite ansehen und die Daten herunterladen (xlsx, Standard-Dateiname `wallets.xlsx`) – für Airdrops oder Auswertungen.

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>Snapshot-Daten herunterladen</p></figcaption></figure>

## Ergebnis und Hinweise

* Meldet die Seite den erfolgreichen Download und liegt die xlsx vor, ist der Snapshot fertig.
* Der Snapshot bildet den Stand der Blockhöhe bzw. des Zeitpunkts ab; spätere Änderungen am Bestand tauchen in der Datei nicht auf. Für aktuelle Daten einen neuen Snapshot ziehen.

## FAQ

### F: Welche Token-Typen erfasst das Tool?

**A:** Alle Token nach SPL-Standard, also Standard-Token, Token-2022 und Dividenden-Token.

### F: Welche Adressen kann ich filtern?

**A:** Holder-Adressen von Top 100 bis 10000 oder nach Mindestbestand – so kannst du die Zielgruppe selbst eingrenzen.

### F: Lässt sich das Ergebnis exportieren?

**A:** Ja, als xlsx – praktisch für Airdrops oder Marktanalysen.

### F: Sind die Snapshot-Daten exakt?

**A:** Sie gelten für eine bestimmte Blockhöhe bzw. einen Zeitpunkt; danach können sich die Bestände ändern.

### F: Kostet das Snapshot-Tool etwas?

**A:** Nein, die Nutzung ist kostenlos.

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
