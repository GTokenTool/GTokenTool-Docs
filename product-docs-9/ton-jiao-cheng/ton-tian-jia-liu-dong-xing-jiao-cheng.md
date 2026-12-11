---
description: Liquidität zu einem bestehenden STON.fi-Pool hinzufügen – die zweite Seite wird automatisch passend berechnet.
---

# Liquidität auf TON hinzufügen

Mit dem Tool zahlst du in einen **bestehenden** STON.fi-Pool ein: Handelspaar wählen, Menge einer Seite eingeben – die andere Seite berechnet die Seite automatisch nach dem aktuellen Pool-Verhältnis – bestätigen und LP erhalten. Ideal, um eine Position nach dem Anlegen des Pools weiter auszubauen.

Die Plattformgebühr beträgt **2 TON pro Wallet-Aktion**, Gas on-chain kommt extra. Du kannst eine Wallet verbinden oder privaten Schlüssel bzw. Seed-Phrase importieren und lokal signieren.

## Vorbereitung

1. Tonkeeper-Wallet ([Tonkeeper installieren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)) oder der private Schlüssel bzw. die Seed-Phrase zum Importieren.
2. Der Ziel-Pool existiert bereits und du kennst das Handelspaar (zum Beispiel TON / USD₮).
3. TON und der passende Jetton in der Wallet, ausgerichtet am Pool-Verhältnis.
4. Plattformgebühr 2 TON pro Wallet-Aktion, Gas on-chain extra.

## Schritte

### 1. Seite zum Hinzufügen öffnen

Öffne die Seite: [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="Liquidität hinzufügen"><figcaption><p>Seite zum Hinzufügen von Liquidität</p></figcaption></figure>

### 2. Handelspaar wählen

Bestätige unter „Handelspaar wählen“ Basis-Token und Quote-Token und wähle den passenden STON.fi-Pool.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="Handelspaar wählen"><figcaption><p>Roter Rahmen: Paar wie TON / USD₮ bestätigen</p></figcaption></figure>

### 3. Einsatz festlegen

Trage unter „Einsatz festlegen“ die Menge einer Seite ein:

* **Automatisch berechnen**: eine Seite eingeben, die andere wird nach dem aktuellen Pool-Verhältnis ergänzt.
* **Manuell eingeben**: beide Seiten selbst eintragen; weicht das Verhältnis stark vom Pool ab, weist die Seite darauf hin.

Nach der Einzahlung erhältst du LP-Token entsprechend deinem Anteil.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="Einsatz festlegen"><figcaption><p>Roter Rahmen: Menge auf der TON- oder USD₮-Seite eintragen</p></figcaption></figure>

### 4. Vorschau prüfen

Rechts zeigt die „Transaktionsvorschau“ beide Einsatzmengen, die voraussichtlichen LP, deinen LP-Anteil nach der Einzahlung, Slippage, Gebühr und Netzwerk-Gas.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="Transaktionsvorschau"><figcaption><p>Vorschau: Einsatzmengen, voraussichtliche LP, Slippage und Gebühr</p></figcaption></figure>

### 5. Liquidität hinzufügen

Klicke auf „Liquidität hinzufügen“ und bestätige die Transaktion in der Wallet. Sobald sie on-chain ist, landen die LP in deiner Wallet und die Reserven beider Pool-Seiten steigen entsprechend.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="Schaltfläche Liquidität hinzufügen"><figcaption><p>Roter Rahmen: nach dem Verbinden der Wallet auf „Liquidität hinzufügen“ klicken</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach der Bestätigung meldet die Seite Erfolg und zeigt die LP-Menge – die Einzahlung ist abgeschlossen; prüfe das bei STON.fi oder im TON-Block-Explorer.
* Beide Seiten richten sich nach dem aktuellen Pool-Verhältnis; gibst du nur eine Seite ein, berechnet die Seite die andere.
* Plattformgebühr 2 TON pro Wallet-Aktion, Gas on-chain extra – maßgeblich sind Seite und Bestätigungsseite der Wallet.
* Der Wert der LP schwankt mit dem Verhältnis der Pool-Assets und enthält Impermanent-Loss-Effekte; die Handelsgebühren schlagen sich im LP-Wert nieder.

## FAQ

### F: Müssen beide Seiten gleich viel wert sein?

**A:** Die Seite berechnet die andere Seite automatisch nach dem aktuellen Pool-Verhältnis, damit beide Seiten etwa gleich viel wert sind. Weicht deine manuelle Eingabe stark ab, erscheint ein Hinweis.

### F: Was kostet das Hinzufügen von Liquidität?

**A:** 2 TON Plattformgebühr pro Wallet-Aktion, Gas on-chain extra – maßgeblich ist der Betrag auf der Bestätigungsseite der Wallet.

### F: Wie ziehe ich die Liquidität wieder ab?

**A:** Über [Liquidität auf TON entfernen](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng): LP-Position und Anteil wählen, dann erhältst du beide Assets zurück.

### F: Woher kommen die Erträge?

**A:** Aus den Handelsgebühren des Pools; sie zeigen sich im steigenden Wert der LP-Token. Tageserträge werden auf der Seite nicht separat angezeigt.

### F: Kann ich für mehrere Wallets Liquidität hinzufügen?

**A:** Ja. Die Seite unterstützt Wallet- und Schlüssel-Aktionen; bei mehreren importierten Wallets wird jede einzeln signiert und einzeln abgerechnet.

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
