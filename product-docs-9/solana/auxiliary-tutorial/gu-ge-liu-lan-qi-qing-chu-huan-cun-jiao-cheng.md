---
description: "Website-Daten einer einzelnen Seite in Chrome löschen, um Cache-Probleme von GTokenTool oder der Wallet-Erweiterung zu beheben."
---

# Chrome-Cache leeren

Bei leerer Seite, alter Oberfläche oder Problemen beim Wallet-Verbinden kannst du zuerst die Website-Daten von **sol.gtokentool.com** (bzw. der betroffenen Seite) löschen und danach hart neu laden. Der gesamte Browserverlauf muss dafür nicht gelöscht werden.

## Vorbereitung

1. Google Chrome verwenden (in Edge sind die Schritte ähnlich).
2. Die Domain der zu bereinigenden Seite kennen (z. B. `sol.gtokentool.com`).
3. Ungespeicherte Formulareingaben vorher sichern; die Daten der Wallet-Erweiterung selbst bleiben beim Löschen „einzelner Website-Daten“ in der Regel unberührt – prüfe aber vorher, dass die Wallet gesichert ist.

## Schritte

### 1. Einstellungen → Datenschutz und Sicherheit öffnen

Chrome-Menü → **Einstellungen** → **Datenschutz und Sicherheit**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. Website-Einstellungen / Cookies aufrufen

Öffne die **Website-Einstellungen** (oder „Cookies und Website-Daten“).

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. Berechtigungen und Daten der Websites ansehen

Öffne die Liste „Berechtigungen und Daten der Websites auf deinem Gerät anzeigen“.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption></figcaption></figure>

### 4. Ziel-Website suchen und löschen

Suche nach `gtokentool` oder der konkreten Domain → öffne die Seite → **Daten löschen** / Bereinigen.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption></figcaption></figure>

### 5. Zur Seite zurückkehren und hart neu laden

Öffne GTokenTool erneut und lade mit `Strg+Shift+R` (macOS: `Cmd+Shift+R`) hart neu; danach die Wallet erneut verbinden.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption></figcaption></figure>

## Ergebnis und Hinweise

* Alternativ geht es über das Schloss-Symbol in der Adressleiste → Website-Einstellungen → Daten löschen; der Weg unterscheidet sich je nach Chrome-Version leicht.
* Liegt das Problem an der Wallet-Erweiterung, prüfe unter `chrome://extensions`, ob Phantom aktiviert und die offizielle Erweiterung ist; setze bei Bedarf nur die Berechtigung dieser Seite zurück und „setze die Wallet“ nicht leichtfertig zurück.

## FAQ

### F: Geht beim Cache-Löschen die Seed-Phrase verloren?

**A:** Das Löschen von Cookies und lokalem Speicher der Website entfernt in der Regel nicht die Wallet in der Phantom-Erweiterung; die Seed-Phrase gilt weiterhin aus deinem Offline-Backup. Bei Browser-Synchronisierung solltest du das Risiko separat abwägen.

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
