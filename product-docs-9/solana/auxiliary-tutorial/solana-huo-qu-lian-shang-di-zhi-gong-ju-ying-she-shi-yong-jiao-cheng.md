---
description: "Die gängigen On-Chain-Adresstypen auf Solana verstehen und Mint, ATA, Pools und Transaktionssignaturen im Explorer bzw. mit Tools prüfen."
hidden: true
---

# Solana-Adresstypen im Explorer prüfen

Beim Prägen von Token, Anlegen von Pools oder Sperren auf Solana begegnen dir verschiedene „Adressen“: Wallet-Adresse, Token-Mint, Associated Token Account (ATA), Liquiditätspool, Market-ID, Transaktionssignatur und mehr. Wer die Zuordnung kennt, überweist seltener auf das falsche Konto oder sucht im falschen Pool.

## Videotutorial

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Vorbereitung

1. Öffne im Browser [Solscan](https://solscan.io) oder den [Solana Explorer](https://explorer.solana.com).
2. Halte die zu prüfenden Zeichenketten bereit (aus dem Erfolgsdialog von GTokenTool oder aus der Wallet-Aktivität).
3. Netzwerk **Mainnet** wählen.

## Schritte

### 1. Die gängigen Adresstypen unterscheiden

| Typ | Was es ist | Typische Verwendung |
| ------------------ | ---------------- | ------------------------------------ |
| Wallet-Adresse | Nutzerkonto | Zahlungen erhalten, DApps verbinden |
| Mint | Kennung des Token-„Vertrags“ | Ergebnis der Token-Ausgabe, Tokenwahl beim Pool |
| ATA | Token-Konto eines Wallets für einen Mint | Bestand, Miete zurückholen |
| Pool / AMM-ID | Konto des Liquiditätspools | Handeln, Pool abziehen, verbrennen |
| OpenBook Market ID | Orderbuch-Markt (falls noch vorhanden) | Alte offizielle AMM; beim AMM V4 in GTokenTool meist automatisch erstellt |
| Transaktionssignatur | ID einer Transaktion | Details im Explorer ansehen |

### 2. Im Block-Explorer nachschlagen

Füge Adresse oder Signatur ins Suchfeld von Solscan ein:

* Die Mint-Seite zeigt Umlaufmenge, Berechtigungen und Holder.
* Die Transaktionsseite zeigt die Befehlsliste und internen Konten (dort findest du oft das neu erstellte Markt- oder Pool-Konto).
* Die Konto-Seite zeigt Token-Guthaben und Owner.

### 3. Mit den GTokenTool-Seiten abgleichen

* Token-Ausgabe erfolgreich → **Mint** speichern.
* CreatePool erfolgreich → **Pool-Adresse / LP** speichern (steht in den Transaktionsdetails ein Market-Konto, speichere es mit).
* Sperren → Sperr-Konto in der Sperrverwaltung und in den Transaktionsdetails prüfen.
* Tools wie Miete zurückholen und Migrieren arbeiten mit **ATA / Token-Konten**, nicht mit dem Mint selbst.

### 4. Lokaler Wallet-Helfer (optional)

Wenn du den [lokalen Wallet-Helfer](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant) nutzt, speichere verschlüsselte private Schlüssel nur auf vertrauenswürdigen Geräten, damit mehrere Tools sie nutzen können; ein eigenes Backup bleibt trotzdem Pflicht.

## Ergebnis und Hinweise

* Solana-Adressen sind Base58 und meist 32–44 Zeichen lang; **ein geändertes Zeichen kann noch wie eine gültige Adresse aussehen, ist aber nicht wiederherstellbar** – prüfe vor jeder Überweisung die komplette Adresse. Mehr dazu unter [Hinweise zu Solana-Adressen](../solana-basic-knowledge/precautions-for-using-solana-addresses.md).
* Überweise nicht einfach Token auf eine „Pool-Adresse“; Liquidität kommt nur über die Anlege-Befehle der offiziellen Seite oder des Tools in den Pool.

## FAQ

### F: Warum sieht der Einstieg im Video anders aus als heute?

**A:** Nach dem Produkt-Relaunch wurden einige Tools zusammengelegt (z. B. das Pool-Anlegen in CreatePool). Maßgeblich sind die aktuellen URLs und die Tabelle auf dieser Seite; das Video dient als konzeptionelle Referenz.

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
