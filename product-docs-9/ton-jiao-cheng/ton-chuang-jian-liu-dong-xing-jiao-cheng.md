---
description: Bei STON.fi einen Liquiditätspool für TON-Token anlegen und den Startpreis festlegen.
---

# Liquidität auf TON anlegen

Mit dem Tool legst du bei STON.fi ein Handelspaar aus TON und einem Jetton an: Token wählen, Mengen für beide Seiten eintragen – das Verhältnis der ersten Einzahlung bestimmt den Startpreis – bestätigen, in der Wallet signieren und du hast den Pool samt LP. Ideal für den ersten Handelsstart nach der Token-Ausgabe.

Die Plattformgebühr beträgt **2 TON pro Wallet-Aktion**, Gas on-chain kommt extra. Du kannst eine Wallet verbinden oder privaten Schlüssel bzw. Seed-Phrase importieren und lokal signieren.

## Vorbereitung

1. Tonkeeper-Wallet ([Tonkeeper installieren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)) oder der private Schlüssel bzw. die Seed-Phrase zum Importieren.
2. Genug TON und der passende Jetton in der Wallet; richte beide Seiten am geplanten Startpreis aus.
3. Die Hauptvertragsadresse des Ziel-Jettons.
4. Plattformgebühr 2 TON pro Wallet-Aktion, Gas on-chain extra; bei mehreren importierten Wallets wird pro Wallet abgerechnet.

## Schritte

### 1. Seite zum Anlegen der Liquidität öffnen

Öffne die Seite: [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="Liquidität anlegen"><figcaption><p>Seite zum Anlegen der Liquidität</p></figcaption></figure>

### 2. Wallet vorbereiten

* **Verbundene Wallet**: Nutze einfach die oben rechts verbundene Wallet, kein Schlüssel nötig.
* **Privater Schlüssel/Seed-Phrase**: Im Wallet-Bereich importieren; die Schlüssel dienen nur dem lokalen Signieren und werden nicht hochgeladen.

Nach dem Import zeigt die Seite Wallet-Adresse und TON-Guthaben.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="Wallet vorbereiten"><figcaption><p>Wallet verbinden oder unten Schlüssel/Seed-Phrase importieren</p></figcaption></figure>

### 3. DEX wählen

Prüfe unter „DEX-Auswahl“ **STON.fi**. Aktuell wird nur STON.fi unterstützt, weitere DEX sind in Vorbereitung.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="DEX wählen"><figcaption><p>Roter Rahmen: STON.fi wählen</p></figcaption></figure>

### 4. Token A und Token B festlegen

* **Token A**: standardmäßig das native TON; trage die TON-Menge für den Pool ein.
* **Token B**: Jetton suchen oder Hauptvertragsadresse einfügen; trage die Token-Menge für den Pool ein.
* Aus beiden Mengen berechnet die Seite den **voraussichtlichen Startpreis** und die **voraussichtlichen LP**.

Das Verhältnis der ersten Einzahlung ist der Startpreis des Pools. Bei 100 TON und 10.000 Token liegt der Startpreis zum Beispiel bei 1 TON = 100 Token.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Token A/B festlegen"><figcaption><p>Roter Rahmen: Token B wählen, dann beide Mengen eintragen</p></figcaption></figure>

### 5. Slippage und Kosten prüfen

* **Slippage (%)**: standardmäßig 1 %; die voraussichtlichen LP werden um diesen Satz reduziert und gelten als Mindest-LP.
* **Gebühr**: 2 TON pro Wallet-Aktion, Gas on-chain extra.
* Prüfe, dass TON und Jetton in der Wallet ausreichen.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="Slippage und Kosten"><figcaption><p>Roter Rahmen: Slippage; darunter die Gebührenhinweise</p></figcaption></figure>

### 6. Liquidität anlegen

Klicke auf „Liquidität anlegen“ und bestätige die Transaktion in der Wallet. Sobald sie on-chain ist, erscheint der Pool bei STON.fi und die LP landen in deiner Wallet.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="Schaltfläche Liquidität anlegen"><figcaption><p>Roter Rahmen: Liquidität anlegen; der Button ist aktiv, sobald Wallet verbunden und alles ausgefüllt ist</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach der Bestätigung zeigt die Seite Pool-Daten und LP-Menge – der Pool ist angelegt; prüfe das bei STON.fi oder im TON-Block-Explorer.
* Den Startpreis bestimmt das Verhältnis der ersten Einzahlung. Danach ändern Liquidität hinzufügen/entfernen und Trades das Pool-Verhältnis, den Preis direkt setzen kannst du nicht.
* Plattformgebühr 2 TON pro Wallet-Aktion, Gas on-chain extra; bei mehreren importierten Wallets wird pro Wallet abgerechnet.
* Prüfe vor dem Anlegen Token-Vertragsadresse und Mengen – die Assets im Pool sind danach anteilig gebunden und nur über „Liquidität entfernen“ wieder frei.

## FAQ

### F: Wie wird der Startpreis festgelegt?

**A:** Durch das Mengenverhältnis der ersten Einzahlung. Bei 100 TON und 10.000 Token liegt der Startpreis bei 1 TON = 100 Token.

### F: Was kostet das Anlegen eines Pools?

**A:** 2 TON Plattformgebühr pro Wallet-Aktion, Gas on-chain extra – maßgeblich ist der Betrag auf der Bestätigungsseite der Wallet.

### F: Wo ist der Unterschied zur Pool-Erstellung direkt bei STON.fi?

**A:** Hier sind Token-Auswahl, Mengen, Startpreisberechnung und LP auf einer Seite gebündelt, und du kannst Wallets importieren und im Batch arbeiten; dafür fallen 2 TON pro Wallet-Aktion an. Direkt bei STON.fi zahlst du diese Gebühr nicht, hast aber mehr Einzelschritte.

### F: Kann ich den Startpreis nach dem Anlegen ändern?

**A:** Nicht direkt. Der Preis ergibt sich aus dem aktuellen Verhältnis der beiden Pool-Seiten; ändern lässt er sich nur über Liquidität hinzufügen/entfernen und Trades.

### F: Werden andere DEX unterstützt?

**A:** Aktuell nur STON.fi, weitere DEX sind in Vorbereitung.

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
