---
description: "MetaMask von der offiziellen Seite installieren, Wallet anlegen oder importieren, Seed-Phrase sichern und BNB Chain hinzufügen."
---

# MetaMask-Wallet installieren

MetaMask ist eine Wallet als Browser-Erweiterung für Chrome, Edge, Brave und Firefox; eine Handy-App gibt es auch. Privater Schlüssel und Seed-Phrase liegen ausschließlich auf deinem Gerät – GTokenTool kann sie nicht für dich verwahren und will es auch nicht.

Diese Anleitung beschreibt die Installation im Desktop-Browser; danach richtest du das Netzwerk **BNB Chain** ein. Hinweise zur Handy-App stehen am Ende.

## Videotutorial

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## Vorbereitung

1. Ein Rechner mit Chrome, Edge, Brave oder Firefox.
2. Etwa 10 Minuten Zeit und ein **Offline**-Platz für die Seed-Phrase (Papier und Stift reichen).
3. Etwas BNB als Gas für spätere On-Chain-Aktionen – die Installation selbst kostet nichts.

{% hint style="warning" %}
Installiere ausschließlich von der offiziellen Seite `metamask.io` oder aus dem offiziellen Store deines Browsers. In Suchergebnissen tauchen gleichnamige Fake-Erweiterungen auf – prüfe vor der Installation den Herausgeber **metamask.io**.
{% endhint %}

## Schritte

### 1. Browser-Erweiterung installieren

