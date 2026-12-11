---
description: Ohne Wallet-Verbindung Rechte, Metadaten, Holder-Konzentration und Liquiditätspools eines Tokens auf Risiken prüfen.
---

# Contract-Sicherheitsanalyse auf Solana

Die Contract-Analyse liest Rechte, Holder-Konzentration, Liquiditätspools und Basisdaten eines Solana-Tokens und markiert die riskanten Punkte. Sie taugt als erste Risikoprüfung vor einem Kauf oder einer Zusammenarbeit; die entscheidenden Aussagen solltest du trotzdem on-chain oder bei offiziellen Projektquellen gegenchecken.

Die Funktion ist kostenlos, ein Wallet musst du nicht verbinden. Das Ergebnis ist eine Orientierung und keine Anlageempfehlung.

## Vorbereitung

1. Die Contract-Adresse des Tokens, den du prüfen willst. Hol sie über offizielle Kanäle des Projekts und prüfe vor dem Blick aufs Ergebnis, dass du dich nicht vertippt hast.
2. Kein Wallet nötig, keine Kosten.

## Schritte

### 1. Analyse-Seite öffnen und richtiges Netzwerk wählen

Öffne in den Solana-Tools von GTokenTool die „Contract-Sicherheitsanalyse“ (im Token-Menü rechts unter „Contract-Sicherheitsrisiken“). Oben rechts muss **Solana Mainnet** stehen. Die Funktion läuft auch ohne verbundenes Wallet.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>Richtiges Netzwerk wählen</p></figcaption></figure>

### 2. Token-Adresse eingeben und auf „Analysieren“ klicken

Füge unter „Token-Adresse“ die Contract-Adresse des Tokens ein und klicke auf „Analysieren“.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Token eingeben und Analyse starten</p></figcaption></figure>

### 3. Basisdaten und Risikoanalyse ansehen

Nach der Analyse zeigt die Seite der Reihe nach:

**Basisdaten**: Token-Name, Symbol, Contract-Adresse, Gesamtangebot sowie Chain, Dezimalstellen, Token-Modus (etwa SPL Token 2022), Ersteller-Adresse und Beschreibung. Prüfe zuerst, ob Name, Symbol, Angebot, Dezimalstellen und Programmtyp zu den offiziellen Angaben passen. Ein gleiches Icon allein belegt nicht, dass es derselbe Token ist.

**Risikoanalyse**: Oben rechts steht, wie viele Punkte „sicher“ und wie viele „riskant“ sind; darunter folgt die Einzelprüfung, jeder Punkt mit „sicher“ oder „riskant“:

* **Contract Open Source**: Das Token-Programm liegt on-chain, und der Contract selbst lässt sich nach der Ausgabe nicht mehr ändern.
* **Mint-Recht**: Solange es aktiv ist, kann der Ersteller jederzeit nachprägen.
* **Freeze-Recht**: Solange es aktiv ist, kann der Ersteller jedes Holder-Konto einfrieren.
* **Metadaten änderbar**: Solange sie änderbar sind, können Name, Symbol oder Icon später geändert werden.
* **Anteil der Top 10**: Summe der Anteile der zehn größten Holder. Ein hoher Wert heißt starke Konzentration – große Verkäufe drücken den Kurs leicht.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Basisdaten und Risikoanalyse</p></figcaption></figure>

### 4. Liquiditätspools und Holder-Verteilung ansehen

Weiter unten:

**Liquiditätspools**: die Pools des Tokens samt Betrag. Gibt es keinen Pool, steht dort „keine Daten“.

**Holder-Verteilung**: Zahl der Holder-Adressen, Anteil der Top 10 sowie Rang, Adresse, Anteil und Bestand der zehn größten Holder.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Liquiditätspools und Holder-Verteilung</p></figcaption></figure>

## Ergebnis und Hinweise

* Sind Mint-, Freeze- und Metadaten-Recht noch aktiv, können Halter das Angebot ändern, Konten sperren oder die Metadaten anpassen. Die Seite weist ebenfalls darauf hin: Token, bei denen sich Angebot oder Gebühren ändern lassen, sind riskanter – wird etwa die Verkaufsgebühr auf 99 % gesetzt, kann niemand mehr verkaufen („Honeypot“); dasselbe ermöglicht das Mint-Recht.
* Je höher der Anteil der Top 10, desto konzentrierter die Bestände und desto stärker wirken Verkäufe großer Halter auf den Kurs.
* Das Tool prüft nur die erste Runde; das Ergebnis ist eine Orientierung und keine Anlageempfehlung. Wichtige Punkte bitte im Block-Explorer oder bei offiziellen Quellen gegenchecken.

## FAQ

### F: Brauche ich für die Contract-Analyse ein Wallet?

**A:** Nein. Token-Adresse eingeben und analysieren.

### F: Kostet die Contract-Analyse etwas?

**A:** Nein, auf der Seite steht als Servicegebühr „kostenlos“.

### F: Kann ich kaufen, wenn „sicher“ angezeigt wird?

**A:** Nein, darauf kannst du dich nicht verlassen. Das Ergebnis dient der ersten Risikoprüfung, ist keine Anlageempfehlung, und die entscheidenden Punkte gehören on-chain oder bei offiziellen Quellen geprüft.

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
