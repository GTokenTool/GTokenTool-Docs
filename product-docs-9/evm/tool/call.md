---
description: Vertragsadresse und ABI einfügen, beliebige Methoden lesen und schreiben – einmal oder in Wiederholung.
---

# Contract-Aufrufe: ABI einfügen, Contracts lesen/schreiben

Vertragsadresse und ABI einfügen – die Seite listet daraus automatisch alle lesbaren und schreibbaren Methoden. Lesemethoden brauchen nur die Parameter, keine Signatur. Bei Schreibmethoden stellst du Anzahl und Intervall ein: 1 ist ein einzelner Aufruf, N wiederholt den Aufruf N-mal der Reihe nach.

## Vorbereitung

1. Call-Tool öffnen: [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56), oben in der Leiste das Netzwerk des Vertrags wählen.
2. Vertragsadresse und die **ABI im JSON-Format**: Im Contract-Tab des Block-Explorers kopierst du sie am Stück, ohne das Format von Hand zu ändern.
3. Lesemethoden brauchen keine Wallet; Schreibmethoden brauchen entweder eine verbundene Wallet (jede Transaktion bestätigen) oder einen lokalen privaten Schlüssel (ohne Einzelbestätigung) plus genug native Währung für Gas.

## Schritte

### 1. Adresse und ABI eintragen und parsen

In der Karte „Vertrag und ABI“ die Adresse eintragen, die ABI einfügen und `ABI parsen` klicken. Klappt das, steht darunter `Lesbare Methoden: X · Schreibbare Methoden: Y`. Geparste Verträge landen im Dropdown „Gespeicherte Verträge“ des lokalen Browsers und lassen sich beim nächsten Mal direkt auswählen.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>ABI einfügen und die Zahl der lesbaren / schreibbaren Methoden sehen</p></figcaption></figure>

### 2. Methode wählen

Die Karte „Methode wählen“ trennt Lesen und Schreiben in zwei Gruppen; auf den Buttons steht die vollständige Signatur, zum Beispiel `balanceOf(address)` oder `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Lesen und Schreiben in zwei Gruppen</p></figcaption></figure>

### 3. Parameter eintragen und lesen

Nach Auswahl einer Lesemethode die Parameter nach den Feldhinweisen eintragen (Arrays mit Komma trennen) und `Lesen` klicken. Das Ergebnis steht in der Karte „Ausführung“: `1 Durchlauf: 1 erfolgreich · 0 fehlgeschlagen`, darunter Durchlauf, Status und Rückgabewert.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>Nach dem Lesen von balanceOf kommt der rohe uint256-Wert zurück</p></figcaption></figure>

Rückgabewerte sind On-Chain-Rohwerte ohne Umrechnung auf die Dezimalstellen: Ein ERC-20-Guthaben teilst du selbst durch `10^decimals` – der Wert im Bild durch 10^18 ergibt die Token-Menge.

### 4. Schreibmethoden: Anzahl und Intervall

Bei einer Schreibmethode erscheint die Karte „Aufrufmodus“: `Anzahl` 1 ist ein einzelner Aufruf, maximal 50; `Intervall pro Runde (ms)` 0 heißt direkt nach der vorigen Runde, maximal 60000 Millisekunden. Für die Signatur hast du zwei Wege: `Verbundene Wallet (jede Transaktion bestätigen)` oder `Lokaler privater Schlüssel (ohne Einzelbestätigung)`.

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Schreibmethoden: Anzahl, Intervall und Signaturweg einstellbar</p></figcaption></figure>

Vor dem Schreiben kannst du mit `Statischer Aufruf (kostet kein Gas)` einmal durchlaufen und Rückgabewert oder konkreten Fehlergrund abholen; passt alles, dann `Transaktion senden` oder `Transaktion N-mal wiederholen`. `Stopp` mitten in der Schleife betrifft nur die folgenden Runden – bereits gesendete Transaktionen lassen sich nicht zurückholen.

## Ergebnis und Hinweise

* Jede Runde wartet auf den Beleg der vorigen, die Reihenfolge entspricht der Chain. Standardmäßig stoppt ein Fehlschlag sofort; mit „nach Fehlschlag weiterlaufen“ läuft alles durch.
* Maximal 50 Aufrufe, Intervall höchstens 60000 Millisekunden; Werte außerhalb des Bereichs werden beim Klick abgefangen.
* Der private Schlüssel signiert nur im Speicher der aktuellen Seite – kein Upload, keine Speicherung, nach einem Reload ist er weg. Für Schleifen nur eine eigens dafür angelegte Wallet eintragen.
* Bei `payable`-Methoden geht „native Währung pro Runde“ mit jeder Transaktion raus; Anzahl × Betrag wird vom Guthaben abgezogen.
* Lesemethoden laufen immer einzeln, ohne Anzahl und Intervall, und kosten kein Gas.

## FAQ

### F: Gehen auch Contracts ohne verifizierten Quellcode?

**A:** Ja. Das Tool arbeitet nur mit der ABI und verlangt keine Verifizierung; passt die ABI nicht zu den echten Methoden, schlägt der Aufruf fehl.

### F: Warum kommt beim Lesen so eine lange Zahl?

**A:** Das ist der rohe `uint256`. Werte wie Guthaben oder Gesamtmenge rechnest du über die Token-Dezimalstellen (oft 18) in eine lesbare Menge um.

### F: Gehen 50 Durchläufe gleichzeitig raus?

**A:** Nein. Jede Runde wartet auf den Beleg der vorigen und läuft in Nonce-Reihenfolge; das Intervall steuert die Wartezeit zwischen zwei Runden.

### F: Wird der private Schlüssel hochgeladen?

**A:** Nein. Er signiert nur lokal im Browser, kein Upload, keine Speicherung; nach Reload oder Schließen ist er weg. Nutze keine Wallet mit großen Beständen.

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
