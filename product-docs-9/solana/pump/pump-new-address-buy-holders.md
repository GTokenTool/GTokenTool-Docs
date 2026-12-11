---
description: "Dasselbe Tool „Kauf mit neuen Adressen“, aber mit ausgeschaltetem „Nach dem Kauf zurück an die Haupt-Wallet“, damit die Token auf den neuen Adressen bleiben und die Zahl der Holder-Adressen steigt."
---

# Pump: Kauf mit neuen Adressen (↑Holders)

Diese Seite zeigt die Nutzung mit **ausgeschaltetem** „Nach dem Kauf zurück an die Haupt-Wallet“: Die gekauften Token bleiben auf den neuen Adressen. Das erhöht die Handelsaktivität und die Zahl der Käufe über unabhängige Adressen und zugleich die Zahl der Holder-Adressen. Die Variante mit aktivem Einsammeln (Standard ON) steht im Tutorial Pump: Kauf mit neuen Adressen (↑Makers). Öffne [Kauf mit neuen Adressen](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers). Unten auf der Seite wird eine Gebühr von **0,001 SOL** angezeigt; der Leitfaden nennt eine Servicegebühr von **0,001 SOL pro neuer Wallet**.

## Vorbereitung

1. Rechner oder Smartphone mit installierter Solana-Wallet ([Phantom Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Der private Schlüssel der Funding-Wallet (nur auf der offiziellen Seite eintragen).
3. Die Vertragsadresse des Tokens, den du kaufen willst.
4. Die Funding-Wallet braucht genug für Finanzierungspuffer, Kaufbeträge, Trinkgeld, Servicegebühr und Netzwerkgebühren; bei ausgeschaltetem Einsammeln behält das System zusätzlich etwas SOL auf den neuen Adressen zurück.
5. **Gebühren**: Gebühr **0,001 SOL**; Leitfaden „Servicegebühr 0,001 SOL pro neuer Wallet“. Stufen für das Bribe-Trinkgeld **0,0001 / 0,0003 / 0,0008** SOL.

## Schritte

### 1. „Kauf mit neuen Adressen“ öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Der Seitentitel lautet „Kauf mit neuen Adressen“. Schalte „Nach dem Kauf zurück an die Haupt-Wallet“ aus, um in den hier beschriebenen Zustand zu kommen.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="Ganze Seite „Kauf mit neuen Adressen“ (Einsammeln aus)"><figcaption><p>Hier ist „Nach dem Kauf zurück an die Haupt-Wallet“ ausgeschaltet; die Token bleiben auf den neuen Adressen</p></figcaption></figure>

### 2. Kauftoken und DEX wählen

Trage unter „01 Kauftoken“ die Token-Adresse ein; die DEX-Auswahl steht standardmäßig auf **Pump**. Diese Felder ändern sich nicht mit dem Einsammeln-Schalter.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Kauftoken und DEX"><figcaption><p>Kauftoken eintragen; die DEX-Auswahl zeigt Pump</p></figcaption></figure>

### 3. Funding-Wallet eintragen

Trage unter „02 Wallet“ den „Privaten Schlüssel“ ein und prüfe ihn mit „Guthaben aktualisieren“.

{% hint style="warning" %}
Trage private Schlüssel nur auf der offiziellen Seite ein. Bei ausgeschaltetem Einsammeln halten die neuen Adressen Token und zurückbehaltenes SOL – bewahre deshalb die Tabelle besonders gut auf, die der erste Klick auf „Start“ eventuell herunterlädt.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Leeres Feld für die Funding-Wallet"><figcaption><p>Eingabebereich für den privaten Schlüssel der Funding-Wallet; im Leerzustand stehen Adresse und Guthaben bei --</p></figcaption></figure>

### 4. Einsammeln ausschalten und Parameter festlegen

Stelle unter „03 Kaufparameter“ die Anzahl der Kaufadressen und den Kaufbetrag ein und setze „Nach dem Kauf zurück an die Haupt-Wallet“ auf **aus**. Der Hinweis bei ausgeschaltetem Schalter lautet: Die gekauften Token bleiben auf den neuen Adressen; das erhöht die Handelsaktivität und die Zahl der Käufe über unabhängige Adressen und zugleich die Zahl der Holder-Adressen. Das System behält etwas SOL für spätere Transaktionen oder das Einsammeln zurück. Wähle außerdem eine Stufe für das Bribe-Trinkgeld.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Kaufparameter bei ausgeschaltetem Einsammeln"><figcaption><p>„Nach dem Kauf zurück an die Haupt-Wallet“ ist aus; Kaufbetrag und Bribe-Trinkgeld prüfen</p></figcaption></figure>

### 5. Über „Start“ erzeugen und bestätigen

In der aktuellen Version gibt es **keinen** Button „Wallets erzeugen“. Das Äquivalent ist der nicht gedrückte „Start“. Der Hinweis daneben lautet: Der erste Klick erzeugt die neuen Wallets und lädt eine Tabelle herunter, erst der zweite Klick bestätigt und startet die Transaktionen. Gebühr **0,001 SOL**.

Die FAQ auf der Seite schreibt außerdem auf die Frage, ob die privaten Schlüssel der neuen Wallets gespeichert werden: Nein. Die neuen Wallets entstehen direkt auf der Seite, das Protokoll zeigt nur Adressen und Hashes, es wird keine Datei mit privaten Schlüsseln exportiert. Der Hinweis neben dem Button sagt dagegen, dass der erste Klick eine Tabelle herunterlädt.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="Nicht gedrückter Start-Button und Hinweis zum Tabellen-Download"><figcaption><p>Der nicht gedrückte „Start“ und der Hinweis „Der erste Klick erzeugt neue Wallets und lädt eine Tabelle herunter“; dieses Tutorial drückt den Button nicht</p></figcaption></figure>

## Ergebnis und Hinweise

* Der Unterschied zum Makers-Tutorial liegt allein im Schalter „Nach dem Kauf zurück an die Haupt-Wallet“.
* Ausgeschaltetes Einsammeln erhöht die Zahl der Holder-Adressen; die neuen Adressen brauchen etwas SOL für spätere Transaktionen oder das Einsammeln.
* Die FAQ auf der Seite schreibt, es werde keine Datei mit privaten Schlüsseln exportiert; der Button-Hinweis schreibt, der erste Klick lade eine Tabelle herunter. Bewahre lokale Downloads selbst auf.

## FAQ

### F: Worin unterscheidet sich dieses Tutorial vom Makers-Tutorial?

**A:** Nur im Einsammeln-Schalter: Beim Makers-Tutorial ist er standardmäßig an (Token zurück an die Haupt-Wallet), hier ist er aus (Token bleiben auf den neuen Adressen). Gebühren, DEX und die Logik des Start-Buttons sind identisch. Details stehen im Makers-Tutorial.

### F: Gibt es ein „Wallets erzeugen“?

**A:** Nein. Nutze „Start“: Der erste Klick erzeugt die Wallets und lädt die Tabelle herunter, der zweite bestätigt und handelt.

### F: Werden private Schlüssel nun exportiert oder nicht?

**A:** Die FAQ schreibt, es werde keine Datei mit privaten Schlüsseln exportiert; der Button-Hinweis schreibt, der erste Klick lade eine Tabelle herunter. Bewahre lokal heruntergeladene Dateien selbst auf.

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
