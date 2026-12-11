---
description: "Im Modus „Wallets im Batch importieren“ der Miete-Seite Konten mehrerer Wallets schließen und Miete zurückholen; Servicegebühr 5 %."
---

# Miete im Batch zurückholen

Das Zurückholen der Miete im Batch ist ein anderer Tab **desselben Tools** wie „Aktuelles Wallet“. Der Batch-Einstieg führt zu:

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery` leitet ebenfalls auf diese Adresse um.)

In diesem Modus importierst du private Schlüssel mehrerer Wallets und schließt ungenutzte Konten in einem Durchgang. Die Servicegebühr bleibt **5 %** des zurückgeholten Betrags. Laut Seite braucht jede Adresse etwa **0,00001 GAS** und ein Guthaben über **0,001 SOL**, damit zurückgeholt werden kann; **empfohlen wird ein Zahler-Wallet**, das das GAS übernimmt. **USDC wird nicht zurückgeholt.**

## Videotutorial

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) zum Verbinden und (optional) als Zahler für das Gas.
2. Die Liste der privaten Schlüssel der Wallets, aus denen Miete zurückgeholt wird (einer pro Zeile), oder eine Datei zum Hochladen.
3. Ein Zahler-Wallet oder genug SOL in den einzelnen Wallets (Zahler empfohlen).
4. Netzwerk **Solana Mainnet** wählen. Demo-Screenshots sind eventuell nicht wirklich verbunden – wähle in der Praxis Mainnet.

## Schritte

### 1. Batch-Modus öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

Prüfe, dass du im Tab „Wallets im Batch importieren“ bist; der Titel bleibt „Konten schließen und Solana-Miete zurückholen“, der Untertitel beschreibt das Schließen ungenutzter Konten und das Zurückholen der Miete im Batch.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Formular für Miete im Batch"><figcaption><p>Wallets im Batch importieren: Servicegebühr, Import und Schließen aller Konten</p></figcaption></figure>

Du kannst auch über die Seite [Miete zurückholen](rent-withdrawal.md) per Tab-Wechsel hineingehen.

### 2. Wallets importieren

Klicke auf „Wallet importieren“ und wähle „Lokaler Wallet-Helfer“ oder „Manuell importieren“. Beim manuellen Import fügst du die Schlüssel zeilenweise ein oder lädst eine Datei hoch; das System entfernt Duplikate. Optional speicherst du sie zugleich im lokalen Wallet-Helfer.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Dialog für den Batch-Import"><figcaption><p>Import-Dialog (ein privater Schlüssel pro Zeile)</p></figcaption></figure>

{% hint style="warning" %}
Private Schlüssel dienen nur der lokalen Signatur. Nach Funktionen mit privaten Schlüsseln solltest du die Wallets zeitnah wechseln; Sicherheit ist keine Bequemlichkeitsfrage.
{% endhint %}

Nach dem Import siehst du: Wallet-Adresse, alle Konten, leere Konten, zurückholbares SOL, Status und Guthaben. Mit „Wallets aktualisieren“ startest du die Suche neu.

### 3. Umfang festlegen

Standardmäßig werden leere Konten bearbeitet. Mit „Alle Konten schließen“ schließt du alle gefundenen Konten – **bei nicht leeren Konten werden die enthaltenen Token vorher verbrannt**, nicht nur leere Konten. Aktiviere die Option erst, wenn sicher nichts mehr von Wert darin liegt.

### 4. Gas-Zahler und Empfangsadresse (empfohlen)

Aktiviere „Gas vom Zahler (empfohlen)“ und lass ein Wallet mit ausreichendem Guthaben das nötige GAS für alle Adressen zahlen.

Über „Empfangsadresse“ lassen sich die zurückgeholten SOL auf eine bestimmte Adresse leiten; ohne Angabe gehen sie an das jeweilige Konto zurück. „Aktuelles Wallet“ ist ebenfalls wählbar.

### 5. Zurückholen bestätigen

Prüfe die Zusammenfassung (Anzahl aller Konten, zurückholbares SOL, Anzahl der gewählten Konten usw.), klicke auf „Zurückholen“ und schließe die Signatur ab. Prüfe danach mit „Wallets aktualisieren“ den Status.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Wallet-Liste im Batch"><figcaption><p>Wallet-Liste: Adresse, Kontenanzahl, zurückholbares SOL und Status</p></figcaption></figure>

{% hint style="danger" %}
1. Das Schließen nicht leerer Konten verbrennt Token/NFTs – unumkehrbar.
2. Der zurückgeholte Betrag hängt nicht von der Zahl der Token im Konto ab, sondern nur von der Miete des geschlossenen Kontos.
3. Schätzung und tatsächlicher Betrag können leicht abweichen.
4. Jede Adresse braucht etwa 0,00001 GAS und ein Guthaben über 0,001 SOL; Zahler empfohlen.
5. USDC wird nicht zurückgeholt.
{% endhint %}

## Ergebnis und Hinweise

* Der Status aktualisiert sich und das SOL kommt an (auf der ursprünglichen oder der angegebenen Adresse); prüfbar auf [Solscan](https://solscan.io).
* Die Servicegebühr beträgt 5 %; maßgeblich ist die Zeile „Gebühr“ auf der Seite.
* Die Logik zum Schließen der Konten ist dieselbe wie im Modus „Aktuelles Wallet“, nur mit mehreren privaten Schlüsseln im Batch.

## FAQ

### F: Kann ich die Miete aller Wallets auf einer Adresse sammeln?

**A:** Ja. Trage die „Empfangsadresse“ ein; ohne Angabe geht die Miete an das jeweilige Konto zurück.

### F: Lässt sich die Miete auch aus Wallets ohne SOL zurückholen?

**A:** Ja, wenn „Gas vom Zahler“ aktiv ist und das Zahler-Wallet die Netzwerkgebühren übernimmt. Achte auf genug Guthaben im Zahler-Wallet.

### F: Worin unterscheidet sich das vom Modus „Aktuelles Wallet“?

**A:** Es sind zwei Tabs derselben Seite. „Aktuelles Wallet“ bearbeitet die verbundene Wallet; der Batch-Modus importiert mehrere private Schlüssel und erledigt alles in einem Durchgang.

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
