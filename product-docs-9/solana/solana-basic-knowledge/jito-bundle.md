---
description: "Wie Jito-Bundles mehrere Transaktionen atomar ausführen und wofür GTokenTool sie einsetzt."
---

# Jito-Bundle

## Was ist ein Jito-Bundle?

Ein Jito-Bundle packt mehrere Transaktionen zusammen und versucht, sie in Reihenfolge und **atomar** auszuführen: Die Transaktionen im Bundle landen entweder wie geplant gemeinsam on-chain, oder es wird bei einem Fehlschlag vermieden, dass „nur die Hälfte“ sichtbar wird (maßgeblich ist das Ergebnis von Relayer bzw. Block-Builder).

Einfaches Beispiel: Fasst du „Liquidität anlegen + kaufen“ in ein Bundle, sinkt das Risiko von Sandwich-Angriffen oder Einschüben zwischen zwei getrennt gesendeten Transaktionen.

## Bezug zu GTokenTool

1. **Trinkgeld an Validatoren/Builder**: erhöht die Priorität beim Packen.
2. **Mehrstufige Strategien**: In Tools für Pool-Anlegen, Kaufen oder Zwischenüberweisungen nach der Token-Ausgabe kannst du die Jito-Option wie angezeigt aktivieren.
3. **Kein Allheilmittel**: Bei falschen Parametern, zu wenig Guthaben oder fehlenden Kontoberechtigungen scheitert auch ein Bundle; bei einem Fehlschlag wird üblicherweise keine Servicegebühr für den Erfolg berechnet, Netzwerkkosten können aber anfallen.

## FAQ

### F: Laufen alle GTokenTool-Aktionen über Jito?

**A:** Nein. Nur einige Tools und Modi bieten das an; achte darauf, ob auf der Seite ein Bundle-Trinkgeld oder ein Jito-Schalter erscheint.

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
