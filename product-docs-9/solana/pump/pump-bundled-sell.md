---
description: "Pump.fun-Positionen mit mehreren Wallets im selben Block gebündelt verkaufen."
---

# Pump: Ein-Klick-Verkauf

„Mehrere Wallets im Batch verkaufen“ fasst Verkaufsaufträge von bis zu etwa 34 Adressen zu einer gebündelten Ausführung zusammen, damit möglichst viele Verkäufe in einem Block landen. Die Seite zeigt eine Servicegebühr von **0,005 SOL pro Wallet** (Mitglieder 0,001 SOL). Wer das Jito- bzw. Bribe-Trinkgeld zahlt, beschreiben die Gebührenhinweise im Formular und die Einleitung bzw. der Leitfaden am Seitenanfang nicht ganz einheitlich – maßgeblich ist, was die Seite vor dem Absenden anzeigt (siehe Schritte und FAQ unten).

## Videotutorial

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Vorbereitung

1. Rechner oder Smartphone mit installierter Solana-Wallet ([Phantom Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Die Vertragsadresse des Tokens, den du verkaufen willst, und die Wallets, die diesen Token halten.
3. Jede am Verkauf beteiligte Wallet braucht etwas SOL für Netzwerkgebühren; laut Seite wird die Servicegebühr einmalig vom ersten Wallet abgezogen.
4. **Gebühren (maßgeblich ist die aktuelle Anzeige auf der Seite)**: Servicegebühr **0,005 SOL pro Wallet** (Mitglieder 0,001 SOL); Stufen für das Bribe-Trinkgeld standardmäßig **0,0001** / schnell **0,0003** / sehr schnell **0,0008** SOL, auch frei wählbar. Der Leitfaden nennt maximal **34** Adressen pro Vorgang.

## Schritte

### 1. Seite „Mehrere Wallets im Batch verkaufen“ öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

Der Seitentitel lautet „Mehrere Wallets im Batch verkaufen“. Klicke auf **Connect**, verbinde die Wallet und prüfe **Solana Mainnet**. Diese Seite hat kein Dropdown für DEX oder Pooltyp; PUMP / SEL usw. in der Kopfleiste sind statische Kennzeichnungen.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Ganze Seite „Mehrere Wallets im Batch verkaufen“ ohne verbundene Wallet"><figcaption><p>Ganze Seite ohne Verbindung: Token-Adresse, Wallet-Liste und Beschleunigungs-Trinkgeld; der Aktions-Button ist Connect</p></figcaption></figure>

### 2. Token-Adresse eingeben

Trage unter „01 Token-Adresse“ den Token ein, den du verkaufen willst – der Platzhalter lautet „Token-Adresse auswählen oder eingeben“.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Leeres Eingabefeld für die Token-Adresse"><figcaption><p>Unter Token-Adresse den gewünschten Token auswählen oder eingeben</p></figcaption></figure>

### 3. Verkaufs-Wallets importieren

Klicke unter „02 Wallet-Liste“ auf „Wallet importieren“. Daneben stehen „Wallets aktualisieren“, „Alle löschen“, „Überweisen“ und „Einsammeln“ bereit. Der Leerzustand meldet: Noch keine Wallets importiert, zum Hinzufügen auf „Wallet importieren“ klicken. Die Tabelle enthält die Spalten #, Adresse, SOL-Guthaben und Aktion.

{% hint style="warning" %}
Importiere private Schlüssel ausschließlich über den Import-Bereich der offiziellen Seite und gib sie niemals weiter oder klebe sie in Chats. Klicke nach dem Import zuerst auf „Wallets aktualisieren“, prüfe die Guthaben und fahre dann fort.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Leerzustand der Wallet-Liste"><figcaption><p>Bei leerer Wallet-Liste auf „Wallet importieren“ klicken; verfügbar sind Wallets aktualisieren, Alle löschen, Überweisen und Einsammeln</p></figcaption></figure>

### 4. Gebühren prüfen und Bribe-Trinkgeld festlegen

Die Gebührenhinweise in der Wallet-Liste sagen:

* Servicegebühr: 0,005 SOL pro Wallet (Mitglieder 0,001 SOL), für alle Wallets zusammen einmalig vom **ersten Wallet** abgezogen.
* Bribe-Trinkgeld: pro Einreichung nur einmal fällig, unabhängig von der Zahl der Wallets; laut Hinweis ebenfalls vom **ersten Wallet** abgezogen.
* Netzwerkgebühr: fällt pro Transaktion separat an, gezahlt von dem Wallet, das die Transaktion ausführt.

Wähle unter „03 Beschleunigungs-Trinkgeld“ **Standard 0,0001** / **Schnell 0,0003** / **Sehr schnell 0,0008** oder gib ein eigenes Trinkgeld ein. Ohne Verbindung zeigt der untere Button **Connect**; nach dem Verbinden und Anhaken der Wallets führst du den Verkauf über den Button auf der Seite aus und bestätigst in der Wallet (dieses Tutorial enthält keinen Screenshot eines erfolgreichen Ergebnisses).

Einleitung und Leitfaden am Seitenanfang nennen in der Zeile „Wer trägt die Gebühren“ außerdem: Die erste Adresse zahlt die Servicegebühr, **die letzte Adresse zahlt das Jito-Trinkgeld**. Das widerspricht der Angabe im Formular, dass auch das Bribe-Trinkgeld vom ersten Wallet abgezogen wird. Lies beide Hinweise und richte dich nach dem Text, den die Seite vor dem Absenden tatsächlich anzeigt.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Gebührenhinweise und Beschleunigungs-Trinkgeld"><figcaption><p>Servicegebühr, Bribe-Trinkgeld und Netzwerkgebühr prüfen und eine Stufe für das Beschleunigungs-Trinkgeld wählen</p></figcaption></figure>

## Ergebnis und Hinweise

* Der Bundle-Verkauf soll erreichen, dass mehrere Verkaufsaufträge möglichst denselben Preis vor dem Verkauf nutzen; es sind trotzdem echte On-Chain-Transaktionen – teste zuerst mit kleinen Beträgen.
* Stelle sicher, dass das erste Wallet genug SOL für die Servicegebühr hat (und für das Bribe-Trinkgeld, falls es laut Formular dort abgezogen wird).
* Jedes Wallet muss weiterhin eigenes SOL für Netzwerkgebühren behalten.
* Diese Seite hat kein DEX-Dropdown; liegt der Token nicht mehr auf der pump.fun-Bonding-Curve, prüfe zuerst, ob das Tool noch passt.

## FAQ

### F: Warum gebündelt verkaufen statt einzeln?

**A:** Auf der Bonding-Curve drückt jeder Verkauf den Preis; nacheinander verkaufte Positionen werden also immer schlechter. Der Bundle-Verkauf soll die Aufträge möglichst gemeinsam ausführen.

### F: Wer zahlt Servicegebühr und Trinkgeld?

**A:** Laut Gebührenfeld im Formular werden Servicegebühr und Bribe-Trinkgeld vom ersten Wallet abgezogen; die Netzwerkgebühr zahlt das Wallet, das die jeweilige Transaktion ausführt. Einleitung und Leitfaden am Seitenanfang nennen dagegen „die letzte Adresse zahlt das Jito-Trinkgeld“. Weichen die Angaben voneinander ab, gilt die Anzeige vor dem Absenden – und alle betroffenen Wallets sollten genug SOL behalten.

### F: Wie viele Adressen sind maximal möglich?

**A:** Laut Leitfaden auf der Seite bis zu 34 Adressen pro gebündelter Ausführung.

### F: Braucht jedes Wallet SOL?

**A:** Ja. Jede Adresse zahlt ihre Netzwerkgebühr aus eigenem Guthaben, auch wenn die Servicegebühr von der ersten Adresse getragen wird.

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
