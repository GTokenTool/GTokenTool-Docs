# Tron-Wallets im Batch erzeugen

Mit dem Wallet-Generator von GTokenTool erzeugst du auf einmal mehrere TRON-Adressen samt privaten Schlüsseln: Anzahl eintragen, auf „Erzeugen“ klicken – die Schlüsselpaare entstehen lokal im Browser, die Tabelle zeigt Adresse und Schlüssel nebeneinander, und du kannst alles als XLSX exportieren. Praktisch, wenn du vor dem Batch-Versand oder Einsammeln viele kleine Wallets brauchst.

Die Anzahl pro Durchlauf ist nicht begrenzt; je mehr Wallets, desto länger dauert es. Neue Wallets starten mit **0 TRX und 0 Energie** – erst nach einer TRX-Einzahlung können sie Transaktionen senden.

## Vorbereitung

1. Trenne am besten zuerst die Internetverbindung und erzeuge dann die Wallets – so sind die Schlüssel seltener in einer vernetzten Umgebung exponiert.
2. Lege die Anzahl fest. Es gibt kein Limit pro Durchlauf; bei großen Mengen dauert es länger, und wenn die Seite hakt, teile es in mehrere Runden auf.
3. Sorge für einen Offline-Speicherort (USB-Stick, Rechner ohne Netz). Die Exportdatei ist unverschlüsselter Klartext.
4. Sei dir bewusst: Die Exportdatei ist gleichbedeutend mit der Kontrolle über die Wallets. Wer die Datei hat, kommt an die Assets dieser Adressen.

## Schritte

### 1. Seite für den Wallet-Generator öffnen

Öffne die Seite: [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet)

Du musst keine Wallet verbinden – Anzahl eintragen und erzeugen.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Wallets im Batch erzeugen"><figcaption><p>Wallets im Batch erzeugen</p></figcaption></figure>

### 2. Anzahl eintragen

Trage unter „Anzahl der Wallets“ ein, wie viele Wallets erzeugt werden sollen. Ein Limit pro Durchlauf gibt es nicht.

### 3. Erzeugen

Klicke auf „Erzeugen“. Die Schlüsselpaare entstehen im Browser aus lokalen Zufallszahlen über denselben secp256k1-Pfad wie TronWeb und werden nicht an einen Server geschickt. Während der Erzeugung siehst du „Erzeuge … x / Gesamt“ und einen Fortschrittsbalken; bei großen Mengen kannst du jederzeit auf „Stoppen“ klicken – die bereits erzeugten Wallets bleiben erhalten. Danach listet die Tabelle Adresse und privaten Schlüssel jedes Wallets auf.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Ergebnis"><figcaption><p>Ergebnis (private Schlüssel im Screenshot unkenntlich gemacht)</p></figcaption></figure>

### 4. Exportieren oder kopieren

* **Herunterladen**: Mit „Herunterladen“ exportierst du das gesamte Ergebnis als XLSX mit den Spalten Adresse und privater Schlüssel.
* **Einzelne Adresse kopieren**: Klick auf die Adresszelle einer Zeile kopiert nur diese Adresse.

### 5. Offline speichern

Der Export ist Klartext – behandle ihn wie Bargeld: auf einem Offline-Gerät aufbewahren, nicht in Chat-Apps oder Cloud-Laufwerke legen; importiere nur die Wallets in Tools, die du gerade brauchst.

{% hint style="warning" %}
Der Server speichert keine Informationen zu diesen Wallets. Ein verlorener oder geleakter Export lässt sich weder wiederherstellen noch zurückrufen – sichere die Datei, bevor du sie verwendest.
{% endhint %}

## Ergebnis und Hinweise

* Adressen und private Schlüssel entstehen in deinem Browser; die Plattform bekommt die Schlüssel nicht.
* Die exportierte XLSX ist Klartext mit den Spalten Adresse und privater Schlüssel; wer die Datei hat, verfügt über die Assets dieser Adressen.
* Neue Wallets starten mit 0 TRX und 0 Energie – erst nach einer TRX-Einzahlung sind Überweisungen und Gebühren möglich.
* Kein Limit pro Durchlauf; je größer die Menge, desto langsamer und speicherintensiver. Bei hängender Seite in mehreren Runden erzeugen.
* Während der Erzeugung läuft eine Fortschrittsanzeige, du kannst jederzeit stoppen; bereits erzeugte Wallets bleiben erhalten und lassen sich exportieren.
* Am besten offline erzeugen und das Ergebnis sofort offline sichern.

## FAQ

### F: Gehören mir die erzeugten Wallets wirklich?

**A:** Ja. Das Schlüsselpaar entsteht in deinem Browser und verlässt ihn nie; wer die Exportdatei hat, kontrolliert die Assets dieser Adressen.

### F: Kann ich eine verlorene Exportdatei wiederherstellen?

**A:** Nein. Der Server speichert nichts zu diesen Wallets – ist die Datei weg, sind die Wallets weg.

### F: Haben neue Wallets Guthaben?

**A:** Nein. Sie starten mit 0 TRX und 0 Energie; erst nach einer TRX-Einzahlung kannst du Überweisungen senden.

### F: Wie viele Wallets kann ich auf einmal erzeugen?

**A:** Es gibt kein Limit pro Durchlauf. Je größer die Menge, desto langsamer und speicherhungriger; bei hängender Seite in mehreren Runden erzeugen.

### F: Werden die privaten Schlüssel auf einen Server hochgeladen?

**A:** Nein. Die Schlüsselpaare entstehen lokal auf der Seite, der Server der Plattform ist nicht beteiligt und speichert keine Schlüssel.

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
