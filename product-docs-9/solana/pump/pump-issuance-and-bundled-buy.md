---
description: "Token auf Pump.fun erstellen und den Erstkauf der neuen Wallet zusammen mit Käufen importierter Wallets in ein einziges Jito-Bundle packen."
---

# PUMP: Token erstellen und im Bundle kaufen

Auf der Seite „Pump: Launch und Kauf“ trägst du die Token-Daten ein und lädst ein Logo hoch. Im selben Jito-Bundle, in dem der pump.fun-Token entsteht, läuft auch der Erstkauf der erstellenden Wallet – und optional der Kauf mehrerer importierter Wallets. Das Bundle wird atomar ausgeführt: alles klappt oder nichts. Ohne verbundene Wallet zeigt der Aktions-Button unten **Connect**; erst nach dem Verbinden erscheinen „Jetzt erstellen“ und die Stufen für das Trinkgeld (Bribe).

## Videotutorial

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)). Prüfe in der Kopfleiste, dass das Netzwerk **Solana Mainnet** ist.
2. Genug SOL in der erstellenden Wallet für: den Erstkauf über „Kaufmenge“ der erstellenden Wallet, die Servicegebühr der Plattform, das Jito-Trinkgeld (nach dem Verbinden einstellbar), Netzwerkgebühren und optional „Token-Vertrag vorab erstellen“ (0,08 SOL).
3. Token-Name, Kürzel, Beschreibung und Logo (empfohlen 256×256, png / jpg / jpeg / gif).
4. Wenn du „Importierte Wallets bevorzugt kaufen lassen“ aktivierst, halte zusätzlich die importierten Wallets und deren Kaufbeträge bereit. Klebe private Schlüssel nie in Chats oder Dokumente.
5. **Gebühren (maßgeblich ist die aktuelle Anzeige auf der Seite)**: Im Ausgabebereich steht **0,02 SOL pro Adresse**, gezahlt von der erstellenden Wallet. Der Leitfaden auf derselben Seite nennt zusätzlich VIP 0,001; mit „Launch und Migration mit Kauf“ gilt ein Pauschalpreis von 0,1 SOL. Das „Adresslimit pro Vorgang“ im Leitfaden nennt bei Pump maximal 16 importierte Adressen und bei LetsBonk 12, der Ausgabebereich des Formulars dagegen „maximal 12 Adressen“. Wenn sich beides widerspricht, gilt, was die Seite in dem Moment tatsächlich anzeigt.

## Schritte

### 1. Seite „Pump: Launch und Kauf“ öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

Der Seitentitel lautet „Pump: Launch und Kauf“. Klicke oben rechts auf **Connect**, verbinde deine Wallet und prüfe, dass das Netzwerk **Solana Mainnet** ist. Die Sprachumschaltung zeigt die chinesische Oberfläche.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Ganze Seite „Pump: Launch und Kauf“ ohne verbundene Wallet"><figcaption><p>Ganze Seite ohne Verbindung: Token-Daten, Token-Icon, Funktionsoptionen, Kaufparameter anderer Wallets, Token-Vertrag und Ausgabebereich; der Ausgabe-Button ist Connect</p></figcaption></figure>

### 2. Token-Daten eintragen und Währung wählen

Trage unter „Token-Daten“ ein:

* **Vollständiger Token-Name**
* **Token-Kürzel**
* **Kaufmenge (SOL)**: Das ist der Erstkauf der erstellenden Wallet im Launch-Deal. Laut Seitentext landen bei pump alle Token aus der Ausgabe in der Liquidität; du kannst einen kleinen Teil bevorzugt kaufen. Die Launch-Wallet braucht dafür ein passendes Guthaben.
* **Beschreibung**
* **Währung für den Verkauf**: SOL oder USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Felder für Token-Daten"><figcaption><p>Vollständigen Namen, Kürzel und Kaufmenge eintragen und SOL oder USDC als Währung wählen</p></figcaption></figure>

### 3. Token-Icon hochladen

Ziehe das Logo unter „Token-Icon“ hinein oder klicke zum Hochladen. Empfohlen sind 256×256 Pixel; unterstützt werden png, jpg, jpeg und gif. Falls der Upload scheitert, versuche es mit einem anderen Netzwerk.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Leerer Upload-Bereich für das Token-Icon"><figcaption><p>Upload-Bereich für das Token-Icon: hineinziehen oder klicken, empfohlen 256×256</p></figcaption></figure>

### 4. Funktionsoptionen nach Bedarf aktivieren

Unter „Funktionsoptionen“ kannst du umschalten (standardmäßig aus):

* **Kontaktangaben hinzufügen (optional)**
* **Chaos-Modus**
* **Belohnungen für Holder**
* **Launch und Migration mit Kauf**

Beim ersten Einsatz lass die letzten drei Optionen besser aus, bis du Gebühren und Erstkauf-Anforderungen verstanden hast. Nach dem Aktivieren von „Kontaktangaben hinzufügen“ kannst du Website, Telegram, Twitter und weitere Felder ausfüllen.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="Funktionsoptionen, alle Schalter aus"><figcaption><p>Funktionsoptionen: Kontaktangaben hinzufügen, Chaos-Modus, Belohnungen für Holder, Launch und Migration mit Kauf</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="Leere Felder nach dem Aufklappen von „Kontaktangaben hinzufügen“"><figcaption><p>Nach dem Aktivieren von „Kontaktangaben hinzufügen“ kannst du Website, Telegram und Twitter ausfüllen (optional)</p></figcaption></figure>