Öffne die [Download-Seite von MetaMask](https://metamask.io/download/) und wähle deinen Browser; alternativ suchst du im Chrome Web Store direkt nach **MetaMask**.

Achte auf das Fuchs-Logo und den Herausgeber `metamask.io`, klicke auf „Add to Chrome“ → „Erweiterung hinzufügen“ und hefte das Symbol nach der Installation in der Browser-Symbolleiste an, damit du es schnell wiederfindest.

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Im Chrome Web Store nach MetaMask suchen und auf den Herausgeber metamask.io achten</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>Über „Add to Chrome“ die Erweiterung installieren</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>Im Browser-Dialog „Erweiterung hinzufügen“ bestätigen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>Nach der Installation das MetaMask-Symbol in der Symbolleiste anheften</p></figcaption></figure>

### 2. Neue Wallet anlegen oder bestehende importieren

Beim ersten Öffnen von MetaMask wählst du:

* **Neue Wallet erstellen**: erzeugt eine frische Wallet – der richtige Weg beim ersten Mal.
* **Wallet importieren**: wählst du, wenn du schon eine Seed-Phrase oder einen privaten Schlüssel hast; nach Eingabe der 12 Wörter ist die alte Wallet wieder da.

Beim Anlegen vergibst du ein **Passwort**. Es entsperrt nur MetaMask auf diesem Rechner – es ist weder die Seed-Phrase noch ein Passwort on-chain. Vergisst du es, importierst du die Wallet einfach mit der Seed-Phrase neu.

### 3. Seed-Phrase sichern

Nach dem Anlegen zeigt MetaMask 12 Wörter – deine **Seed-Phrase (Secret Recovery Phrase)**. Sie ist der einzige Nachweis für die Wallet:

* Schreibe sie in der richtigen Reihenfolge auf Papier und verwahre sie dort, wo nur du herankommst;
* keine Screenshots, keine Cloud, kein Chat;
* wer diese 12 Wörter hat, kann das gesamte Guthaben der Wallet abziehen;
* klicke die Wörter in der vorgegebenen Reihenfolge zur Bestätigung an und öffne danach die Wallet-Startseite.

{% hint style="danger" %}
Ist die Seed-Phrase weg, sind Wallet und Guthaben nicht mehr zu retten; kennt sie jemand anderes, gehört die Wallet praktisch ihm. Der GTokenTool-Support fragt dich nie nach Seed-Phrase oder privatem Schlüssel.
{% endhint %}

### 4. BNB Chain hinzufügen

MetaMask startet im Ethereum-Netzwerk. Klicke oben in der Wallet auf die Netzwerkauswahl und suche in der Liste **Binance Smart Chain / BNB Chain**:

* Steht dort „Hinzufügen“, klicke darauf und bestätige im Wallet-Dialog mit „Genehmigen“;
* ist das Netzwerk schon aktiv, wählst du es einfach aus.

Nach dem Hinzufügen wechselst du zu BNB Chain; die Adresse bleibt gleich, die Guthaben-Einheit ist jetzt BNB.

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>Oben in der Wallet auf die Netzwerkauswahl klicken</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>In der Liste Binance Smart Chain suchen und „Hinzufügen“ klicken</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>Im Wallet-Dialog die Netzwerkdaten prüfen und „Genehmigen“ klicken</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Zu Binance Smart Chain wechseln</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>Adresse bleibt gleich, das Guthaben wird in BNB angezeigt</p></figcaption></figure>

{% hint style="info" %}
Fehlt BNB Chain in der Liste, klicke auf „Benutzerdefiniertes Netzwerk hinzufügen“ und trage ein:

* Netzwerkname: BNB Chain
* RPC-URL: `https://bsc-dataseed.binance.org/`
* Chain-ID: `56`
* Währungssymbol: `BNB`
* Block-Explorer: `https://bscscan.com`

Nach dem Speichern wechselst du in dieses Netzwerk.
{% endhint %}

### 5. Handy-App (optional)

Auf dem Handy suchst du in App Store oder Google Play nach **MetaMask** und achtest auf den Anbieter; alternativ scannst du den QR-Code auf der Download-Seite.

Handy und Rechner können dieselbe Wallet nutzen: Wähle im Handy „Wallet importieren“ und gib dieselben 12 Wörter ein – Adresse und Guthaben sind identisch. Importiere die Seed-Phrase nie auf einem fremden Handy oder einem Gerät, dem du nicht traust.

## Ergebnis und Hinweise

* In der Symbolleiste sitzt das MetaMask-Symbol, das Netzwerk ist **BNB Chain**, die Adresse beginnt mit `0x`.
* Wenn du BNB von einer Börse auf diese Adresse auszahlst, wähle als Netzwerk **BNB Chain (BEP-20)** – bei falschem Netzwerk kommt nichts an.
* Die Seed-Phrase existiert nur offline; bei Verdacht auf ein Leak sofort eine neue Wallet anlegen und das Guthaben übertragen.
* Die Installation ist kostenlos, BNB brauchst du erst für Gas bei On-Chain-Aktionen.

## FAQ

### F: Nach der Installation ist kein MetaMask-Symbol zu sehen?

**A:** Klicke rechts oben im Browser auf das Erweiterungssymbol, suche in der Liste MetaMask und hefte es über die Pin-Funktion an. Unter `chrome://extensions` kannst du prüfen, ob die Erweiterung aktiviert ist.

### F: Passwort vergessen – was jetzt?

**A:** Das Passwort entsperrt nur die lokale Wallet. Wähle auf der MetaMask-Anmeldeseite „Passwort vergessen“, importiere die Wallet mit der Seed-Phrase neu und vergib ein neues Passwort.

### F: Lässt sich eine verlorene Seed-Phrase wiederherstellen?

**A:** Nein. Die Seed-Phrase ist der einzige Nachweis für die Wallet; weder MetaMask noch GTokenTool können sie wiederherstellen. Sichere sie deshalb gleich beim Anlegen offline.

### F: Warum zeigt die Wallet 0 BNB?

**A:** Eine neue Wallet hat kein Guthaben – das ist normal. Es erscheint erst, wenn du BNB von einer Börse oder aus einer anderen Wallet überweist; wähle dabei BNB Chain als Netzwerk.

### F: Muss ich BNB Chain unbedingt hinzufügen?

**A:** Für die BSC-Tools von GTokenTool ja. Neuere MetaMask-Versionen haben BNB Chain oft schon in der Liste – dann reicht Auswählen oder „Hinzufügen“.

### F: Sind Handy und Rechner dieselbe Wallet?

**A:** Mit derselben Seed-Phrase importiert: ja, gleiche Wallet, gleiche Adresse. Ohne Import sind es zwei voneinander unabhängige Wallets.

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
