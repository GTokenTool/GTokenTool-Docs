---
description: Name, Symbol, Logo, Beschreibung und Social Links eines Tokens ändern – solange das Update-Recht besteht.
---

# Token-Infos auf Solana aktualisieren

Diese Anleitung zeigt, wie du die on-chain sichtbaren Angaben (Metadaten) eines bereits ausgegebenen Tokens änderst: Name, Symbol, Logo, Beschreibung, Website und Social-Media-Links. Typische Anlässe sind ein Rebranding, ein neues Logo oder ein Tippfehler aus der Erstellung.

Ob du ändern kannst, hängt am Update-Recht (Update Authority): Nur wenn du beim Erstellen nicht darauf verzichtet hast und das aktuell verbundene Wallet dieses Recht hält, sind Änderungen möglich. Ist das Recht einmal aufgegeben, bleiben die Angaben fix.

## Videotutorial

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Vorbereitung

1. Ein Solana-Wallet, das das Update-Recht des Tokens hält.
2. Genug SOL im Wallet für die Gebühr: Das Aktualisieren kostet 0,05 SOL.
3. Die Token-Adresse und die neuen Angaben – Name, Symbol, Logo und so weiter.

## Schritte

### 1. Update-Seite öffnen und Wallet verbinden

Öffne die Update-Seite: [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

Verbinde das Wallet und wähle als Netzwerk **Main** (Mainnet).

<figure><img src="../../.gitbook/assets/en-soltokb-update-connect.png" alt=""><figcaption><p>Wallet verbinden und Mainnet wählen</p></figcaption></figure>

### 2. Token eingeben und Update-Recht prüfen

Gib die Token-Adresse ein; die Seite lädt und zeigt die aktuellen Angaben des Tokens.

<figure><img src="../../.gitbook/assets/en-soltokb-update-loaded.png" alt=""><figcaption><p>Token eingeben und Daten laden</p></figcaption></figure>

Hält das verbundene Wallet das Update-Recht nicht, meldet die Seite unten, dass keine Änderung möglich ist. Wechsle dann auf das Wallet mit dem Update-Recht; wurde das Recht bereits aufgegeben, lassen sich die Angaben gar nicht mehr ändern.

<figure><img src="../../.gitbook/assets/en-soltokb-update-noperm.png" alt=""><figcaption><p>So sieht es ohne Recht aus</p></figcaption></figure>

### 3. Neue Token-Angaben eintragen

Wenn das Update-Recht bestätigt ist, trage die neuen Angaben ein:

**Token-Name**: der vollständige Name (z. B. GTEST); Englisch, Chinesisch oder gemischt, maximal 32 Zeichen.

**Symbol**: das Kürzel (z. B. GTT); Englisch, Chinesisch oder gemischt, maximal 10 Zeichen.

**Logo**: das Token-Bild, das im Wallet und anderswo erscheint; die Datei darf höchstens 2 MB groß sein.

Optional:

**Beschreibung (optional)**: eine kurze Vorstellung des Tokens.

**Website**: Link zur Projektseite.

**Telegram**: Telegram-Link.

**Twitter**: Twitter-(X-)Link.

**Discord**: Discord-Link.

### 4. Auf „Bestätigen“ klicken und die Änderung absenden

Prüfe die Angaben, klicke auf „Bestätigen“ und bestätige im Wallet-Fenster mit `Confirm`.

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Bestätigung im Wallet</p></figcaption></figure>

{% hint style="warning" %}
In der Regel heißt eine erfolgreiche Abbuchung, dass die Änderung durch ist. Wurde die Gebühr abgebucht, die Seite meldet aber einen Fehler, klicke nicht erneut, sondern suche die Contract-Adresse zuerst im Solana-Explorer und prüfe, ob die Angaben schon geändert sind.
{% endhint %}

### 5. Prüfen, ob die Änderung geklappt hat

Schau im Wallet nach den Token-Angaben oder suche die Token-Adresse im [Solana-Explorer](https://solscan.io/).

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>Vergleich der On-Chain-Angaben</p></figcaption></figure>

## Ergebnis und Hinweise

* Zeigt der Solana-Explorer die neuen Angaben, hat die Änderung geklappt. On-Chain ist alles sofort aktuell; das Wallet zeigt es erst nach dem nächsten Abgleich.
* Solange du das Update-Recht nicht aufgibst, kannst du die Angaben theoretisch beliebig oft ändern. Für ein langfristig laufendes Projekt solltest du es trotzdem bedacht tun.

## FAQ

### F: Welche Token-Angaben lassen sich über GTokenTool aktualisieren?

**A:** Die Metadaten: Token-Name, Symbol, Logo, Beschreibung und die zugehörigen Links.

### F: Was kostet das Aktualisieren?

**A:** Das Aktualisieren der Token-Angaben kostet 0,05 SOL.

### F: Wirkt die Änderung sofort?

**A:** Ja. On-Chain ist sie sofort aktuell; im Wallet ändert sich die Anzeige erst beim nächsten Abgleich.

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
