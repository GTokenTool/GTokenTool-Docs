---
description: "Sui Wallet (heute Slush) installieren und nutzen: Erweiterung und App."
---

# Sui Wallet installieren und nutzen

Sui Wallet ist die offizielle Wallet von Sui und heißt heute **Slush**; es gibt sie als Browser-Erweiterung und als App. Sie verwaltet SUI und alle Sui-Token, verbindet DApps und lässt sich zwischen Mainnet, Testnet und Devnet umschalten.

Hier zeige ich die Installation anhand der offiziellen Erweiterung und der App. Wenn du eine andere Erweiterungs-Wallet nutzen willst: Suiet hat den Betrieb im November 2026 eingestellt und wird nicht mehr empfohlen.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Chrome oder ein Chromium-Browser, alternativ Google Play auf einem Android-Gerät.
2. Eine Netzwerkumgebung mit Zugriff auf den Chrome Web Store bzw. Google Play.
3. Ein Offline-Verfahren für die Seed-Phrase. Das Passwort entsperrt die Wallet, die Seed-Phrase stellt sie wieder her – beides sicher aufbewahren.

## Schritte

### 1. Offizielle Wallet-Erweiterung installieren

Öffne den Chrome Web Store, suche `Sui Wallet` oder `Slush`, wähle die offizielle Version und klicke auf „Zu Chrome hinzufügen“:

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

Nach der Installation öffnest du die Wallet oben rechts in der Erweiterungsleiste:

<figure><img src="../.gitbook/assets/en-sui4-slush-welcome.png" alt="Willkommensseite von Slush"><figcaption><p>Willkommensseite von Slush (früher Sui Wallet)</p></figcaption></figure>

### 2. Konto erstellen oder importieren

Nach `Get started` kannst du dich mit Handynummer/E-Mail anmelden oder mit `Skip` überspringen und die Kontoart wählen:

* **Social login**: Anmeldung mit Google, Apple, Facebook oder Twitch
* **Passphrase**: 12-Wörter-Recovery-Phrase erstellen oder importieren (empfohlen, die Wallet bleibt in deiner Hand)
* **Private key**: bestehendes Konto per privatem Schlüssel importieren
* **Ledger**: Hardware-Wallet verbinden

<figure><img src="../.gitbook/assets/en-sui4-slush-choose-account.png" alt="Kontoart wählen"><figcaption><p>Kontoart wählen: Social Login / 12-Wörter-Phrase / privater Schlüssel / Ledger</p></figcaption></figure>

### 3. Seed-Phrase sichern und Passwort setzen

Wähle `Passphrase → Create`; die Wallet erzeugt eine 12-Wörter-Recovery-Phrase. Schreibe sie in der richtigen Reihenfolge an einen Offline-Platz, keine Screenshots, nicht in Chats. Nach dem Sichern `I saved my passphrase` anhaken und auf `Next` klicken.

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="12-Wörter-Recovery-Phrase sichern"><figcaption><p>12-Wörter-Recovery-Phrase sichern (Beispielbild, Wörter verdeckt)</p></figcaption></figure>

Danach legst du das Wallet-Passwort fest: Es entsperrt die Wallet und bestätigt Transaktionen, ersetzt aber nicht die Seed-Phrase zur Wiederherstellung.

### 4. Startseite der Wallet

Nach dem Erstellen landest du auf der Startseite: links `Home / Earn / Activity / Apps / Profile`, unten links steht deine Adresse – ein Klick auf das Kopiersymbol kopiert sie vollständig.

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Startseite von Slush"><figcaption><p>Startseite der Wallet (Beispiel in der Devnet-Umgebung)</p></figcaption></figure>

### 5. Netzwerk wechseln (für Entwickler)

Klicke unten links auf `Profile` → `Network` und wechsle zwischen `Mainnet / Testnet / Devnet`:

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="Netzwerk wechseln"><figcaption><p>Profile → Network: Mainnet / Testnet / Devnet</p></figcaption></figure>

* Für echtes Erstellen von Token und echte Transaktionen `Mainnet` verwenden.
* Test-SUI für Testnet/Devnet gibt es über den offiziellen Sui-Faucet: [https://faucet.sui.io/](https://faucet.sui.io/).

### 6. Die App nutzen

Die offizielle Wallet heißt jetzt durchgängig **Slush** (früher Sui Wallet):

* Android: im Google Play nach „Slush“ suchen; iOS: im App Store nach „Slush“ suchen.
* Die alte Sui Wallet wird ab dem **17. Februar 2026** nicht mehr unterstützt – nutze die neue Slush.
* In der App läuft die Kontoerstellung wie in der Erweiterung: „Passphrase“ wählen und ein 12-Wörter-Konto erstellen oder importieren (alternativ Social Login oder privater Schlüssel), Seed-Phrase sichern und Passwort setzen.
* Entwickler wechseln unter „Profile → Network“ zwischen Mainnet / Testnet / Devnet; Test-SUI gibt es über den offiziellen Sui-Faucet: [https://faucet.sui.io/](https://faucet.sui.io/).

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-welcome.png" alt="Willkommensseite der Slush-App"><figcaption><p>Slush-App: Willkommensseite</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-create.png" alt="Konto in der Slush-App erstellen"><figcaption><p>Slush-App: Kontoart wählen</p></figcaption></figure>

## Ergebnis und Hinweise

* Passwort und Seed-Phrase sicher aufbewahren: Das Passwort entsperrt, die Seed-Phrase stellt wieder her – beides ist bei Verlust weg.
* Nach der Installation kehrst du zur GTokenTool-Seite zurück, klickst auf „Wallet verbinden“ und wählst Sui Wallet (Slush).
* SUI im Testnet hat keinen echten Wert; für Erstellung und Transaktionen im Mainnet brauchst du echtes SUI.
* Die offizielle Wallet heißt jetzt Slush; bei der Installation funktioniert die Suche nach `Sui Wallet` oder `Slush`.
* Am besten auf einem vertrauenswürdigen Gerät arbeiten und keine Wallet im Inkognito-Fenster oder auf einem öffentlichen Rechner erstellen.

## FAQ

### F: Wie hängen Sui Wallet und Slush zusammen?

**A:** Es ist dieselbe offizielle Wallet, Slush ist der neue Markenname; Erweiterung und App werden vom selben Team gepflegt.

### F: Kann ich Suiet noch verwenden?

**A:** Nein. Suiet hat den Betrieb am 14. November 2026 eingestellt, die Chrome-Erweiterung ist offline. Nutze Sui Wallet (Slush) oder eine andere Sui-fähige Wallet.

### F: Kann ich SUI aus dem Faucet verwenden?

**A:** Nur im Testnet / Devnet, es hat keinen echten Wert; für Token im Mainnet brauchst du echtes SUI.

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
