---
description: "Contract-Vanity: sucht CREATE2-Salt, bis die Vertragsadresse den gewünschten Anfang oder Schluss hat – Ergebnis vor dem Deployment prüfen."
---

# Contract-Vanity-Adresse

Hinweis: Installiere zuerst die MetaMask-Erweiterung, Anleitung: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## Vorbereitung

* Die Wallet-Adresse für das Deployment und die Factory-Parameter (maßgeblich ist, was die Seite anzeigt).
* Der gewünschte Anfang oder Schluss der Adresse.
* Die Suche rechnet lokal und kostet nichts.

## Schritte

### 1. Tool öffnen und Wallet verbinden

Öffne das [Contract-Vanity-Tool](https://gtokentool.com/tool/vanity?chainId=56), verbinde deine Wallet und prüfe das Netzwerk.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>Nach dem Verbinden geht es ins Contract-Vanity-Tool</p></figcaption></figure>

### 2. Anfang oder Schluss setzen und suchen

Gewünschten Anfang oder Schluss eintragen und die Suche starten; gerechnet wird lokal, kostenlos.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. Bytecode kopieren und deployen

Ist eine passende Adresse gefunden, den angezeigten Bytecode kopieren und im Deployment-Tool verwenden (das Deployment selbst kostet weiterhin Gas).

## Ergebnis und Hinweise

* Das Tool sucht CREATE2-Salt, bis die Vertragsadresse den gewünschten Anfang bzw. Schluss hat; das ändert nur die Adresse, nicht die Vertragslogik.
* Gerechnet wird lokal, ohne Plattformgebühr; je länger die Bedingung, desto länger die Suche.
* Nach einem Treffer Salt bzw. Adresse in der passenden Contract-Erstellungsseite eintragen und deployen.
* Findet sich bei zu langer Bedingung nichts, Anfang/Schluss kürzen oder eine andere Kombination versuchen.

## FAQ

### F: Kostet das Vanity-Tool etwas?

**A:** Nein, es rechnet nur lokal.

### F: Gehen Anfang und Schluss gleichzeitig?

**A:** Es gilt, was die Seite an Feldern anbietet; je länger die Bedingung, desto länger die Suche.

### F: Wie nutze ich das Ergebnis?

**A:** Salt bzw. Adresse in der passenden Contract-Erstellungsseite eintragen.

### F: Findet es immer einen Treffer?

**A:** Je länger die Bedingung, desto unwahrscheinlicher; notfalls kürzen oder eine andere Bedingung wählen.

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
