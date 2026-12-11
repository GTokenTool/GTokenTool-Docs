---
description: "SUI im Batch einsammeln: Assets aus mehreren Wallets auf eine Adresse holen."
---

# SUI im Batch einsammeln

Der Modus „viele an einen“ im Sui-Verteil-Tool bringt Assets aus **mehreren Wallets** auf **eine Zieladresse**. Private Schlüssel der Quell-Wallets importieren, Zieladresse eintragen, und der Batch läuft – ideal, um SUI oder Token aus verstreuten Wallets zurückzuholen.

Die Plattformgebühr beträgt **0,1 SUI pro Quell-Wallet**, Netzwerk-Gas kommt extra. Jedes Quell-Wallet braucht mindestens 0,102 SUI (0,1 Gebühr + 0,002 Gas-Reserve); Wallets darunter werden übersprungen.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Die privaten Schlüssel der Wallets, aus denen du einsammelst (einen pro Zeile).
3. Die Zieladresse (dorthin gehen die Assets aller Quell-Wallets).
4. In jedem Quell-Wallet etwas SUI für Gas und Gebühr lassen.

## Schritte

### 1. Seite „viele an einen“ öffnen

Batch-Einsammeln: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

Prüfe oben rechts „Mainnet“; alternativ wechselst du rechts unter „Dieses Modul“ aus einem anderen Modus hierher.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token wählen und Zieladresse eintragen

* **Token**: SUI oder den konkreten Token wählen, der eingesammelt werden soll;
* **Zieladresse**: dorthin gehen die Assets aller Wallets;
* **Menge pro Wallet**: leer bedeutet alles; bei nativem SUI wird vorher das Gas abgezogen.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Sammel-Einstellungen"><figcaption><p>Sammel-Einstellungen: Token, Zieladresse, Menge pro Wallet</p></figcaption></figure>

### 3. Gebühr prüfen

Die Gebühr fällt pro Quell-Wallet an (0,1 SUI pro Wallet) und wird mit der jeweiligen Einsammel-Transaktion bezahlt. Die Seite zeigt die geschätzte Gesamtgebühr; Wallets mit zu wenig Guthaben, übersprungene oder fehlgeschlagene Wallets kosten nichts.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Gebühr"><figcaption><p>Gebühr: 0,1 SUI pro Quell-Wallet</p></figcaption></figure>

### 4. Quell-Wallets importieren

Füge unter „Quell-Wallets importieren“ pro Zeile einen privaten Schlüssel ein oder lade eine Datei hoch; unterstützt werden `suiprivkey…`, Base64 und Hex. Die Schlüssel bleiben nur im lokalen Speicher zum Signieren – kein Upload, kein Eintrag im Browser-Speicher.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Quell-Wallets importieren"><figcaption><p>Quell-Wallets importieren: Signatur nur lokal</p></figcaption></figure>

### 5. Einsammeln starten

Klicke auf „Einsammeln starten“; signiert und gesendet wird batchweise lokal. Die Seite zeigt die erkannte Wallet-Zahl und das Ergebnis der Ausführung.

## Ergebnis und Hinweise

* Nach erfolgreichem Einsammeln steigt das Guthaben der Zieladresse und Suiscan findet die Transaktion.
* Die Gebühr beträgt **0,1 SUI pro Quell-Wallet**; jedes Quell-Wallet braucht mindestens 0,102 SUI, darunter wird es übersprungen.
* Natives SUI wird mit simuliertem Echtgas exakt abgezogen – Ziel ist, das Quell-Wallet auf 0 zu bringen.
* Nur Wallets, bei denen die Einsammel-Transaktion tatsächlich gestartet wurde, kosten Gebühr; bei zu wenig Guthaben, übersprungenen oder fehlgeschlagenen Wallets fällt nichts an.
* Private Schlüssel bleiben lokal, trotzdem: dedizierte temporäre Wallets nutzen und erst mit kleinen Beträgen testen.

## FAQ

### F: Steht das Quell-Wallet nach dem Einsammeln auf 0?

**A:** Beim Einsammeln von nativem SUI wird das Gas simuliert und exakt abgezogen – Ziel ist, das Guthaben des Quell-Wallets auf 0 zu bringen.

### F: Warum werden manche Wallets übersprungen?

**A:** Liegt das Guthaben unter 0,102 SUI (Gebühr + Gas-Reserve), wird das Wallet übersprungen. Guthaben auffüllen und erneut versuchen.

### F: Werden private Schlüssel hochgeladen?

**A:** Nein. Sie bleiben nur im Speicher dieser Seite und dienen dem lokalen Signieren – kein Upload, kein Eintrag im Browser-Speicher.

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
