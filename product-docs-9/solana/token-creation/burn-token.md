---
description: Eine bestimmte Menge Token aus dem eigenen Wallet verbrennen und damit das Gesamtangebot senken. Verbrennen ist endgültig.
---

# Token auf Solana verbrennen

Das Verbrenn-Tool von GTokenTool entfernt Token aus deinem Wallet: Sie sind danach dauerhaft weg, und das Gesamtangebot des Tokens sinkt entsprechend. Du brauchst keinen eigenen Contract – Token wählen, Menge eintragen, im Wallet bestätigen.

Projekte nutzen das für Deflationspläne oder Burn-Aktionen und als Zeichen langfristigen Engagements gegenüber der Community. Ein Kursanstieg folgt daraus allerdings nicht automatisch.

## Vorbereitung

1. Ein Solana-Wallet, etwa Phantom ([Phantom-Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Genug SOL im Wallet. Das Verbrennen kostet 0,01 SOL; die Netzwerkgebühr zahlt das verbundene Wallet zusätzlich.
3. Die Contract-Adresse des Tokens und die Menge, die verbrannt werden soll. Die Token müssen im verbundenen Wallet liegen.

## Schritte

### 1. Wallet verbinden

Öffne die Verbrenn-Seite von [GTokenTool](https://www.gtokentool.com): [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

Klicke oben rechts auf Wallet verbinden, wähle Phantom und als Netzwerk **Main** (Mainnet). Der Screenshot zeigt das Testnet – für den echten Einsatz bitte Main wählen.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Wallet verbinden und Netzwerk wählen</p></figcaption></figure>

### 2. Token zum Verbrennen eingeben

Trage die Token-Adresse ins Feld ein. Nach dem Laden zeigt die Seite die Daten des Tokens – prüfe, ob es der richtige ist.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Token eingeben und Daten laden</p></figcaption></figure>

### 3. Menge festlegen

Gib unter „Zu verbrennende Menge“ die Zahl direkt ein oder klicke auf 25 %, 50 %, 75 % oder „Alles“, um sie anteilig einzusetzen. Unter dem Feld steht der verbrennbare Bestand des Wallets – gut zum Abgleichen.

{% hint style="warning" %}
Verbrennen lässt sich nicht rückgängig machen: Die Token verschwinden dauerhaft aus dem Umlauf.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Menge eingeben oder anteilig wählen</p></figcaption></figure>

### 4. Verbrennen absenden

Prüfe die Menge noch einmal, klicke auf „`Verbrennen bestätigen`“ und bestätige die Transaktion im Wallet-Fenster. Danach meldet die Seite den Erfolg.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Bestätigung im Wallet</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Meldung: erfolgreich verbrannt</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach der Erfolgsmeldung sinken sowohl der Bestand im Wallet als auch das Gesamtangebot des Tokens.
* Mach dir vorher klar, warum du verbrennst und was das für das Wirtschaftsmodell des Projekts bedeutet.
* Verbrennen ist endgültig; die Token sind danach dauerhaft aus dem Umlauf. Prüfe die Menge vor dem Absenden genau – ein Tippfehler kann echtes Geld kosten.

## FAQ

### F: Was heißt „Konto schließen“?

**A:** Für jeden neuen Token, den du erhältst, legt Solana automatisch ein eigenes Token-Konto unter deiner Adresse an. „Konto schließen“ verbrennt alle Token in diesem Konto und schließt es. Dein Wallet selbst bleibt unberührt, keine Sorge.

### F: Lassen sich NFTs verbrennen?

**A:** Gemeint sind hier die LP-Nachweise aus dem Pool-Beitritt. Bei Orca erhältst du dafür ein NFT, das sich derzeit nicht verbrennen lässt (Pool-Burn); verbrennbar sind aktuell die LP von Raydium und Meteora.

### F: Kann ich nach dem Pool-Burn noch Liquidität abziehen?

**A:** Nein. Nach dem Pool-Burn lässt sich die Liquidität nie wieder entnehmen.

### F: Lässt sich ein Burn rückgängig machen?

**A:** Nein. Verbrannte Token sind dauerhaft weg und kommen nicht zurück.

### F: Treibt Verbrennen den Kurs direkt nach oben?

**A:** Ein Kursanstieg ist damit nicht garantiert, ein kleineres Angebot kann aber Verknappung erzeugen.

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
