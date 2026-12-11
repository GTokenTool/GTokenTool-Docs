# TRX und TRC-20 auf Tron einsammeln

Mit dem Sammel-Tool von GTokenTool holst du TRX oder TRC-20 aus mehreren Wallets auf eine Adresse: private Schlüssel der Quell-Wallets einfügen, Ziel und Betrag festlegen, der Rest läuft automatisch – das Tool signiert und sendet Wallet für Wallet.

Die Plattformgebühr beträgt **2 TRX pro eingesammelter Adresse**, die Netzwerk-Energie kommt extra. Hat eine Quelladresse keine Energie, mietet das Tool zuerst **65.000** Energie und sendet dann. Private Schlüssel bleiben nur im Arbeitsspeicher dieser Seite und werden ausschließlich lokal zum Signieren verwendet.

## Videotutorial

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Vorbereitung

1. Eine Zieladresse, die die Assets empfängt.
2. Die privaten Schlüssel der Quell-Wallets, einer pro Zeile. Nutze am besten nur temporäre Wallets fürs Einsammeln und gib nie den Schlüssel deiner Haupt-Wallet an.
3. Jede Quell-Wallet bezahlt ihre Netzwerkgebühr selbst; Adressen, deren Guthaben nicht für die Gebühr reicht, werden als fehlerhaft aufgelistet.
4. Beim Einsammeln von TRC-20 brauchst du die Vertragsadresse des Tokens; beim Einsammeln von TRX bleibt das Feld leer.

## Schritte

### 1. Sammelseite öffnen

Öffne die Seite: [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect)

Für das Einsammeln musst du keine Haupt-Wallet verbinden: Die Assets kommen aus den eingefügten privaten Schlüsseln, die Zieladresse trägst du separat ein.

### 2. Ziel festlegen

* **Token-Vertragsadresse**: Leer lassen, um TRX einzusammeln; TRC-20-Vertragsadresse eintragen, um diesen Token einzusammeln. Beim Einsammeln von TRC-20 wird kein TRX aus der Wallet mitgenommen.
* **Einsammeln nach**: die Adresse, die die Assets empfängt – alle Quell-Wallets senden dorthin.
* **Betrag pro Wallet**: Leer lassen bedeutet **komplettes Guthaben** des jeweiligen Assets; du kannst auch einen festen Betrag eintragen.

Beim Einsammeln von TRX werden Gebühr und Bandbreitenkosten vom Quell-Wallet abgezogen.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Ziel festlegen"><figcaption><p>Zieladresse und Betrag pro Wallet eintragen</p></figcaption></figure>

### 3. Quell-Wallets importieren

Füge die privaten Schlüssel ins Feld ein, einen pro Zeile; Komma oder Leerzeichen als Trenner funktionieren ebenfalls.

Die Schlüssel bleiben nur im Arbeitsspeicher dieser Seite und werden lokal zum Signieren verwendet: kein Upload, kein Eintrag im Browser-Speicher, keine Übertragung an einen Server. Nutze ausschließlich temporäre Wallets fürs Einsammeln und gib nie den Schlüssel deiner Haupt-Wallet an.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Quell-Wallets importieren"><figcaption><p>Ein Schlüssel pro Zeile, signiert wird nur lokal</p></figcaption></figure>

### 4. Kosten und fehlerhafte Adressen prüfen

* **Gebühr**: 2 TRX pro eingesammelter Adresse; die Seite summiert vorab.
* **Netzwerk-Energie**: kommt extra. Hat eine Quelladresse keine Energie, mietet das Tool zuerst 65.000 Energie; beim Einsammeln von TRX geht diese Kosten zulasten des Quell-Wallets.

Adressen, deren Guthaben nicht für die Gebühr reicht, werden zuerst als fehlerhaft aufgelistet und nicht signiert.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Kosten prüfen"><figcaption><p>Gebühr von 2 TRX pro Adresse prüfen, dann auf „Einsammeln starten“ klicken</p></figcaption></figure>

### 5. Einsammeln starten

Klicke auf „Einsammeln starten“ und bestätige die Hinweise. Transaktionen gehen in Batches von 5 raus, Guthaben werden für 4 Adressen parallel abgefragt.

Bleibt „Betrag pro Wallet“ leer, wird das komplette Guthaben übertragen; bei einem festen Betrag sendet jede Quell-Wallet nur diesen Betrag, der Rest bleibt in der Wallet.

{% hint style="warning" %}
Ohne Betragsangabe überträgt das Tool das gesamte Guthaben der Wallets. Probiere es beim ersten Mal mit einer kleinen Wallet aus, prüfe Zieladresse und Betrag – und lege erst dann mit der ganzen Liste los.
{% endhint %}

## Ergebnis und Hinweise

* Gebühr: 2 TRX pro eingesammelter Adresse, Netzwerk-Energie extra.
* Beim Einsammeln von TRC-20 wird kein TRX aus der Wallet mitgenommen; beim Einsammeln von TRX werden Gebühr und Bandbreitenkosten abgezogen.
* „Betrag pro Wallet“ leer bedeutet komplettes Guthaben; bei einem festen Betrag bleibt der Rest in der Quell-Wallet.
* Hat eine Quelladresse keine Energie, werden zuerst 65.000 Energie gemietet; beim Einsammeln von TRX trägt das Quell-Wallet diese Kosten.
* Private Schlüssel werden nur im Arbeitsspeicher der Seite zum Signieren verwendet – kein Upload, kein Eintrag im Browser-Speicher.

## FAQ

### F: Werden private Schlüssel hochgeladen?

**A:** Nein. Sie existieren nur im Arbeitsspeicher der Seite, die Transaktion wird im Browser gebaut und signiert, übertragen wird nur die signierte Transaktion.

### F: Warum sollte ich zuerst mit einer kleinen Adresse testen?

**A:** Beim Einsammeln werden echte Assets anhand der eingefügten Schlüssel bewegt. Mit einer kleinen Adresse siehst du, ob Zieladresse und Betrag stimmen, bevor die ganze Liste dran ist.

### F: Wofür sind die 2 TRX?

**A:** Das ist die Gebühr für eine eingesammelte Adresse. Die Netzwerk-Energie für die Überweisung kommt separat dazu und wird bei fehlender Energie kurzfristig gemietet.

### F: Kann ich etwas Guthaben zurücklassen?

**A:** Ja. Trage unter „Betrag pro Wallet“ einen festen Betrag ein, der Rest bleibt in der Quell-Wallet.

### F: Nimmt das Einsammeln von TRC-20 auch TRX mit?

**A:** Nein. Beim Einsammeln von TRC-20 wird nur dieser Token bewegt; erst beim Einsammeln von TRX geht es an das TRX in der Wallet.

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
