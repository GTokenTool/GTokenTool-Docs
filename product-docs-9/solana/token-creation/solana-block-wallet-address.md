---
description: Mit dem Freeze-Recht einzelne oder viele Holder-Konten einfrieren und wieder auftauen.
---

# Konten auf Solana einfrieren

Mit dem Einfrieren kann ein Team, das das Freeze-Recht (Freeze Authority) hält, die Token-Konten einzelner Nutzer sperren. Ein gesperrtes Konto kann den Token weder empfangen noch senden – das on-chain Gegenstück zu einer Sperre. Auftauen ist jederzeit möglich. Unterstützt werden SPL- und Token-2022-Token.

Typische Fälle: nach einem Hack oder Diebstahl die betroffenen Bestände sperren, damit sie nicht weiterwandern; aggressive Nutzer oder Bots vom Projekt-Token fernhalten. Das Tool arbeitet mit einer einzelnen Adresse oder filtert erst Holder-Konten und arbeitet sie dann im Batch ab.

## Vorbereitung

1. Das Freeze-Recht wurde beim Erstellen behalten, und das verbundene Wallet ist die Freeze-Adresse. Ist das Recht aufgegeben, steht die Funktion nicht zur Verfügung.
2. Die Zieladresse zum Einfrieren (oder Auftauen): entweder eine Holder-Wallet-Adresse oder eine Token-Konto-Adresse.
3. Genug SOL im Wallet für Gebühr und Netzwerkgebühr. Rechts unter „Vorgangsübersicht“ stehen die Kosten (im Screenshot 0,05 SOL für ein einzelnes Einfrieren, 0,0001 SOL pro Adresse im Batch; maßgeblich ist die Anzeige auf der Seite).

## Schritte

### 1. Seite „Konten einfrieren“ öffnen und Wallet verbinden

Öffne die Seite: [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

Verbinde das Wallet und wähle als Netzwerk **Main** (Mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Wallet verbinden und Netzwerk wählen</p></figcaption></figure>

### 2. Vorgehen wählen: einzeln einfrieren / auftauen

Oben auf der Seite gibt es zwei Wege: „Einfrieren / Auftauen“ für eine einzelne Adresse und „Batch einfrieren / auftauen“, um erst Holder-Adressen zu filtern und dann gesammelt zu arbeiten (siehe Schritt 4).

Für eine einzelne Adresse klickst du auf „Einfrieren / Auftauen“. Damit sperrst du ein Holder-Wallet oder ein Token-Konto – das gesperrte Konto kann den Token weder empfangen noch senden.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Einzeln einfrieren</p></figcaption></figure>

### 3. Adresse eintragen und „Einfrieren“ oder „Auftauen“ ausführen

Trage zuerst unter „Token-Adresse“ die Token-Adresse ein. Nach dem Laden zeigt die „Vorgangsübersicht“ rechts die Freeze-Adresse und ob das aktuelle Wallet das Recht hält (weiter geht es nur bei „Aktuelles Wallet hat das Recht“).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Token-Adresse eingeben</p></figcaption></figure>

Dann unter „Zieladresse“ der Reihe nach:

1. **Adresstyp**: „Holder-Wallet-Adresse“ oder „Token-Konto-Adresse“.
2. **Adresse**: die Adresse, um die es geht.
3. **Aktion**: „Einfrieren“ oder „Auftauen“.

Danach zeigt die Übersicht rechts Token-Symbol, Bestand der Zieladresse und Sperrstatus. Prüfe das und klicke auf den Button rechts; bestätige die Transaktion im Wallet.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Adresstyp wählen, Adresse eingeben, Aktion wählen</p></figcaption></figure>

### 4. Batch einfrieren / auftauen

Willst du mehrere Adressen auf einmal bearbeiten, klicke auf „Batch einfrieren / auftauen“. Zuerst werden Holder-Adressen gefiltert, dann werden die ausgewählten Konten gesammelt gesperrt oder freigegeben.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Batch einfrieren</p></figcaption></figure>

**① Token-Adresse eingeben**: wie beim Einzelvorgang.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Token-Adresse eingeben</p></figcaption></figure>

**② Adresstyp und Aktion wählen**: Adresstyp „Holder-Wallet-Adresse“ oder „Holder-Konto-Adresse“, Aktion „Einfrieren“ oder „Auftauen“.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Adresstyp und Aktion wählen</p></figcaption></figure>

**③ Filter setzen (optional)**: „Bestandswert“ (≥ wie viel SOL) und „Token-Bestand“ (≥ wie viel). Der Bestandswert wird zum aktuellen Kurs in Token-Menge umgerechnet; sind beide Felder gefüllt, bleiben Adressen erhalten, die eine der beiden Bedingungen erfüllen.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Bestandswert und Token-Bestand sind optional</p></figcaption></figure>

**④ Whitelist eintragen (optional)**: eine Wallet-Adresse pro Zeile. Adressen auf der Whitelist werden nicht eingefroren.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>Whitelist (Ausnahmen)</p></figcaption></figure>

**⑤ Sperrliste erzeugen**: Klicke auf „Holder-Wallet-Adressen abfragen“; passende Adressen landen auf der „Sperrliste“, samt Anzahl. Geh die Liste durch, starte dann den Batch und bestätige im Wallet.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>Holder-Wallet-Adressen abfragen und Sperrliste erzeugen</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach dem Vorgang kannst du die Adresse im Einzelvorgang erneut eintragen und rechts den „Sperrstatus“ prüfen.
* Das Einfrieren betrifft nur die gesperrten Konten, nicht den Umlauf des Tokens insgesamt.
* Prüfe Sperr- und Whitelist vor dem Batch genau, damit keine normalen Nutzer gesperrt werden. Ein versehentlich gesperrtes Konto lässt sich mit „Auftauen“ wieder öffnen.

## FAQ

### F: Was bedeutet Sperren (Einfrieren)?

**A:** Ein Konto wird vorübergehend daran gehindert, den Token zu empfangen oder zu senden. Solange es gesperrt ist, sind Empfang, Ausgang und Handel blockiert – bis zum Auftauen.

### F: Wer darf Konten einfrieren?

**A:** Nur ein Wallet, das das Freeze-Recht des Tokens hält.

### F: Kann ein gesperrtes Konto noch Token empfangen?

**A:** Nein. Ein gesperrtes Konto kann den Token weder empfangen noch senden.

### F: Wie tauche ich ein Konto wieder auf?

**A:** Das Wallet mit dem Freeze-Recht kann auf dieser Seite jederzeit auftauen, indem du als Aktion „Auftauen“ wählst.

### F: Beeinträchtigt das Einfrieren den normalen Umlauf des Tokens?

**A:** Nur die gesperrten Konten sind betroffen, der Umlauf insgesamt nicht.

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
