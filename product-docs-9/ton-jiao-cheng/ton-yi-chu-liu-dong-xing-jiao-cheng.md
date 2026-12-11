---
description: Liquidität aus einem STON.fi-Pool abziehen und beide Assets über den LP-Anteil zurückholen.
---

# Liquidität auf TON entfernen

Mit dem Tool ziehst du Liquidität aus einem STON.fi-Pool ab: LP-Position in der Wallet wählen, Anteil festlegen, bestätigen – der Pool zahlt Basis- und Quote-Token entsprechend deinem LP-Anteil aus. Das geht mit einer Wallet oder mit mehreren importierten Wallets im Batch.

Die Plattformgebühr beträgt **2 TON pro Wallet-Aktion**, Gas on-chain kommt extra.

## Vorbereitung

1. Die Wallet mit den LP oder der private Schlüssel bzw. die Seed-Phrase zum Importieren.
2. Der Pool und die LP-Menge, die du abziehen willst; die LP findest du in der Token-Liste oder bei STON.fi.
3. Plattformgebühr 2 TON pro Wallet-Aktion, Gas on-chain extra.
4. Beim Abziehen werden beide Assets nach dem Pool-Stand zum Zeitpunkt der Ausführung on-chain zurückgezahlt; die tatsächliche Menge kann leicht von der Vorschau abweichen.

## Schritte

### 1. Seite zum Entfernen öffnen

Öffne die Seite: [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

Oben auf der Seite wählst du den Modus:

* **Wallet-Aktion**: die verbundene Wallet nutzen, jede Aktion wird einmal signiert;
* **Schlüssel-Aktion**: privaten Schlüssel oder Seed-Phrase importieren und lokal signieren – praktisch, um mit mehreren Wallets im Batch abzuziehen.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="Liquidität entfernen"><figcaption><p>Seite zum Entfernen von Liquidität</p></figcaption></figure>

### 2. LP-Position finden und wählen

Nach dem Verbinden oder Importieren klickst du auf „Aktualisieren“; unter „Meine Liquidität“ listet die Seite Pools, LP-Guthaben, LP-Anteil und Schätzwert der Adresse. Prüfe den Pool und klicke auf „Wählen“.

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="LP-Position"><figcaption><p>Roter Rahmen: die LP-Position zum Abziehen wählen</p></figcaption></figure>

### 3. Anteil festlegen

Wähle **25 %, 50 %, 75 % oder 100 %** oder gib eine eigene LP-Menge ein. Die Seite zeigt die voraussichtliche Rückzahlung in Basis- und Quote-Token.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Anteil"><figcaption><p>Roter Rahmen: 100 % wählen oder eigenen Anteil eingeben</p></figcaption></figure>

### 4. Signieren und prüfen

Klicke auf „Aus N Wallets abziehen“ und bestätige die Transaktion in der Wallet. Prüfe danach die Guthaben beider Token in der Wallet und die Transaktion im TON-Block-Explorer.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Schaltfläche Abziehen"><figcaption><p>Roter Rahmen: nach der Prüfung auf „Aus 1 Wallet abziehen“ klicken</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach der Bestätigung werden die LP verbrannt und der Pool zahlt beide Assets nach aktueller Reserve und deinem LP-Anteil aus – der Abzug ist abgeschlossen.
* Plattformgebühr 2 TON pro Wallet-Aktion, Gas on-chain extra; mehrere Wallets werden einzeln signiert und abgerechnet.
* Die tatsächliche Rückzahlung hängt vom Pool-Stand bei der Ausführung on-chain ab und kann leicht von der Vorschau abweichen, inklusive Impermanent-Loss-Effekten.
* Der Abzug ist unumkehrbar – prüfe Pool, LP-Menge und Anteil vor der Signatur.

## FAQ

### F: Bekomme ich beide Token zurück?

**A:** Ja. Nach dem Verbrennen der LP zahlt der Pool Basis- und Quote-Token nach aktueller Reserve und deinem Anteil aus; maßgeblich ist das Ergebnis on-chain.

### F: Gibt es beim Abziehen ein zusätzliches Preisrisiko?

**A:** Ja. Das Pool-Verhältnis ändert sich mit den Trades, abgerechnet wird zum Verhältnis im Moment des Abzugs – Impermanent Loss ist möglich. Die Vorschau ist nur eine Schätzung.

### F: Wie ziehe ich mit mehreren Wallets ab?

**A:** Wechsle zu „Schlüssel-Aktion“, importiere die Schlüssel bzw. Seed-Phrasen mehrerer Wallets, wähle den Anteil und signiere Wallet für Wallet; die Gebühr wird pro Wallet berechnet.

### F: Was kostet das Abziehen?

**A:** 2 TON Plattformgebühr pro Wallet-Aktion, Gas on-chain extra – maßgeblich ist der Betrag auf der Bestätigungsseite der Wallet.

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
