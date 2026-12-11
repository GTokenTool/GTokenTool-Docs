---
description: Startkapital über mehrere Zwischen-Wallets in Tranchen mit zufälligen Abständen verteilen – ohne direkte Verbindung zur Quelle.
---

# Verdeckte Überweisung

Die verdeckte Überweisung schickt Startkapital von einer gut gefüllten Adresse an eine Reihe neuer Wallets – aber nicht direkt von derselben Adresse an jede Wallet. Das Geld läuft über mehrere Zwischenadressen, Beträge und Zeitabstände sind randomisiert, und jede Adresse bekommt ihre eigene Transaktion. So fällt die optische Verbindung „alles aus einer Überweisung“ weg.

Drei Schritte: Zwischen-Wallets erzeugen → Geld schicken → Fortschritt ansehen.

## Vorbereitung

1. Die Seite für das EVM-Wallet-Tool: [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. Der private Schlüssel der Geber-Wallet, darin genug BNB für Betrag, Servicegebühr und Gas jeder Station.
3. Die Adressen, die das Startkapital erhalten sollen.
4. Zahl der Zwischenstationen: meist 1–5; bei großen Beträgen darf es mehr sein, jede Station kostet aber zusätzlich Gas und Wartezeit.

## Schritte

### 1. Zwischen-Wallets erzeugen

In STEP 01 die Zahl der Zwischenstationen eintragen und „1 Zwischen-Wallet erzeugen“ klicken oder direkt die gewählte Anzahl erzeugen. Die Wallets entstehen lokal, du musst nichts vorbereiten.

<figure><img src="../../.gitbook/assets/wallet-distribute-step1.png" alt=""><figcaption><p>STEP 01: Anzahl eintragen und Zwischen-Wallets erzeugen</p></figcaption></figure>

Danach zeigt die Seite die Seed-Phrase. Wenn sie offline gesichert ist, „Seed-Phrase habe ich gesichert“ anhaken und weiter.

<figure><img src="../../.gitbook/assets/wallet-distribute-generated.png" alt=""><figcaption><p>Nach dem Erzeugen die Seed-Phrase sichern</p></figcaption></figure>

### 2. Geld schicken

In STEP 02 eintragen:

* **Privater Schlüssel der Geber-Wallet**: die Adresse, die das Geld aktuell hält.
* **Betrag**: wie viel aus dieser Wallet rausgeht; „Alles senden“ räumt die Wallet leer.
* **Zieladresse**: die Wallet oder Exchange-Einzahlungsadresse, die das Geld am Ende erhält.

Die Seite zeigt Gas für die Stationen, Servicegebühr, Gas der Geber-Wallet und den erwarteten Eingang.

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>STEP 02: Geber-Wallet, Betrag und Zieladresse eintragen</p></figcaption></figure>

### 3. Fortschritt verfolgen

Auf „Senden starten“ klicken und die Transaktionen wie angezeigt nacheinander bestätigen. In STEP 03 siehst du Fortschritt und Status jeder Station.

## Ergebnis und Hinweise

* Jede zusätzliche Zwischenadresse kostet 0,0001 BNB, das Gas pro Station kommt extra; auf anderen Chains 0,0001 der jeweiligen Hauptwährung.
* Mehr Stationen machen das Verketten schwerer, aber alles langsamer und teurer; meist reichen 1–5.
* Es senkt nur die offensichtliche Verbindung „direkte Überweisung“ – absolute Anonymität gibt es on-chain nicht; Zeit- und Betragsmuster lassen sich weiter analysieren.
* Die Seed-Phrase der Zwischen-Wallets gehört offline gesichert; geht sie verloren, lässt sich ein Lauf nicht fortsetzen und Geld kann auf den Zwischenadressen hängen bleiben.

## FAQ

### F: Ist damit garantiert nichts nachvollziehbar?

**A:** Nein. Es fällt nur die naheliegendste Verbindung weg; Kettenanalysen arbeiten mit weiteren Merkmalen.

### F: Wie viele Ebenen brauche ich?

**A:** Eine reicht meist: Das Geld geht in die Zwischenstation und wird von dort verteilt. Mehr Ebenen sind langsamer und teurer.

### F: Wie wird abgerechnet?

**A:** 0,0001 BNB pro zusätzlicher Zwischenadresse, Gas pro Station extra; auf anderen Chains 0,0001 der Hauptwährung.

### F: Was, wenn die Seed-Phrase weg ist?

**A:** Dann lässt sich ein Lauf nicht fortsetzen und Geld kann auf der Zwischenadresse hängen bleiben. Deshalb sofort nach dem Erzeugen offline sichern und nicht nur im Browser lassen.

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
