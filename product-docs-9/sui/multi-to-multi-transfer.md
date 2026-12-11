---
description: "Viele-zu-viele-Transfer auf Sui: Sende-Wallets und Empfängeradressen frei kombinieren."
---

# Viele-zu-viele-Transfer auf Sui

Der Modus „viele an viele“ im Sui-Verteil-Tool kombiniert **mehrere Sende-Wallets mit mehreren Empfängeradressen** frei: einheitlicher Betrag, individuelle Beträge pro Empfänger oder das komplette verfügbare Guthaben jeder Sende-Wallet. Ideal für Projektteams, die mehrere Wallet- und Adressgruppen parallel bespielen.

Die Plattformgebühr richtet sich nach der Anzeige auf der Seite, Netzwerk-Gas kommt extra.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Die privaten Schlüssel der Sende-Wallets (einer pro Zeile, nur Ed25519-Sui-Schlüssel).
3. Die Liste der Empfängeradressen (eine pro Zeile, Duplikate werden automatisch entfernt).
4. In jeder Sende-Wallet etwas SUI für Gas lassen.

## Schritte

### 1. Seite „viele an viele“ öffnen

Viele-zu-viele-Transfer: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

Prüfe oben rechts „Mainnet“; du kannst auch rechts unter „Dieses Modul“ hierher wechseln. Die Seite führt in drei Schritten: „Vorbereiten → Bestätigen → Batch senden“.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token und Betragsmodus wählen

* **Token**: SUI oder den konkreten Token wählen, der gesendet werden soll;
* **Betragsmodus**:
  * **Fester Betrag**: jede Empfängeradresse bekommt denselben Betrag;
  * **Individueller Betrag**: pro Empfängeradresse einen eigenen Betrag festlegen;
  * **Gesamtes Guthaben verwenden**: das verfügbare Guthaben der Sende-Wallet wird komplett übertragen.

### 3. Sende-Wallets und Empfängeradressen eintragen

* **Sende-Wallets (private Schlüssel)**: pro Zeile einen Schlüssel einfügen oder eine Datei hochladen; nur Ed25519-Sui-Schlüssel;
* **Empfängeradressen**: pro Zeile eine Adresse oder eine Datei hochladen; Duplikate werden automatisch entfernt.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Viele-zu-viele-Einstellungen"><figcaption><p>Betragsmodus, Sende-Wallets und Empfängeradressen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Mengen und Senden"><figcaption><p>Menge pro Empfängeradresse, Guthabenabfrage und Zuordnung</p></figcaption></figure>

### 4. Menge pro Empfängeradresse festlegen

Trage unter „Menge pro Empfängeradresse“ ein, wie viel jede Sende-Wallet an jede Empfängeradresse schickt (Modus „fester Betrag“).

### 5. Guthaben abfragen und senden

Klicke auf „Guthaben abfragen“, prüfe Guthaben der Sende-Wallets und die Zuordnung, dann weiter mit „Bestätigen → Batch senden“ und bestätige in der Wallet Transaktion für Transaktion.

## Ergebnis und Hinweise

* Nach dem Senden kannst du jede Transaktion in Suiscan prüfen; die Seite zeigt Zuordnung und Ergebnisse.
* Private Schlüssel dienen nur in diesem Browser dem lokalen Signieren und werden nicht hochgeladen; exportiere und sichere sie vor dem Start.
* Reicht das Guthaben einer Sende-Wallet nicht für Gas, können ihre Transaktionen scheitern – auffüllen und erneut versuchen.
* Gebühr und Bündelung richten sich nach der Anzeige auf der Seite, Netzwerk-Gas kommt extra.

## FAQ

### F: Müssen Sende-Wallets und Empfängeradressen gleich viele sein?

**A:** Nein. Beide Seiten lassen sich frei kombinieren; Betragsmodus und „Menge pro Empfängeradresse“ bestimmen die Zuordnung.

### F: Welche Formate haben die privaten Schlüssel?

**A:** Nur Ed25519-Sui-Schlüssel (einer pro Zeile); du kannst sie aus der Wallet exportieren und einfügen oder eine Datei hochladen.

### F: Können Adressen doppelt vorkommen?

**A:** Empfängeradressen werden automatisch dedupliziert – du musst nichts manuell bereinigen.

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
