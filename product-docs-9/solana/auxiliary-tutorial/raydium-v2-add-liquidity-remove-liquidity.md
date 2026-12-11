---
description: "Hilfe zum Erstellen und Entfernen von Liquidität in der alten Raydium-Oberfläche (V2 / AMM); empfohlen wird zuerst GTokenTool CreatePool."
---

# Raydium V2: Liquidität erstellen/entfernen

Diese Seite beschreibt den groben Ablauf zum Hinzufügen und Entfernen von Liquidität in der **alten offiziellen Raydium-Oberfläche** (oft V2 / Standard-AMM genannt, abhängig vom OpenBook-Markt). Wenn du vor allem GTokenTool nutzt, empfiehlt sich direkt die Pool-Seite der Plattform; Gebühren und Schritte richten sich nach der aktuellen Version.

## Vorbereitung

1. Eine Solana-Wallet wie Phantom, Netzwerk Mainnet.
2. Beim Ziel-Token muss in der Regel die **Freeze-Berechtigung aufgegeben** sein (sonst meldet das offizielle Pool-Anlegen eventuell `freeze authority enabled`). Das geht in der [Token-Verwaltung](https://sol.gtokentool.com/zh-CN/Token/management).
3. Für den alten offiziellen V2-Weg brauchst du meist eine **OpenBook-Markt-ID**. Bei GTokenTool nutzt du besser [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) mit **AMM V4** (der Ablauf erstellt den Markt automatisch; eine eigene Seite „Markt-ID erstellen/abfragen“ ist nicht nötig).
4. Offizielle Anlegegebühr, Markt-Miete und Netzwerkgebühr einplanen (die Beträge hängen von der Raydium-/OpenBook-Konfiguration ab; maßgeblich ist die Anzeige der jeweiligen Seite).

## Schritte

### Empfohlener Weg: alles auf einmal mit GTokenTool

Öffne [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), wähle **AMM V4** (oder CPMM usw.) und folge dem passenden Tutorial unter [Liquiditätsverwaltung](../liquidity-management/). Die Plattformgebühr beträgt **0,08 SOL pro Pool**.

### Pool in der offiziellen V2-Oberfläche anlegen (ergänzend)

1. Mit vorhandener Markt-ID öffnest du die Liquiditätsseiten von Raydium (offizielle Domain und Einstieg können sich ändern; maßgeblich ist die aktuelle Navigation auf [raydium.io](https://raydium.io); ältere Dokumente nennen oft `v2.raydium.io/pools`). Hast du die Markt-ID nicht gespeichert, suchst du im Solana-Explorer nach dem Erstellungs-Hash und findest sie in den Transaktionsdetails:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Wallet verbinden → Pool erstellen → OpenBook-Markt-ID eintragen.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Mengen beider Seiten und Startzeit festlegen → Initialisierung bestätigen. Meist sind **mehrere** Transaktionen in der Wallet zu bestätigen; eine vergessene Signatur führt zum Fehlschlag.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. AMM- bzw. Pool-ID speichern. Ist die Startzeit noch nicht erreicht, zeigt die Oberfläche die Position eventuell noch nicht an.

### Liquidität in der offiziellen Oberfläche entfernen

1. Suche deine Position in Raydium unter „Liquidität / Portfolio“.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Entfernen wählen, LP-Menge oder Anteil eingeben (MAX = alles) → in der Wallet bestätigen.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

Alternativ nutzt du bei GTokenTool [Liquidität entfernen](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) (Servicegebühr **0,005 SOL**).

## Ergebnis und Hinweise

* Gelegentliche Hänger der offiziellen Oberfläche sind normal; bei langer Reaktionslosigkeit lädst du neu, wechselst den Node oder weichst auf GTokenTool aus.
* Ein Pool „zu sperren“ bedeutet auf Solana üblicherweise [LP verbrennen](../liquidity-management/burn-liquidity.md) oder [eine Sperre erstellen](../lock/create-lock.md) – nicht das Modell zentraler Lock-Plattformen.

## FAQ

### F: Es erscheint „base token freeze authority enabled“?

**A:** Gib zuerst die Freeze-Berechtigung auf und lege dann den Pool an.

### F: Es erscheint „base lot size is zero“?

**A:** Das Guthaben auf der Quote-Seite ist zu klein oder die Menge zu niedrig; erhöhe die Menge der Quote-Token.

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
