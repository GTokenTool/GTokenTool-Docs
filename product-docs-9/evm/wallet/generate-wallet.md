---
description: Mehrere neue EVM-Wallets (Adresse + privater Schlüssel) direkt im Browser erzeugen und als CSV kopieren oder herunterladen.
---

# Wallets im Batch erzeugen

Der Batch-Generator liefert dir eine ganze Ladung frischer Adressen – jede mit eigenem privaten Schlüssel und eigener Adresse. Du kannst alles auf einmal kopieren oder als Tabelle herunterladen und in Ruhe nutzen. Alles passiert in deinem Browser: keine Wallet-Verbindung, keine On-Chain-Transaktion, keine Kosten. Genau deshalb entstehen die Schlüssel nur auf diesem Gerät, und es gibt keine Verschlüsselungsoption – also direkt nach dem Erzeugen exportieren und sichern.

## Vorbereitung

1. Die Wallet-Tool-Seite: [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Überlegen, wie viele es sein sollen: nur ganze Zahlen ab 1, nach oben offen; zu viele auf einmal machen die Tabelle sehr lang, deshalb lieber in Portionen erzeugen.
3. Einen Offline-Speicherort bereitlegen: lokaler Ordner oder Passwortmanager. Schlüssel niemals über Messenger schicken.
4. Das sind frische Hot-Wallets – nur Geld hineinlegen, das du gerade brauchst; das Erzeugen kostet nichts, erst Überweisungen brauchen Gas.

## Schritte

### 1. Anzahl eintragen

Seite öffnen und in der Karte „Wallets im Batch erzeugen“ die „Anzahl“ eintragen. Das Feld nimmt nur ganze Zahlen ab 1; leer oder 0 gibt einen roten Hinweis, und „Erzeugen“ wird ebenfalls blockiert.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Anzahl eintragen; vor dem Erzeugen sind „Alles kopieren“ und „Schlüsseltabelle herunterladen“ ausgegraut</p></figcaption></figure>

### 2. Erzeugen und Adressen samt Schlüsseln holen

Auf „Erzeugen“ klicken: Der Browser baut die gewünschte Zahl Wallets lokal, jeder Eintrag zeigt Adresse und Schlüssel, rechts daneben „Schlüssel kopieren“. Die Schlüssel laufen nicht über einen Server – wie schnell es geht, hängt nur an diesem Gerät.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Ergebnis: eine Zeile pro Wallet, Adresse oben, Schlüssel unten (im Bild unkenntlich gemacht)</p></figcaption></figure>

### 3. Backup exportieren

Direkt nach dem Erzeugen exportieren – auf zwei Wegen:

* **Alles kopieren**: alle Wallets zeilenweise als „privater Schlüssel,Adresse“ in die Zwischenablage.
* **Schlüsseltabelle herunterladen**: lädt `wallets-N.csv`, Kopfzeile „privater Schlüssel,Adresse“; in Excel / WPS sind das zwei Spalten.

Danach bestätigt ein Hinweis das Kopieren bzw. den Download. Das Ergebnis lebt nur auf der aktuellen Seite – neu laden oder schließen und die Liste ist leer. Also erst exportieren, dann weitermachen.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>Hinweis nach „Alles kopieren“</p></figcaption></figure>

Unten auf der Seite steht der Sicherheitshinweis genau dazu: Schlüssel entstehen nur lokal und werden nicht hochgeladen – aber was auf diesem Gerät liegt, liegt auf diesem Gerät.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>Sicherheitshinweis unten auf der Seite</p></figcaption></figure>

## Ergebnis und Hinweise

* Erzeugen heißt Schlüssel erhalten; die Plattform speichert nichts. Nach Reload oder Schließen ist die Liste weg – also sofort exportieren.
* Keine Passwort- oder Verschlüsselungsoption: kopierter Text und CSV sind Klartext. Nicht in synchronisierte Ordner legen, nicht per Messenger verschicken.
* Keine Wallet-Verbindung, keine Kosten, keine On-Chain-Transaktion; Gas brauchst du erst, wenn du Geld auf diese Adressen schickst.
* Es sind normale EVM-Wallets: Derselbe Schlüssel funktioniert auf BNB Chain, Ethereum, Base, Arbitrum und allen anderen EVM-Chains und lässt sich direkt in MetaMask importieren.
* Die Anzahl ist offen, aber zu viele auf einmal machen die Tabelle unübersichtlich – lieber in Portionen arbeiten.
* Bevor die Adressen Token empfangen oder Bots laufen: eine kleine Testtransaktion, Import und Backup prüfen, dann größere Beträge.

## FAQ

### F: Kostet das Erzeugen etwas?

**A:** Nein. Es passiert lokal im Browser, ohne On-Chain-Transaktion und ohne Plattformgebühr.

### F: Werden die Schlüssel auf einen Server geladen?

**A:** Nein. Sie werden nur lokal erzeugt und angezeigt; die Exportdatei speichert der Browser direkt auf deinem Gerät.

### F: Sind die Wallets nach einem Reload noch da?

**A:** Nein. Das Ergebnis liegt nur auf der aktuellen Seite; Reload oder Tab schließen löscht es. Deshalb direkt „Alles kopieren“ oder „Schlüsseltabelle herunterladen“.

### F: Lassen sich die Wallets in MetaMask importieren?

**A:** Ja. Es sind normale EVM-Wallets – per privatem Schlüssel importieren, kein Unterschied zu manuell erstellten.

### F: Welche Chains werden unterstützt?

**A:** Derselbe Schlüssel gilt auf allen EVM-Chains: BNB Chain, Ethereum, Base, Arbitrum, Polygon und weitere. Pro Chain musst du nichts separat erzeugen.

### F: Wie viele kann ich auf einmal erzeugen?

**A:** Das Feld begrenzt nur nach unten (mindestens 1), nach oben gibt es kein Limit. Praktisch wird die Tabelle schnell unübersichtlich – einige Dutzend bis Hundert pro Batch, exportieren, dann die nächste Runde.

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
