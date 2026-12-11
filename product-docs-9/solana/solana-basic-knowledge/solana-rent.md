---
description: "Was Konto-Miete auf Solana ist, warum sie rückzahlbar ist und wie sie mit ATA und Servicegebühren der Tools zusammenhängt."
---

# Miete in Solana

Solana speichert Daten in Konten. Belegter Speicher muss mit **Miete (Rent)** in SOL hinterlegt werden; die Höhe hängt von der Datengröße des Kontos ab.

## Wichtige Punkte

* Beim ersten Empfang eines neuen Mint entsteht oft automatisch ein **ATA (Associated Token Account)**, das etwa **0,00204 SOL** Miete bindet (genaue Werte je nach Netzwerk und Kontotyp).
* In den meisten Fällen wird die Miete **beim Schließen des Kontos** an den Kontoinhaber zurückgezahlt.
* Tools wie [Miete zurückholen](../wallet-management/rent-withdrawal.md) bei GTokenTool durchsuchen die Wallet, schließen nicht mehr benötigte Token-Konten und holen die Miete zurück (zusätzlich Servicegebühr).

## Unterschied zur Servicegebühr der Plattform

* **Miete**: On-Chain-Hinterlegung für Speicher, rückzahlbar (nach dem Schließen des Kontos).
* **Servicegebühr der Plattform**: Preis der Tool-Nutzung, laut jeweiliger Seite.
* **Netzwerkgebühr**: Gebühr pro Transaktion an das Netzwerk.

## FAQ

### F: Warum braucht das Anlegen eines Pools oder Markts plötzlich so viel SOL?

**A:** Neben der Plattformgebühr werden mehrere Programm-Konten angelegt und mit Miete hinterlegt (z. B. OpenBook-Queue, Pool-Konto). Das ist kein willkürlicher „Miner-Aufschlag“, sondern der Preis fürs Anlegen der Konten.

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
