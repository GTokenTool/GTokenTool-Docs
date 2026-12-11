---
description: "Auf der pump.fun-Bonding-Curve kaufen, die Migration zu PumpSwap auslösen und im selben Jito-Bundle aus dem neuen Pool weiterkaufen."
---

# Pump: Migration und Kauf

„Pump: Migration und Kauf“ kauft zuerst auf der abgeschlossenen pump.fun-Bonding-Curve, stößt dann die Migration zu PumpSwap an und kauft im selben Jito-Bundle aus dem neuen Pool weiter. Für internen und externen Markt gibt es zwei getrennte Wallet-Tabellen. Ein gelber Hinweis nennt die Adresslimits und wer bezahlt. Ohne Verbindung ist die Hauptaktion **Connect**; die Buttons „Simuliertes Transaktionsergebnis“ und „Im Bundle kaufen“ erscheinen nicht (diese Bezeichnungen stehen nur im gelben Hinweis und im Leitfaden). Die Gebühr unten auf der Seite beträgt **0,005 SOL** (Einzelpreis); der Leitfaden schreibt, die Servicegebühr richte sich nach allen Wallets und werde vom ersten Wallet des externen Markts einmalig beglichen. Das leere Formular hat keinen DEX- bzw. PumpFun-Selektor.

## Vorbereitung

