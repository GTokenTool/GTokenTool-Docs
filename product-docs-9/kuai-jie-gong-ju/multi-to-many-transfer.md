---
description: Jede Sende-Wallet hat genau eine Empfängeradresse – EVM-Batch-Überweisung mit lokaler Signatur Paar für Paar.
---

# Viele-zu-viele-Überweisung

Hier schickt nicht eine Wallet die ganze Liste ab, sondern „Wallet 1 an Adresse 1, Wallet 2 an Adresse 2“ – Zeile für Zeile gepaart. Jedes Paar wird von seiner Quell-Wallet selbst signiert und gesendet; du kannst einen einheitlichen Betrag nutzen oder Betrag und Takt pro Paar festlegen. Ideal, um Guthaben aus vielen Wallets nach Liste zu verteilen.

## Vorbereitung

1. Die Seite für Viele-zu-viele-Überweisungen: [https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56).
2. Die privaten Schlüssel der Sende-Wallets, einen pro Zeile. In jeder Wallet muss „Betrag + Servicegebühr + Gas“ liegen.
3. Empfängeradressen, eine pro Zeile; die Zahl der Zeilen muss zu den Schlüsseln passen: Zeile 1 Schlüssel gehört zu Zeile 1 Adresse.
4. Für Token die ERC-20-/BEP-20-Vertragsadresse; bleibt die Token-Adresse leer, geht die Hauptwährung der aktuellen Chain raus.
5. Dieses Tool braucht keine Browser-Wallet – signiert wird mit den Schlüsseln, die du einträgst.
6. Die Servicegebühr fällt pro Wallet-Paar an: Auf der BNB Chain zeigt die Seite 0,0005 BNB pro Paar; auf anderen Chains gilt die Hauptwährung der Chain. Maßgeblich ist die Gebührenzeile unten auf der Seite.

## Schritte

### 1. Private Schlüssel und Empfängeradressen eintragen

Seite öffnen und oben rechts prüfen, dass BNB Chain ausgewählt ist (oder direkt mit `?chainId=56` einsteigen). Token-Adresse leer bedeutet BNB; mit Vertragsadresse geht das jeweilige Token raus.

Links unter „Sende-Adressen (privater Schlüssel)“ einen Schlüssel pro Zeile eintragen, rechts unter „Empfängeradressen“ eine Adresse pro Zeile – gepaart wird zeilenweise. Bei vielen Wallets auf „Paardatei hochladen“ klicken: pro CSV-Zeile ein Paar aus Schlüssel und Empfängeradresse, Betrag optional. Kennst du das Format nicht, nutze „Vorlage herunterladen“.

Beim Verlassen der Felder werden Duplikate entfernt; unten steht „Sende-Wallets: N / Empfängeradressen: N“. Weiter geht es nur, wenn beide Zahlen gleich sind.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Schlüssel und Empfängeradressen zeilenweise eintragen, dann „Weiter“ (Schlüssel im Bild unkenntlich gemacht)</p></figcaption></figure>

### 2. Betragsmodus und Sendeintervall wählen

Mit „Weiter“ geht es auf die Bestätigungsseite. Vier Zahlen oben geben dir den Überblick: Asset, Paare, Summe der Überweisungen, geschätztes Gas.

* **Betrag**: Festbetrag, gesamtes Guthaben, festes Restguthaben, Zufall im Bereich, pro Zeile individuell. Bei „gesamtes Guthaben“ zieht die native Währung vorher Servicegebühr und Gas ab; bei „pro Zeile individuell“ füllst du die Spalte „Menge“ in der Tabelle darunter Zeile für Zeile.
* **Sendeintervall**: kein Intervall, festes Intervall, zufälliges Intervall. Ohne Intervall laufen bis zu 5 Quell-Wallets parallel; mit Intervall startet die nächste Überweisung erst nach Bestätigung der vorigen.

