---
description: "Mit einem Wallet verkaufen und mit mehreren Wallets im selben Jito-Bundle kaufen."
---

# Pump: Verkaufen und im Bundle zurückkaufen

„Verkaufen und neu kaufen“ verkauft Token mit einem Wallet und kauft sie mit mehreren anderen Wallets im selben Jito-Bundle zurück; Verkauf und Käufe landen im selben Block. Jedes Kauf-Wallet nutzt eigenes Guthaben und eigene Menge. Die Seite zeigt eine Gebühr von **0,005 SOL**; die Gebührenhinweise im Formular sagen: Die Servicegebühr beträgt **0,005 SOL pro angehaktes Kauf-Wallet** (Mitglieder 0,001 SOL) und wird einmalig vom **Verkaufs-Wallet** gezahlt; das Bribe-Trinkgeld fällt pro Runde nur einmal an und zahlt ebenfalls das Verkaufs-Wallet. Das leere Formular hat kein DEX-Dropdown.

## Vorbereitung

1. Rechner oder Smartphone mit installierter Solana-Wallet ([Phantom Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Die Vertragsadresse des Tokens; ein Verkaufs-Wallet, das diesen Token hält; ein oder mehrere Kauf-Wallets mit SOL.
3. Das Verkaufs-Wallet braucht genug für: die gesamte Servicegebühr, das Bribe-Trinkgeld dieser Runde und Netzwerkgebühren.
4. **Gebühren**: Unten steht „Gebühr 0,005 SOL“. Wortlaut im Formular: Die Servicegebühr wird pro angehaktes Kauf-Wallet berechnet, je 0,005 SOL (Mitglieder 0,001 SOL), den Gesamtbetrag zahlt das Verkaufs-Wallet einmalig; das Bribe-Trinkgeld fällt pro Runde nur einmal an und zahlt das Verkaufs-Wallet, unabhängig davon, wie viele Kauf-Wallets angehakt sind; Netzwerkgebühren werden pro Transaktion separat abgezogen. Der Leitfaden sagt außerdem: Servicegebühr 0,005 SOL × Anzahl der Kaufadressen (VIP 0,001), einmalig vom Verkaufs-Wallet beglichen. Stufen für das Bribe-Trinkgeld **0,0001 / 0,0003 / 0,0008** SOL.

## Schritte

### 1. Seite „Verkaufen und neu kaufen“ öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

Der Seitentitel lautet „Verkaufen und neu kaufen“. Ohne Verbindung ist die Hauptaktion **Connect**. Das leere Formular hat keinen DEX-Selektor.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="Ganze Seite „Verkaufen und neu kaufen“ ohne verbundene Wallet"><figcaption><p>Ganze Seite ohne Verbindung: Token-Adresse, Verkaufs-Wallet, Kauf-Wallets und Beschleunigungs-Trinkgeld; Hauptaktion ist Connect</p></figcaption></figure>

### 2. Token-Adresse eingeben

Trage unter „01 Token-Adresse“ gemäß „Token-Adresse auswählen oder eingeben“ den Token ein.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="Leeres Eingabefeld für die Token-Adresse"><figcaption><p>Adresse des Tokens eintragen, den du verkaufen und neu kaufen willst</p></figcaption></figure>

### 3. Optional: An eine bestimmte Adresse kaufen

Bei Bedarf aktivierst oder füllst du „Token an eine bestimmte Adresse kaufen (optional)“. Ohne Angabe kaufen die Wallets gemäß der Standardlogik der Seite auf sich selbst.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="Optionales Feld für die Zieladresse"><figcaption><p>Optionales Feld „Token an eine bestimmte Adresse kaufen (optional)“</p></figcaption></figure>

### 4. Verkaufs-Wallet konfigurieren

Trage unter „Einstellungen Verkaufs-Wallet“ den „privaten Schlüssel“ des Verkaufs-Wallets und die „Verkaufsmenge / TOKEN“ ein (MAX ist verfügbar). Im Leerzustand bleiben Adresse und Guthaben leer.

{% hint style="warning" %}
Trage private Schlüssel nur auf der offiziellen Seite ein. Das Verkaufs-Wallet zahlt zusätzlich Servicegebühr und Bribe-Trinkgeld dieser Runde – halte genug SOL bereit.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="Leeres Formular für das Verkaufs-Wallet"><figcaption><p>Privater Schlüssel und Verkaufsmenge des Verkaufs-Wallets; ohne Eingabe bleibt das Guthaben leer</p></figcaption></figure>

### 5. Kauf-Wallets importieren

Klicke unter „02 Einstellungen Kauf-Wallets“ auf „Wallet importieren“. Daneben stehen „Wallets aktualisieren“, „Alle löschen“, „Überweisen“ und „Einsammeln“. Der Leerzustand meldet: Noch keine Wallets importiert, zum Hinzufügen auf „Wallet importieren“ klicken. Die Tabelle enthält Spalten für Auswahl, Adresse, SOL-Guthaben, Kaufmenge und mehr.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="Leere Liste der Kauf-Wallets"><figcaption><p>Bei leerer Liste der Kauf-Wallets auf „Wallet importieren“ klicken und die Kaufmenge eintragen</p></figcaption></figure>

### 6. Gebühren und Beschleunigungs-Trinkgeld prüfen

Die Gebührenhinweise im Formular (Wortlaut):

* Servicegebühr: pro angehaktes Kauf-Wallet, je 0,005 SOL (Mitglieder 0,001 SOL), den Gesamtbetrag zahlt das Verkaufs-Wallet einmalig.
* Bribe-Trinkgeld: pro Runde nur einmal, gezahlt vom Verkaufs-Wallet, unabhängig von der Zahl der angehakten Kauf-Wallets.
* Netzwerkgebühr: pro Transaktion separat, gezahlt von dem Wallet, das die Transaktion ausführt.

Wähle unter „03 Beschleunigungs-Trinkgeld“ eine Stufe oder ein eigenes Trinkgeld. Ohne Verbindung ist die Hauptaktion **Connect**; die Gebühr unten ist **0,005 SOL**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="Gebührenhinweise und Beschleunigungs-Trinkgeld"><figcaption><p>Servicegebühr und Bribe-Trinkgeld prüfen und das Beschleunigungs-Trinkgeld wählen; ohne Verbindung Connect, Gebühr 0,005 SOL</p></figcaption></figure>

## Ergebnis und Hinweise

* Verkauf und Käufe gehen im selben Jito-Bundle raus: das ganze Paket gelingt oder scheitert gemeinsam.
* Die Servicegebühr richtet sich nach den **angehakten Kauf-Wallets** und wird vom Verkaufs-Wallet gezahlt; achte auf genug SOL dort.
* Das leere Formular hat kein DEX-Dropdown.
* Dieses Tutorial zeigt keine signierten oder abgeschickten Ergebnisse.

## FAQ

### F: Wonach richtet sich die Servicegebühr und wer zahlt sie?

**A:** Nach den angehakten Kauf-Wallets, je 0,005 SOL (Mitglieder 0,001), einmalig gezahlt vom Verkaufs-Wallet; das Bribe-Trinkgeld fällt pro Runde einmal an und zahlt ebenfalls das Verkaufs-Wallet. Der Leitfaden sagt: „0,005 SOL × Anzahl der Kaufadressen (VIP 0,001), einmalig vom Verkaufs-Wallet beglichen“.

### F: Gibt es im leeren Formular ein DEX-Dropdown?

**A:** Nein.

### F: Ist „Token an eine bestimmte Adresse kaufen“ Pflicht?

**A:** Nein, das Feld ist als optional gekennzeichnet.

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