### 5. (Optional) Importierte Wallets bevorzugt kaufen lassen

Aktiviere unter „Kaufparameter für andere Wallets“ die Option „Importierte Wallets bevorzugt kaufen lassen“ und füge wie auf der Seite beschrieben die importierten Wallets samt ihrer Kaufbeträge hinzu. Die Servicegebühr zahlt die erstellende Wallet.

{% hint style="warning" %}
Importierte private Schlüssel werden nur lokal im Browser zum Signieren verwendet. Gib private Schlüssel niemals weiter und zeige sie nicht in Tutorial-Screenshots oder Chats. Fülle bei jedem importierten Wallet den Kaufbetrag nicht bis zum letzten SOL aus, sondern lass Netzwerkgebühren frei.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="Schalter „Importierte Wallets bevorzugt kaufen lassen“ aus"><figcaption><p>Parameterbereich bei ausgeschalteter Option „Importierte Wallets bevorzugt kaufen lassen“; bei Bedarf einschalten und wie angezeigt importieren</p></figcaption></figure>

### 6. Gebühren und Token-Vertrag prüfen, dann erstellen

Unter „Token-Vertrag“ kannst du „Token-Vertrag vorab erstellen (0,08 SOL)“ wählen. Der Ausgabebereich sagt: maximal 12 Adressen, alle Servicegebühren zahlt die erstellende Wallet, 0,02 SOL pro Adresse.

Ohne Verbindung zeigt der Ausgabe-Button **Connect**. Nach dem Verbinden wählst du wie unter „So geht's“ beschrieben eine Stufe für das Trinkgeld (Beispiele im Leitfaden: 0,0001 / 0,0003 / 0,0008 oder frei), prüfst die gesamte Konfiguration, klickst auf „Jetzt erstellen“ und bestätigst die Signatur in der Wallet. Das Ergebnis-Popup zeigt unter anderem die Vertragsadresse (dieses Tutorial zeigt keine Screenshots signierter Ergebnisse).

Das Adresslimit im Leitfaden derselben Seite kann von „maximal 12 Adressen“ im Formular abweichen; maßgeblich ist der Text, den die Seite vor dem Absenden tatsächlich anzeigt.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="Gebühren im Ausgabebereich und Leitfaden auf der Seite"><figcaption><p>Gebührenhinweise im Ausgabebereich und Angaben zu Adresslimit und Servicegebühr im Leitfaden „So kaufst du auf pump.fun im Bundle“ auf derselben Seite</p></figcaption></figure>

## Ergebnis und Hinweise

* Erstellung und Käufe gehen als ein Jito-Bundle raus: entweder das ganze Paket landet on-chain oder gar nichts. Laut Leitfaden entstehen bei einem Fehlschlag keine Kosten für Erstellung, Käufe, Servicegebühr und Trinkgeld.
* Speichere die Vertragsadresse aus dem Ergebnis; du kannst sie auf Solscan oder Pump.fun prüfen.
* Aufgegebene oder festgeschriebene Metadaten (Name, Kürzel usw.) lassen sich nach der Erstellung kaum noch ändern – prüfe alles vor dem Absenden.
* „Chaos-Modus“, „Belohnungen für Holder“ und „Launch und Migration mit Kauf“ verändern Gebühren und Erstkauf-Anforderungen. Lies die Hinweise auf der Seite, bevor du sie einschaltest.

## FAQ

### F: Kaufen die anderen Wallets gleichzeitig?

**A:** Ja. Erstellung des Tokens, Erstkauf der erstellenden Wallet, Servicegebühr und Trinkgeld werden im selben Bundle übermittelt; die Kaufaufträge der importierten Wallets folgen direkt danach. Laut Seite wird das Bundle parallel an mehrere Jito-Block-Engines geschickt.

### F: Wie viele Adressen passen in einen Launch?

**A:** Der Ausgabebereich des Formulars sagt „maximal 12 Adressen“. Der Leitfaden derselben Seite nennt bei Pump maximal 16 importierte Adressen und bei LetsBonk 12. Maßgeblich ist, was die Seite beim Ausführen anzeigt – überschreite das dort genannte Limit nicht.

### F: Wie wird die Servicegebühr berechnet und wer zahlt sie?

**A:** Der Ausgabebereich zeigt 0,02 SOL pro Adresse, gezahlt von der erstellenden Wallet. Die FAQ auf derselben Seite nennt zusätzlich VIP 0,001; mit „Launch und Migration mit Kauf“ gilt ein Pauschalpreis von 0,1 SOL; die Vorab-Erstellung des Vertrags kostet weitere 0,08 SOL.

### F: Was ist die „Kaufmenge“ bei der Erstellung?

**A:** Das ist der Erstkauf der erstellenden Wallet. Ihr Guthaben muss Erstkauf, Servicegebühr, Jito-Trinkgeld und Netzwerkgebühren abdecken.

### F: Fallen bei einem fehlgeschlagenen Bundle Gebühren an?

**A:** Laut Leitfaden auf der Seite läuft das Bundle atomar: Ohne On-Chain-Bestätigung entstehen weder Erstellung noch Käufe noch Servicegebühr oder Trinkgeld.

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
