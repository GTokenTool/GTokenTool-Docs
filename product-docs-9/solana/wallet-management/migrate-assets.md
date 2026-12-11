---
description: "Token aus der aktuellen oder aus importierten Wallets auf eine Zieladresse migrieren; Servicegebühr etwa 0,001 SOL pro Wallet."
---

# Vermögen migrieren

Das Tool **Wallet-Vermögen migrieren** von GTokenTool überträgt Token aus Quell-Wallets auf eine Zieladresse. Unterstützt werden **einzelne Wallets** (die aktuell verbundene) und **mehrere Wallets** (nach Import im Batch). Praktisch bei Wallet-Wechsel, zum Einsammeln oder zur Risikotrennung.

Die Seite zeigt vorübergehend anfallende Gebühren: **etwa 0,001 SOL pro Wallet** (die Hilfe erklärt 0,001 SOL pro migriertem Token-Konto, die Seite schätzt 0,001 SOL pro Wallet). Hat der Empfänger noch kein Token-Konto, zahlt der Sender zusätzlich etwa **0,00204 SOL** Miete pro Konto. Dieses Tool **schließt keine** leeren Token-Konten und **erstattet keine** Miete.

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Genug SOL in der Quell-Wallet: für Servicegebühr, Netzwerkgebühren und die Miete neuer Token-Konten beim Empfänger.
3. Die exakte Empfangsadresse (mehrfach prüfen, On-Chain-Überweisungen sind unumkehrbar).
4. Netzwerk **Solana Mainnet** wählen. Demo-Screenshots können „Connect“ ohne echte Verbindung zeigen – verbinde in der Praxis die Wallet und wähle Mainnet.

## Schritte

### 1. Migrationsseite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

Wähle oben rechts **Solana Mainnet** und klicke auf „Connect“, um die Wallet zu verbinden.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Asset-Migration für ein einzelnes Wallet"><figcaption><p>Quell-Wallets: einzeln / mehrere</p></figcaption></figure>

### 2. Einzelnes Wallet: Assets anhaken und Empfangsadresse eintragen

Der Standardmodus „Einzelnes Wallet“ durchsucht die verbundene Wallet. Mit „Liste aktualisieren“ erneuerst du sie, mit „Alles auswählen“ oder einzelnen Haken wählst du Assets; bei Bedarf aktivierst du „SOL-Transfer einbeziehen“.

Trage unter „Empfangsadresse eingeben“ die Zieladresse ein. Unten fasst die Seite Anzahl gewählter Wallets, Anzahl Token und geschätzte Gebühren zusammen.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Token-Liste"><figcaption><p>Liste aktualisieren, Assets anhaken und „SOL-Transfer einbeziehen“</p></figcaption></figure>

### 3. Mehrere Wallets: erst importieren, dann migrieren (optional)

Wechsle zu „Mehrere Wallets“ und klicke auf „Wallet importieren“; zur Wahl stehen:

* **Lokaler Wallet-Helfer**
* **Manuell importieren**

Beim manuellen Import fügst du die Schlüssel zeilenweise ein oder lädst eine Datei hoch; das System entfernt Duplikate. Optional speicherst du sie zugleich im lokalen Wallet-Helfer.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Modus mit mehreren Wallets"><figcaption><p>Mehrere Wallets: nach dem Import im Batch migrieren</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Menü zum Importieren von Wallets"><figcaption><p>Import-Menü: lokaler Wallet-Helfer / manueller Import</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Dialog für den Wallet-Import"><figcaption><p>Manueller Import: ein Schlüssel pro Zeile, Datei-Upload möglich</p></figcaption></figure>

{% hint style="warning" %}
Private Schlüssel dienen nur lokal zum Signieren. Nach Vorgängen mit privaten Schlüsseln solltest du das Wallet wechseln; klebe private Schlüssel niemals in eine unsichere Umgebung.
{% endhint %}

### 4. Gebühren prüfen und Migration bestätigen

Wenn Empfangsadresse und angehakte Assets stimmen, klicke auf den Migrations-Button und bestätige die Signatur in der Wallet. Die tatsächlichen Netzwerkgebühren schwanken leicht; maßgeblich ist das Ergebnis on-chain.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Empfangsadresse und Gebühren"><figcaption><p>Empfangsadresse, Zusammenfassung und Gebühren; nach Connect signieren</p></figcaption></figure>

## Ergebnis und Hinweise

* Wenn die Zieladresse die Assets auf [Solscan](https://solscan.io) als eingegangen zeigt, war die Migration erfolgreich.
* Maßgeblich sind die Hinweise unten auf der Seite (etwa 0,001 SOL pro Wallet; ein neues ATA beim Empfänger kostet etwa 0,00204 SOL, gezahlt vom Sender).
* Die Migration verschiebt nur Assets und ändert keine Token-Berechtigungen; leere Konten werden nicht geschlossen und Miete wird nicht erstattet. Willst du Miete zurückholen, nutze [Miete zurückholen](rent-withdrawal.md).

## FAQ

### F: Beeinflusst die Migration Token-Berechtigungen oder Airdrop-Ansprüche?

**A:** In der Regel nicht. Es wird nur der Bestand auf eine neue Adresse übertragen; Vertrag und Berechtigungen bleiben unverändert. Solange nichts verbrannt oder verkauft ist, folgen bestandsbezogene Ansprüche der Adresse.

### F: Warum weichen geschätzte und tatsächliche Gebühren voneinander ab?

**A:** Fehlt dem Empfänger ein Token-Konto, kommt Miete hinzu; auch Netzwerkgebühren schwanken. Maßgeblich ist das Ergebnis nach der Ausführung.

### F: Kann ich dabei leere Konten schließen und Miete zurückholen?

**A:** Dieses Tool schließt keine leeren Konten. Nutze dafür die Seite zum Zurückholen der Miete.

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
