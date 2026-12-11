---
description: Mit dem Abhebungs-Recht die einbehaltenen Transfergebühren von Token-2022 aus den Holder-Konten auf das eigene Konto holen.
---

# Token-2022-Gebühren abheben

Bei Token-2022 mit Transfersteuer landen die Gebühren nicht direkt bei dir, sondern bleiben in den einzelnen Holder-Konten zurückgehalten. Das Tool scannt diese zurückgehaltenen Beträge und hebt sie auf das Token-Konto des Wallets mit dem Abhebungs-Recht ab.

Es funktioniert nur bei Token-2022 mit Transfersteuer. Standard-SPL-Token, ältere Token und Token-2022 ohne Gebühren-Erweiterung werden beim Laden der Adresse abgelehnt: Sie halten nichts zurück, es gibt also nichts abzuheben. Wie du einen Gebührentoken anlegst, steht unter [Token-2022 mit Transfergebühr erstellen](token-2022-creation.md).

## Vorbereitung

Prüfe vor dem Start zwei Dinge:

* **Das verbundene Wallet muss das aktuelle Abhebungs-Recht des Tokens halten** (withdraw withheld authority). Ist es aufgegeben oder nie gesetzt worden, kommen die zurückgehaltenen Gebühren nie frei und bleiben für immer in den Holder-Konten; auch die Transfersteuer selbst lässt sich nur mit dem aktuellen Rechte-Wallet ändern.
* **Im Wallet müssen mindestens 0,052 SOL liegen.** Das Tool zahlt zuerst Netzwerk- und Prioritätsgebühr, bevor der Scan startet; die Servicegebühr von 0,05 SOL kommt auf die letzte Abhebungstransaktion obendrauf.

## Schritte

### 1. Token wählen

Öffne „Gebühren abheben“ und wähle den Token-2022 aus der Token-Liste des Wallets oder füge die Token-Adresse direkt ein. Die Seite liest den Mint on-chain und prüft, ob eine Transfersteuer hinterlegt ist.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Token-2022-Token eingeben</p></figcaption></figure>

### 2. Wallet mit Abhebungs-Recht verbinden

Verbinde das Wallet, das das Abhebungs-Recht hält. Die angezeigte Abhebungs-Adresse muss mit der aktuellen Wallet-Adresse übereinstimmen.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>Abhebungs-Adresse und aktuelle Wallet-Adresse stimmen überein</p></figcaption></figure>

### 3. Scannen und abheben

Klicke auf Scannen und bestätige das Abheben. Das Tool durchsucht alle Token-Konten des Tokens nach zurückgehaltenen Beträgen (auch Pool-Treasuries und Programm-Konten), packt nur Konten mit einem Betrag über 0 in Transaktionen und zeigt die Zahl der Treffer auf der Seite.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Scannen und abheben</p></figcaption></figure>

* Eine Transaktion umfasst höchstens 30 Konten; alle Transaktionen teilen sich einen Blockhash, werden nach einer Signatur nacheinander gesendet und einzeln bestätigt.
* Die zurückgehaltenen Gebühren landen im zugehörigen Token-Konto, das auf deinen Namen für diesen Token läuft. Existiert es nicht, wird es in der ersten Transaktion angelegt – Miete etwa 0,00204 SOL, die du beim späteren Schließen des Kontos zurückbekommst.
* Am Ende der Seite steht der Link zur letzten Transaktion.

## Ergebnis und Hinweise

* Das Abheben prägt keine neuen Token und ändert das Gesamtangebot nicht: Die Gebühr wurde beim Übertragen bereits beim Zahler abgezogen, das Abheben verschiebt nur den zurückgehaltenen Betrag auf dein Konto.
* Die tatsächliche Menge kann von „Betrag × Steuersatz“ abweichen: Der Satz ergibt sich aus Basispunkten und Obergrenze pro Übertragung, und der zurückgehaltene Betrag ist die Summe vieler Übertragungen, womöglich über Anpassungen des Satzes hinweg.
* Meldet das Tool, es gebe keine abhebbaren Gebühren, gab es meist seit Aktivierung der Transfersteuer noch keine Übertragung – oder es wurde bereits abgehoben. Auch Übertragungen in Pools oder Programm-Konten werden besteuert und zurückgehalten.
* Gebühren lassen sich nicht auf ein anderes Wallet heben: Die Abhebung wird vom Rechte-Wallet signiert und geht nur auf dessen eigenes Token-Konto. Für eine andere Adresse musst du ihr zuerst das Abhebungs-Recht übertragen.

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
