---
description: TON-V4R2-Wallets lokal im Browser im Batch erzeugen und als Excel exportieren.
---

# TON-Wallets im Batch erstellen

Der Wallet-Generator erzeugt auf einmal mehrere TON-Adressen samt privaten Schlüsseln: Anzahl eintragen, auf „Wallets erzeugen“ klicken – die Schlüsselpaare entstehen lokal im Browser, der Fortschritt ist live sichtbar, du kannst jederzeit stoppen und das Ergebnis komplett als Excel exportieren. Praktisch, wenn du vor dem Batch-Versand oder Einsammeln viele kleine Wallets brauchst.

Die Anzahl ist nicht auf 500 begrenzt; ein neuer Durchlauf ersetzt die aktuelle Tabelle, die Wallets werden nicht addiert. Neue Wallets starten mit 0 TON – erst nach einer TON-Einzahlung können sie Transaktionen senden.

## Vorbereitung

1. Trenne am besten zuerst die Internetverbindung und erzeuge dann die Wallets – so sind die Schlüssel seltener in einer vernetzten Umgebung exponiert.
2. Lege die Anzahl fest. Es gibt kein festes Limit; teste erst mit einer kleinen Runde, und bei einigen Tausend Wallets erzeugst du in mehreren Durchläufen und exportierst jeweils separat.
3. Sorge für einen Offline-Speicherort (USB-Stick, Rechner ohne Netz). Die Excel-Datei ist unverschlüsselter Klartext.
4. Sei dir bewusst: Die Exportdatei ist gleichbedeutend mit der Kontrolle über die Wallets. Wer die Datei hat, kommt an die Assets dieser Adressen.

## Schritte

### 1. Seite für den Wallet-Generator öffnen

Öffne die Seite: [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

Du musst keine Wallet verbinden – Anzahl eintragen und erzeugen.

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="Wallet-Generator"><figcaption><p>Einstieg in den Wallet-Generator</p></figcaption></figure>

### 2. Anzahl eintragen

Trage unter „Anzahl eingeben“ ein, wie viele Wallets erzeugt werden sollen. Es gibt kein Limit von 500; je größer die Menge, desto länger dauert es.

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="Anzahl eingeben"><figcaption><p>Anzahl ins Feld eintragen (roter Rahmen)</p></figcaption></figure>

### 3. Wallets erzeugen

Nach dem Klick auf „Wallets erzeugen“ zeigt die Seite „Erzeuge x / Gesamt“ samt Fortschrittsbalken; die Tabelle aktualisiert sich alle 25 Wallets. Du kannst jederzeit auf „Stoppen“ klicken – die bereits erzeugten Wallets bleiben erhalten.

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="Fortschritt"><figcaption><p>Roter Rahmen: Fortschritt und „Stoppen“; darunter die erzeugten Wallets</p></figcaption></figure>

Danach listet die Tabelle Adresse und privaten Schlüssel (Seed-Phrase) jedes Wallets auf – als Nächstes folgt der Excel-Export.

### 4. Excel exportieren und offline speichern

Klicke auf „Excel exportieren“, um die aktuell erzeugten Wallets komplett zu exportieren. Die Datei enthält Adressen und private Schlüssel und ist damit sensibler Klartext – speichere sie offline, nicht in Cloud-Laufwerken, Chats oder öffentlichen Repositories.

Willst du eine nächste Runde erzeugen, exportiere zuerst die aktuelle; ein neuer Durchlauf ersetzt die Tabelle, die Wallets werden nicht addiert.

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="Excel exportieren"><figcaption><p>Roter Rahmen: nach dem Erzeugen auf „Excel exportieren“ klicken</p></figcaption></figure>

## Ergebnis und Hinweise

* Adressen und private Schlüssel stehen in der Tabelle und lassen sich als Excel exportieren – die Erzeugung ist abgeschlossen.
* Es gibt kein festes Mengenlimit; ein neuer Durchlauf ersetzt die Tabelle, die Wallets werden nicht addiert. Bei großen Mengen in mehreren Runden arbeiten und jede Runde zuerst exportieren.
* Private Schlüssel entstehen und bleiben lokal, die Seite lädt nichts hoch. Erzeuge trotzdem am besten offline und speichere den Export auf einem Offline-Gerät.
* Neue Wallets haben weder TON noch ein Konto on-chain; erst nach einer TON-Einzahlung sind Transaktionen oder das Einsammeln von Assets möglich.

## FAQ

### F: Gehören mir die erzeugten Wallets wirklich?

**A:** Ja. Die privaten Schlüssel entstehen lokal im Browser, wer sie hat, kontrolliert die Wallet; die Plattform speichert deine Schlüssel nicht.

### F: Kann ich eine verlorene Exportdatei wiederherstellen?

**A:** Nein. Die Exportdatei ist der einzige Nachweis, um diese Wallets wiederherzustellen – ist sie weg, sind die Wallets weg. Sichere sie offline.

### F: Wie viele Wallets kann ich auf einmal erzeugen?

**A:** Es gibt kein Limit von 500; wie viele tatsächlich gehen, hängt von Browser und Gerät ab. Teste erst eine kleine Runde, bei einigen Tausend erzeugst du in mehreren Durchläufen und exportierst jeweils Excel.

### F: Haben neue Wallets Guthaben?

**A:** Nein. Sie starten mit 0 TON; erst nach einer Einzahlung von einer anderen Wallet können sie Transaktionen senden.

### F: Werden die privaten Schlüssel auf einen Server hochgeladen?

**A:** Nein. Die Erzeugung läuft lokal im Browser, die Schlüssel werden nicht hochgeladen. Die Exportdatei ist jedoch Klartext – bewahre sie entsprechend sicher auf.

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
