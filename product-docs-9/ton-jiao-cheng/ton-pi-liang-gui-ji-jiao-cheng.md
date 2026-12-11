---
description: TON oder Jetton aus mehreren Wallets auf eine Adresse zusammenführen.
---

# TON im Batch einsammeln

Das Sammel-Tool führt TON oder Jetton aus mehreren Wallets auf einer Empfangsadresse zusammen: Seed-Phrase oder privaten Schlüssel der Quell-Wallets einfügen, Ziel und Betrag festlegen – das Tool signiert Wallet für Wallet lokal und sendet. Ideal, um Guthaben kleiner Wallets in die Haupt-Wallet zurückzuholen.

Pro Seite lassen sich bis zu **200** Wallets verarbeiten; jedes erfolgreich eingesammelte Wallet kostet **0,02 TON** Plattformgebühr, dazu kommt ein Netzkostenbudget von rund **0,001 TON pro Wallet**. Private Schlüssel werden nur im Arbeitsspeicher der aktuellen Seite zum lokalen Signieren verwendet und nie hochgeladen.

## Vorbereitung

1. Eine TON-Adresse, die die Assets empfängt.
2. Seed-Phrasen oder private Schlüssel der Quell-Wallets, einer pro Zeile. Nutze am besten nur temporäre Wallets fürs Einsammeln und gib nie den Schlüssel deiner Haupt-Wallet an.
3. In jedem Quell-Wallet etwas TON für die Netzwerkgebühr lassen; beim Einsammeln von TON behält das Tool automatisch etwas Gas zurück.
4. Beim Einsammeln von Jetton brauchst du die Hauptvertragsadresse des Tokens; beim Einsammeln von TON bleibt das Feld leer.

## Schritte

### 1. Sammelseite öffnen

Öffne die Seite: [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection)

Für das Einsammeln musst du keine Haupt-Wallet verbinden: Die Assets kommen aus den eingefügten Wallets, die Zieladresse trägst du separat ein.

<figure><img src="../.gitbook/assets/ton-batch-collect-open-2026-12.png" alt="Sammel-Einstellungen"><figcaption><p>Einstieg in die Sammel-Einstellungen</p></figcaption></figure>

### 2. Ziel festlegen

* **Token-Vertragsadresse**: Leer lassen, um TON einzusammeln; Hauptvertragsadresse eines Jettons eintragen, um diesen Token einzusammeln.
* **Einsammeln nach**: die Adresse, die die Assets empfängt – alle ausgewählten Quell-Wallets senden dorthin.
* **Betrag pro Wallet**: Leer lassen bedeutet **komplettes Guthaben** des Assets; du kannst auch einen festen Betrag eintragen.
* **Asset**: Die Seite zeigt, ob gerade TON oder ein Jetton ausgewählt ist, und die voraussichtliche Gebühr.

Beim Einsammeln von TON werden Plattformgebühr und Netzwerk-Gas vom Quell-Wallet abgezogen; beim vollständigen Einsammeln nimmt die letzte Transaktion den Rest mit, sodass das Quell-Wallet am Ende 0 TON hat.

<figure><img src="../.gitbook/assets/ton-batch-collect-target-2026-12.png" alt="Ziel festlegen"><figcaption><p>Roter Rahmen: Zieladresse eintragen</p></figcaption></figure>

### 3. Quell-Wallets importieren

Füge unter „Quell-Wallets importieren“ Seed-Phrasen oder private Schlüssel ein, einen pro Zeile. Die Schlüssel bleiben nur im Arbeitsspeicher dieser Seite und dienen dem lokalen Signieren – kein Upload, kein Speichern auf der Festplatte, keine Übertragung an Server.

Danach zeigt die Seite „N Wallets erkannt“ und „N Wallets ausführbar“ und listet Adresse, Wallet-Version und Guthaben einzeln auf. Der Screenshot zeigt nur Erkennungsergebnis und Wallet-Liste, keine Seed-Phrasen.

Frisch erzeugte Wallets können als „nicht aktiviert“ erscheinen: Beim ersten Einsammeln wird das Wallet automatisch deployt und aktiviert; dafür braucht es genug TON für das erste Deployment und Gas – die Seite nennt das Mindestguthaben.

<figure><img src="../.gitbook/assets/ton-batch-collect-wallets-2026-12.png" alt="Quell-Wallets importieren"><figcaption><p>Roter Rahmen: erkannte/ausführbare Wallets; darunter die Wallet-Liste</p></figcaption></figure>

### 4. Kosten prüfen und Einsammeln starten

* **Gebühr**: 0,02 TON pro erfolgreich eingesammeltem Wallet;
* **Netzkostenbudget**: rund 0,001 TON pro Wallet;
* Die Gebühr fällt nur für erfolgreich eingesammelte Wallets an; fehlerhafte Adressen kosten nichts.

Stimmen Zieladresse, Zahl der ausführbaren Wallets und Gebührensumme, klicke auf „Einsammeln starten“. Das Tool signiert und sendet Wallet für Wallet; danach zeigt die Seite das Ergebnis jedes Wallets.

<figure><img src="../.gitbook/assets/ton-batch-collect-ready-2026-12.png" alt="Einsammeln starten"><figcaption><p>Roter Rahmen: Kosten oben prüfen, dann auf „Einsammeln starten“ klicken</p></figcaption></figure>

## Ergebnis und Hinweise

* Die Seite meldet Erfolg und das Guthaben der Zieladresse steigt – das Wallet ist eingesammelt.
* Pro Seite bis zu 200 Wallets; bei mehr arbeitest du in mehreren Runden.
* Jedes erfolgreich eingesammelte Wallet kostet 0,02 TON, Netzwerk-Gas extra; fehlgeschlagene Wallets kosten keine Gebühr.
* Nach dem vollständigen Einsammeln von TON steht das Quell-Wallet bei 0; willst du etwas Gas behalten, trage unter „Betrag pro Wallet“ einen festen Betrag ein.
* Private Schlüssel bleiben lokal, trotzdem solltest du nur dedizierte temporäre Wallets verwenden und zuerst mit wenigen Wallets testen.

## FAQ

### F: Werden private Schlüssel hochgeladen?

**A:** Nein. Die Schlüssel bleiben nur im Arbeitsspeicher der aktuellen Seite zum lokalen Signieren – kein Upload, kein Speichern auf der Festplatte, keine Übertragung an Server.

### F: Warum scheitern manche Wallets beim Einsammeln?

**A:** Häufig reicht das Guthaben nicht für Gebühr und Gas, die Adresse oder das Schlüsselformat ist falsch, oder das Netzwerk ist überlastet. Korrigiere die fehlerhaften Adressen und starte erneut.

### F: Wofür sind die 0,02 TON?

**A:** Das ist die Plattformgebühr pro erfolgreich eingesammeltem Wallet; Netzwerk-Gas kommt extra. Fehlgeschlagene Wallets kosten keine Gebühr.

### F: Kann ich etwas Guthaben im Quell-Wallet lassen?

**A:** Ja. Trage unter „Betrag pro Wallet“ einen festen Betrag ein; das Tool sendet nur diesen Betrag, der Rest bleibt im Quell-Wallet.

### F: Nimmt das Einsammeln von Jetton auch TON mit?

**A:** TON-Assets werden nicht mitgenommen, aber jedes Quell-Wallet braucht weiterhin TON für das Netzwerk-Gas.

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
