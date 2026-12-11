---
description: Logo zuerst bei Four.meme oder einem öffentlich erreichbaren Hoster hochladen, den static-Link kopieren und im Four-Bereich eintragen.
---

# FOURMEME: Logo hochladen

Der Four-Bereich von GTokenTool speichert keine Bilder. Lade das Logo zuerst bei Four.meme (oder einem anderen öffentlich erreichbaren Image-Host) hoch, hole dir einen Link der Form `https://static.four.meme/...` und trage ihn im Four-Bereich als Logo-URL ein.

## Vorbereitung

1. Ein Logo-Bild: JPG / PNG / GIF / SVG, idealerweise unter 1 MB.
2. Ein Browser, der die Four.meme-Erstellungsseite öffnet.
3. Eine BSC-Wallet ([MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md)).
4. Der GTokenTool Four-Bereich: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Schritte

### 1. Bild bei Four.meme hochladen und static-Link kopieren

Öffne die Four.meme-Erstellungsseite, lade das Logo hoch, drücke F12 für die Entwicklertools, wechsle ins Panel Network und filtere nach `static.four.meme`; kopiere die Bild-URL, die der Upload zurückgibt.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Nach dem Upload bei Four.meme den static.four.meme-Link im Network-Panel suchen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>Bildlink kopieren</p></figcaption></figure>

Die Four.meme-Seite kann sich ändern; wichtig ist nur ein Bildlink, der sich in einem Inkognito-Fenster direkt öffnen lässt.

### 2. Link in den Four-Bereich einfügen und weiter erstellen

Öffne den [Four-Bereich](https://www.gtokentool.com/bundle) und füge den Link unter „Token-Informationen → Logo-URL“ in das Feld „Bildlink einfügen“ ein.

Wenn die Vorschau links korrekt erscheint, trage Token-Name, Kürzel und Beschreibung ein und schließe die Erstellung nach [FOUR: Token erstellen und im Bundle kaufen](four-create-and-buy.md) ab.

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>Den static.four.meme-Link im Four-Bereich als Logo-URL einfügen</p></figcaption></figure>

## Ergebnis und Hinweise

* Das Bild liegt bei Four.meme oder deinem Hoster, nicht bei GTokenTool; GTokenTool übernimmt nur den Link in die Erstellungsparameter.
* Der Link muss eine öffentlich erreichbare `https://`-Adresse sein; `blob:`, lokale Dateipfade oder Links hinter einem Login funktionieren nicht.
* `static.four.meme`-Links sind am stabilsten; bei anderen Hostern vorher prüfen, ob sich der Link im Inkognito-Fenster öffnet.
* Das Bild sollte unter 1 MB bleiben; Formate JPG / PNG / GIF / SVG.
* Prüfe die Vorschau vor dem Absenden; ein Logo nach der Erstellung zu ändern, kann an den Four.meme-Regeln scheitern.

## FAQ

### F: Wo lade ich das Logo hoch?

**A:** Auf der Four.meme-Erstellungsseite, wie in Schritt 1 beschrieben – du erhältst den `static.four.meme`-Link. Alternativ ein anderer öffentlicher Hoster, Hauptsache der Link öffnet sich direkt.

### F: Welches Format muss der Link haben?

**A:** Empfohlen `https://static.four.meme/...`; andere `https://`-Bildlinks gehen auch, müssen aber öffentlich erreichbar sein.

### F: Die Vorschau bleibt nach dem Einfügen leer?

**A:** Prüfe, ob sich der Link im Inkognito-Fenster direkt öffnet und kein `blob:` oder lokaler Pfad ist; sonst erneut hochladen und den Link neu kopieren.

### F: Wie groß sollte das Bild sein?

**A:** Unter 1 MB; quadratische Bilder sehen am besten aus; Formate JPG / PNG / GIF / SVG.

### F: Kann ich das Logo nach der Erstellung tauschen?

**A:** Das hängt von den Four.meme-Regeln und davon ab, ob der Token-Vertrag Metadaten-Updates erlaubt. Prüfe die Vorschau vor dem Absenden, damit du danach nicht nachbessern musst.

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