Die Tabelle listet pro Paar „Sende-Wallet / Guthaben / Empfängeradresse / Menge“. Reicht das Guthaben nicht für Betrag, Servicegebühr und Gas, wird die Menge rot markiert und darunter steht der Grund; das Refresh-Symbol neben „Guthaben“ liest die Werte neu ein.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>Bestätigungsseite: Betragsmodus, Sendeintervall und Paar-Tabelle</p></figcaption></figure>

### 3. Servicegebühr prüfen und senden

Unten auf der Seite steht die Servicegebühr der aktuellen Chain, auf der BNB Chain etwa „Gebühr: 0,0005 BNB / Wallet-Paar“ – bei 3 Paaren also 0,0015 BNB. Passt alles, auf „Transaktion senden“ klicken.

Beim Senden signiert der private Schlüssel der Quell-Wallet lokal und schickt die Transaktion direkt raus – kein Bestätigen pro Zeile in einer Browser-Wallet. Mit „Stopp“ brichst du nur die noch offenen Paare ab; fehlgeschlagene Paare lassen sich einzeln wiederholen, das Ergebnis exportierst du als CSV zur Abrechnung.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>Die Gebühr pro Wallet-Paar steht unten auf der Seite – vor dem Senden noch einmal prüfen</p></figcaption></figure>

## Ergebnis und Hinweise

* Pro Paar geht zuerst das Asset an den Empfänger, dann folgt eine separate Servicegebühr (auf Chains ohne Gebühr bleibt es bei der Überweisung). Das Gas für beide Transaktionen trägt die Quell-Wallet.
* Scheitert nur die Servicegebühr, ist das Asset trotzdem raus. Die Ergebnistabelle markiert das separat als „Servicegebühr nicht gesendet“; dann nur diese eine Zahlung nachholen und das Paar nicht komplett wiederholen.
* Dieselbe Sende-Wallet darf nicht doppelt vorkommen, sonst kollidieren bei paralleler Ausführung die Nonces. Soll eine Wallet an viele Adressen senden, nutze die normale Batch-Überweisung.
* Für ERC-20 ist keine Freigabe (Approve) nötig: Die Quell-Wallet überweist die Token direkt an den Empfänger.
* Die privaten Schlüssel bleiben nur im Speicher des aktuellen Tabs für die lokale Signatur – kein Upload, keine Speicherung im Formularentwurf.
* Bei „gesamtes Guthaben“ und nativer Währung bleibt Platz für Servicegebühr und Gas, die Wallet wird also nicht so leer geräumt, dass keine Transaktion mehr durchgeht.

## FAQ

### F: Worin unterscheidet es sich von der normalen Batch-Überweisung?

**A:** Bei der normalen Batch-Überweisung sendet eine Wallet an viele Adressen; hier hat jede Sende-Wallet genau eine Empfängeradresse, und jedes Geldstück kommt aus einer anderen Quelladresse.

### F: Werden private Schlüssel hochgeladen oder gespeichert?

**A:** Nein. Sie liegen nur im Speicher des aktuellen Tabs für die lokale Signatur – kein Server, kein Formularentwurf.

### F: Muss ich USDT & Co. vorher freigeben?

**A:** Nein. Token gehen direkt von der Quell-Wallet an den Empfänger, ohne Approve; jede Quell-Wallet braucht nur genug Hauptwährung der Chain für Servicegebühr und Gas.

### F: Betrifft ein Fehlschlag die anderen Wallets?

**A:** Nein. Die übrigen Paare laufen weiter; die Ergebnistabelle zeigt Erfolg, Fehler und offene Fälle getrennt. Ein Klick auf Wiederholen schickt nur die offenen Paare erneut, erfolgreiche werden nicht doppelt gesendet.

### F: Wie wird die Servicegebühr berechnet?

**A:** Pro Paar, ohne Mengenrabatt: auf der BNB Chain 0,0005 BNB pro Wallet-Paar; das Gas für die zwei Transaktionen pro Paar zahlt die Quell-Wallet selbst.

### F: Welche Chains werden unterstützt?

**A:** Alle EVM-Chains im Netzwerkmenü oben rechts: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer und weitere. Die Gebühr wird in der Hauptwährung der Chain berechnet; nach dem Wechsel gilt die Zeile unten auf der Seite.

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
