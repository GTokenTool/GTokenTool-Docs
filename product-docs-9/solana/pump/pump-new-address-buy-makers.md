---
description: "Mit einer Funding-Wallet viele neue Adressen anlegen und Token nacheinander kaufen; „Nach dem Kauf zurück an die Haupt-Wallet“ ist standardmäßig an."
---

# Pump: Kauf mit neuen Adressen (↑Makers)

„Kauf mit neuen Adressen“ legt in einem Rutsch neue Solana-Adressen an; dieselbe Funding-Wallet überweist jeder Adresse Guthaben und kauft damit Token. Die Käufe laufen Wallet für Wallet nacheinander. Ist „Nach dem Kauf zurück an die Haupt-Wallet“ aktiv (Standard), gehen die gekauften Token automatisch zurück an die Haupt-Wallet – das erhöht nur die Handelsaktivität und die Zahl der Käufe über unabhängige Adressen, nicht die Zahl der Holder-Adressen. Unten auf der Seite wird eine Gebühr von **0,001 SOL** angezeigt; der Leitfaden auf derselben Seite nennt eine Servicegebühr von **0,001 SOL pro neuer Wallet**.

## Vorbereitung

1. Rechner oder Smartphone mit installierter Solana-Wallet ([Phantom Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Der private Schlüssel der Funding-Wallet (nur im Feld „02 Wallet“ der offiziellen Seite eintragen; niemals weitergeben oder in Chats kleben).
3. Die Vertragsadresse des Tokens, den du kaufen willst.
4. Die Funding-Wallet braucht genug für: Puffer zur Finanzierung jeder neuen Adresse, Kaufbeträge, Trinkgeld, Servicegebühr und Netzwerkgebühren; bei aktivem Einsammeln zusätzlich Miete fürs Token-Konto (ATA).
5. **Gebühren**: Unten im Formular steht „Gebühr 0,001 SOL“; der Leitfaden nennt „Servicegebühr 0,001 SOL pro neuer Wallet“. Stufen für das Bribe-Trinkgeld: **Standard 0,0001** / **Schnell 0,0003** / **Sehr schnell 0,0008** SOL, auch frei wählbar.

## Schritte

### 1. Seite „Kauf mit neuen Adressen“ öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Der Seitentitel lautet „Kauf mit neuen Adressen“. Prüfe in der Kopfleiste **Solana Mainnet**; ohne Verbindung siehst du **Connect**. „Nach dem Kauf zurück an die Haupt-Wallet“ ist standardmäßig eingeschaltet.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="Ganze Seite „Kauf mit neuen Adressen“ ohne verbundene Wallet (Einsammeln an)"><figcaption><p>Ganze Seite ohne Verbindung: Kauftoken, Funding-Wallet, Kauf- und Ausführungsparameter; „Nach dem Kauf zurück an die Haupt-Wallet“ ist standardmäßig an</p></figcaption></figure>

### 2. Kauftoken und DEX wählen

Trage unter „01 Kauftoken“ gemäß dem Platzhalter „Token-Adresse auswählen oder eingeben“ den Token ein. Die DEX-Auswahl steht standardmäßig auf **Pump** (dieses Tutorial ändert das Dropdown nicht).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Leeres Formular für Kauftoken und DEX"><figcaption><p>Im Kauftoken die Adresse auswählen oder eingeben; die DEX-Auswahl zeigt Pump</p></figcaption></figure>

### 3. Privaten Schlüssel der Funding-Wallet eintragen

Trage unter „02 Wallet“ im Feld „Privater Schlüssel“ gemäß dem Hinweis „Bitte privaten Schlüssel eingeben“ den Schlüssel der Funding-Wallet ein. Mit „Guthaben aktualisieren“ prüfst du Wallet-Adresse, SOL-Guthaben und Token-Guthaben (im Leerzustand als --).

{% hint style="warning" %}
Trage private Schlüssel nur auf der offiziellen Seite ein und gib sie niemals weiter oder klebe sie in Chats. Aktualisiere nach dem Eintragen zuerst die Guthaben, bevor du fortfährst.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Leeres Feld für den privaten Schlüssel der Funding-Wallet"><figcaption><p>Im Feld „Privater Schlüssel“ die Funding-Wallet eintragen; ohne Eingabe bleiben Adresse und Guthaben bei --</p></figcaption></figure>

### 4. Kaufparameter und Trinkgeld festlegen

Stelle unter „03 Kaufparameter“ ein:

* Anzahl der Kaufadressen: Presets **4 / 40 / 100 / 500 / 1000** oder eine eigene Zahl.
* „Kaufbetrag · zufällig“: ausgeschaltet trägst du einen einheitlichen „Kaufbetrag“ ein (Standardbeispiel der Seite 0,00001 SOL).
* „Nach dem Kauf zurück an die Haupt-Wallet“: in diesem Tutorial **an**. Der Hinweis dazu: Die gekauften Token gehen automatisch zurück an die Haupt-Wallet; das erhöht nur die Handelsaktivität und die Zahl der Käufe über unabhängige Adressen, nicht die Zahl der Holder-Adressen. Sollen die Token auf den neuen Adressen bleiben und die Holder-Zahl steigen, siehe das Tutorial Pump: Kauf mit neuen Adressen (↑Holders) – gleiches Tool, Schalter aus.
* Bribe-Trinkgeld: **Standard 0,0001** / **Schnell 0,0003** / **Sehr schnell 0,0008** oder frei wählbar.

### 5. Gebühren prüfen und starten

Unter „04 Ausführungsparameter“ heißt der nicht gedrückte Button „Start“. Der Hinweis darunter lautet: Der erste Klick erzeugt die neuen Wallets und lädt eine Tabelle herunter, erst der zweite Klick bestätigt und startet die Transaktionen. Die Gebührenzeile zeigt **0,001 SOL**. Diese Seite hat keinen eigenen Button „Wallets erzeugen“; das Äquivalent ist der nicht gedrückte „Start“.

Der Leitfaden auf derselben Seite sagt außerdem: Servicegebühr 0,001 SOL pro neuer Wallet; die Guthaben-Vorprüfung rechnet „Anzahl × (0,009 oder 0,006 Finanzierungspuffer + Kaufbetrag + Trinkgeld + Servicegebühr + 0,000005)“, bei aktivem Einsammeln zuzüglich ATA-Miete.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Kaufparameter, Start-Button und Gebühr"><figcaption><p>Anzahl der Kaufadressen, Betrag, Einsammeln-Schalter und Bribe-Trinkgeld einstellen; Hinweis neben „Start“ und Gebühr 0,001 SOL prüfen</p></figcaption></figure>

## Ergebnis und Hinweise

* Die Käufe laufen **nacheinander** je neuer Wallet, nicht gebündelt im selben Block.
* Mit standardmäßig aktivem Einsammeln landen die Token wieder in der Funding-Wallet; die Zahl der Holder-Adressen steigt durch dieses Tool nicht.
* Der erste Klick auf „Start“ erzeugt die neuen Wallets und lädt eine Tabelle herunter; erst der zweite Klick bestätigt und handelt. Bewahre den Download gut auf; dieses Tutorial zeigt weder erzeugte Schlüssel noch abgeschickte Ergebnisse.
* Die FAQ auf der Seite schreibt „es wird keine Datei mit privaten Schlüsseln exportiert“, der Hinweis neben dem Button dagegen, dass der erste Klick eine Tabelle herunterlädt. Bewahre heruntergeladene Dateien selbst auf.

## FAQ

### F: Was ändert der Schalter „Nach dem Kauf zurück an die Haupt-Wallet“?

**A:** An (Standard dieser Seite): Die Token gehen automatisch zurück an die Haupt-Wallet; das erhöht vor allem Aktivität und die Zahl der Käufe über unabhängige Adressen. Aus: Die Token bleiben auf den neuen Adressen, was die Zahl der Holder-Adressen erhöhen kann; das System behält etwas SOL zurück. Die Schritte bei ausgeschaltetem Schalter stehen im Holders-Tutorial.

### F: Wie hoch ist die Servicegebühr?

**A:** Unten im Formular steht eine Gebühr von 0,001 SOL; der Leitfaden nennt 0,001 SOL Servicegebühr pro neuer Wallet. Das Guthaben der Funding-Wallet muss die Vorprüfung der Seite bestehen.

### F: Warum gibt es keinen Button „Wallets erzeugen“?

**A:** In der aktuellen Version gibt es kein eigenes Steuerelement dafür. Der Hinweis neben „Start“ sagt: Der erste Klick erzeugt die neuen Wallets und lädt eine Tabelle herunter, erst der zweite Klick startet die Transaktionen.

### F: Werden die privaten Schlüssel der neuen Wallets exportiert?

**A:** Laut FAQ auf der Seite nicht; die neuen Wallets entstehen direkt auf der Seite, das Protokoll zeigt nur Adressen und Hashes, es wird keine Datei mit privaten Schlüsseln exportiert. Der Hinweis neben dem Button sagt dagegen, dass der erste Klick eine Tabelle herunterlädt. Bewahre lokal heruntergeladene Dateien selbst auf.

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
