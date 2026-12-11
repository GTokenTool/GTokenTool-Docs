---
description: "Solana-Vanity-Wallet-Adressen mit eigenem Präfix oder Suffix lokal erzeugen – ohne Servicegebühr."
---

# Vanity-Wallet erstellen

Das Tool **Vanity-Adressen erzeugen** von GTokenTool generiert durch lokales Probieren Solana-Adressen mit vorgegebenem Präfix und/oder Suffix. Du kannst Groß- und Kleinschreibung sowie die Zahl der Threads festlegen – ideal für Marken-Empfangsadressen oder besonders wiedererkennbare Adressen.

Die Servicegebühr der Plattform beträgt **keine**. Der Zeichensatz ist Base58 (58 Zeichen) und enthält **nicht** `0`, `O`, `I` und `l`.

## Videotutorial

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Vorbereitung

1. Ein Rechner (Desktop-Browser empfohlen; mehr Threads bedeuten mehr Rechenlast).
2. Optional: eine Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), um den erzeugten privaten Schlüssel später zu importieren.
3. Dieses Tool **braucht keine verbundene Wallet**. Netzwerk **Solana Mainnet** genügt.
4. Halte Präfix und Suffix eher kurz – mit jedem Zeichen steigt die benötigte Zeit exponentiell.

## Schritte

### 1. Seite zur Vanity-Erzeugung öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

Prüfe oben rechts, dass Chinesisch und **Solana Mainnet** eingestellt sind.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Seite zur Erzeugung von Vanity-Adressen"><figcaption><p>Vanity-Adressen erzeugen (Base58, 58 Zeichen)</p></figcaption></figure>

### 2. Präfix, Suffix und Optionen eintragen

* **Vanity-Präfix** / **Vanity-Suffix**: nach Bedarf ausfüllen; eines von beiden oder beide (bei beiden muss die Adresse vorne und hinten passen).
* **Groß-/Kleinschreibung beachten**: standardmäßig „Nein“; für exakte Schreibweise auf „Ja“ umschalten.
* **Threads**: wählbar 1 / 4 / 8 / 16, Standard 1. Bei ausreichender Rechenleistung erhöhen, um schneller zu treffen.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Präfix und Suffix"><figcaption><p>Vanity-Präfix und -Suffix eintragen</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Groß-/Kleinschreibung aktiviert"><figcaption><p>„Groß-/Kleinschreibung beachten“ auf „Ja“ stellen</p></figcaption></figure>

{% hint style="warning" %}
Verwende keine in Base58 verbotenen Zeichen: `0`, `O`, `I`, `l`. Zu lange eigene Zeichenfolgen führen eventuell lange zu keinem Treffer.
{% endhint %}

### 3. Erzeugen und privaten Schlüssel sichern

Klicke auf „Erzeugen“; die Seite zeigt erzeugte Anzahl, Geschwindigkeit, Schwierigkeit und geschätzte Dauer. Speichere den privaten Schlüssel **sofort nach dem Treffer** und importiere ihn dann in Phantom oder eine andere Wallet. Zum Abbrechen klickst du auf „Stopp“.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Erzeugen und Stoppen"><figcaption><p>Threads sowie „Erzeugen / Stopp“</p></figcaption></figure>

{% hint style="danger" %}
Der private Schlüssel bedeutet Kontrolle über die Assets. Sichere ihn offline und schicke keine Screenshots in Chats; bei Verlust ist er nicht wiederherstellbar. Vanity-Adressen fallen stärker auf und brauchen deshalb besonders sorgfältigen Schutz.
{% endhint %}

## Ergebnis und Hinweise

* Wenn nach einem Treffer die Zieladresse und der private Schlüssel erscheinen, war die Erzeugung erfolgreich.
* Die Servicegebühr ist keine; für On-Chain-Aktionen nach dem Wallet-Import brauchst du weiterhin eigenes SOL.
* Die Sicherheit entspricht der eines normalen Wallets, aber Vanity-Adressen werden häufiger Ziel von Phishing und Social Engineering.

## FAQ

### F: Sind Vanity-Wallets genauso sicher wie normale Wallets?

**A:** Die Kryptografie ist dieselbe. Vanity-Adressen fallen stärker auf – schütze den privaten Schlüssel deshalb noch strenger.

### F: Kostet das etwas?

**A:** Die lokale Erzeugung bei GTokenTool kostet keine Servicegebühr. Vorsicht bei Betrugsangeboten wie „Vanity-Adresse in Sekunden“ von Drittanbietern.

### F: Darf ich beliebige Zeichen verwenden?

**A:** Nein. Es muss Base58 sein, und `0`, `O`, `I`, `l` sind nicht erlaubt.

### F: Kann ich einen verlorenen privaten Schlüssel wiederherstellen?

**A:** Nein. Kein zentraler Dienst speichert deinen privaten Schlüssel; bei Verlust ist er endgültig weg.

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