1. Rechner oder Smartphone mit installierter Solana-Wallet ([Phantom Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Die Vertragsadresse des Tokens, der bereits auf der Bonding-Curve liegt und zur Migration bereitsteht.
3. Kauf-Wallets für internen und externen Markt samt jeweiligem Kaufbetrag; das erste Wallet des externen Markts muss Jito-Trinkgeld und Servicegebühr zahlen und die Migration signieren können.
4. **Gebühren und Limits**:
   * Wortlaut des gelben Hinweises: Intern maximal **12** Wallets; das Limit für den externen Markt sinkt mit der Zahl der internen Wallets (bei 1–4 / 5–8 / 9–12 internen Wallets sind es **6 / 4 / 2**). Jito-Trinkgeld und die Servicegebühr von **0,005 SOL pro Wallet** zahlt das **erste Wallet des externen Markts**; jedes Wallet bringt weiterhin Kaufbetrag und Netzwerkgebühren selbst mit.
   * Wortlaut des Leitfadens: Servicegebühr **0,005 SOL × alle Wallets (intern + extern, VIP 0,001)**, einmalig vom ersten Wallet des externen Markts in der Migrationstransaktion beglichen; die Fee-Anzeige unten auf der Seite ist der Einzelpreis.
   * Stufen für das Bribe-Trinkgeld **0,0001 / 0,0003 / 0,0008** SOL.

## Schritte

### 1. Seite „Pump: Migration und Kauf“ öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

Der Seitentitel lautet „Pump: Migration und Kauf“. Ohne Verbindung siehst du **Connect**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="Ganze Seite „Migration und Kauf“ ohne verbundene Wallet"><figcaption><p>Ganze Seite ohne Verbindung: Kauftoken, Wallets für internen/externen Markt, Beschleunigungs-Trinkgeld und gelber Hinweis; Hauptaktion ist Connect</p></figcaption></figure>

### 2. Kauftoken eingeben

Trage unter „01 Kauftoken“ die Token-Adresse ein. Das leere Formular dieser Seite hat keinen DEX- bzw. PumpFun-Selektor (das Tool ist auf Pump ausgerichtet).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="Leeres Eingabefeld für den Kauftoken"><figcaption><p>Token eintragen, der migriert und gekauft werden soll; kein DEX-Dropdown</p></figcaption></figure>

### 3. Kauf-Wallets für den internen Markt konfigurieren

Klicke unter „02 Kauf-Wallets interner Markt“ auf „Wallet importieren“ und trage die Kaufmenge ein. Leerzustand: Noch keine Wallets importiert, zum Hinzufügen auf „Wallet importieren“ klicken. Auch Aktualisieren, Alle löschen, Überweisen und Einsammeln stehen bereit.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="Leere Tabelle der Wallets für den internen Markt"><figcaption><p>Bei leerer Liste Wallets importieren und die Kaufmenge eintragen; das Limit steht im gelben Hinweis</p></figcaption></figure>

### 4. Kauf-Wallets für den externen Markt konfigurieren

Importiere unter „03 Kauf-Wallets externer Markt“ ebenso die Wallets und trage die Kaufmengen ein. Das erste Wallet des externen Markts zahlt Servicegebühr und Jito-Trinkgeld und signiert die Migration.

{% hint style="warning" %}
Achte darauf, dass das erste Wallet des externen Markts genug SOL hat. Importiere private Schlüssel nur auf der offiziellen Seite und gib sie niemals weiter.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="Leere Tabelle der Wallets für den externen Markt"><figcaption><p>Liste der Wallets für den externen Markt; das erste Wallet trägt Servicegebühr und Trinkgeld und löst die Migration aus</p></figcaption></figure>

### 5. Gelben Hinweis lesen und Trinkgeld festlegen

Wähle unter „04 Beschleunigungs-Trinkgeld“ eine Stufe. Lies den gelben Hinweis vollständig (Kernpunkte im Wortlaut): Käufe auf dem internen Markt, Migration und Käufe auf dem externen Markt werden in derselben Reihenfolge in ein Jito-Bundle signiert und landen gemeinsam on-chain oder scheitern gemeinsam; intern maximal 12 Wallets; extern 6/4/2 je nach Zahl der internen Wallets; Jito-Trinkgeld und Servicegebühr von 0,005 SOL pro Wallet zahlt das erste Wallet des externen Markts; „Simuliertes Transaktionsergebnis“ simuliert nur das ganze Paket und sendet keine Transaktionen.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="Beschleunigungs-Trinkgeld und gelber Hinweis"><figcaption><p>Stufen für das Bribe-Trinkgeld sowie Adresslimits und Zahler im gelben Hinweis</p></figcaption></figure>

### 6. Erst verbinden, dann simulieren und im Bundle kaufen

Ohne Verbindung ist die Hauptaktion des Formulars der nicht gedrückte **Connect**; „Simuliertes Transaktionsergebnis“ und „Im Bundle kaufen“ erscheinen nicht. Der Leitfaden unter „So geht's“ sagt: zuerst „Simuliertes Transaktionsergebnis“ klicken, um das ganze Paket auf dem Mainnet zu simulieren (ohne Broadcast), nach der Prüfung dann „Im Bundle kaufen“. Nach dem Verbinden richtest du dich nach den Buttons, die tatsächlich auf dem Bildschirm erscheinen, und bestätigst in der Wallet. Die Gebühr unten wird mit **0,005 SOL** angezeigt (Einzelpreis).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="Connect und Gebühr ohne Verbindung"><figcaption><p>Ohne Verbindung sind nur Connect und die Gebühr von 0,005 SOL zu sehen; Simulieren und Bundle-Kauf erst nach dem Verbinden gemäß Seitenanzeige</p></figcaption></figure>

## Ergebnis und Hinweise

* Käufe interner Markt → Migration → Käufe externer Markt laufen im selben Bundle: alles gelingt oder alles scheitert.
* Adresslimits und Zahler stehen im gelben Hinweis; die Fee unten ist der Einzelpreis, den Gesamtbetrag schätzt du nach der Formel im Leitfaden.
* Ohne Verbindung erscheinen die Buttons „Simuliertes Transaktionsergebnis“ und „Im Bundle kaufen“ nicht.
* Dieses Tutorial zeigt keine signierten oder abgeschickten Ergebnisse.

## FAQ

### F: Wie viele Wallets sind für internen und externen Markt möglich?

**A:** Gelber Hinweis: intern maximal 12; extern 6 / 4 / 2 bei 1–4 / 5–8 / 9–12 internen Wallets.

### F: Wer zahlt die Servicegebühr und wie wird gerechnet?

**A:** Gelber Hinweis: Jito-Trinkgeld und die Servicegebühr von 0,005 SOL pro Wallet zahlt das erste Wallet des externen Markts. Leitfaden: 0,005 SOL × alle Wallets (intern + extern, VIP 0,001), einmalig in der Migrationstransaktion beglichen; die Fee unten ist der Einzelpreis.

### F: Warum sehe ich „Simuliertes Transaktionsergebnis“ nicht?

**A:** Ohne verbundene Wallet zeigt das Formular nur Connect. Die Bezeichnungen für Simulation und Bundle-Kauf stehen im gelben Hinweis bzw. im Leitfaden; nach dem Verbinden arbeitest du mit den tatsächlichen Buttons der Seite.

### F: Gibt es eine DEX-Auswahl?

**A:** Das leere Formular hat keinen DEX- bzw. PumpFun-Selektor.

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
