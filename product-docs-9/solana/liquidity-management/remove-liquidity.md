---
description: "Liquidität aus direkten Pools bei Raydium, PumpSwap, Meteora usw. abziehen; Servicegebühr 0,005 SOL pro Vorgang."
---

# Liquidität entfernen

Das Tool **Liquidität entfernen** von GTokenTool findet deine direkte Position über „Token-Vertrag + Quote-Währung + Pooltyp“ und zieht nach der Signatur die zugehörigen SOL und Token zurück in die Wallet.

Die Servicegebühr der Plattform beträgt **0,005 SOL pro Vorgang** (Seite: `Gebühr 0,005 SOL`). Netzwerkgebühren kommen extra.

Unterstützt werden: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Vorbereitung

1. Die Solana-Wallet, die die Position hält ([Phantom installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), Netzwerk **Solana Mainnet**.
2. **0,005 SOL** plus Netzwerkgebühr einplanen.
3. Der Pooltyp und die Quote-Währung (SOL / USDT / USDC) aus der Zeit des Anlegens.

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Leeres Formular zum Entfernen von Liquidität"><figcaption><p>Liquidität entfernen auf Solana (nicht verbunden / Gebühr 0,005 SOL)</p></figcaption></figure>

### 2. Token, Quote-Währung und Pooltyp eintragen

Wähle **V4 / CP / CL / PS / D2** wie beim Anlegen und trage Token-Vertrag und Quote-Währung ein. Das Tool erkennt nur direkte Pools mit passendem Typ.

### 3. Position prüfen und Entnahmemenge festlegen

Nach Anzeige von Pool-ID, LP-Gesamtmenge und deinem LP-Guthaben:

* AMM / CPMM / PumpSwap: Abzug nach **LP-Menge**, Schnellwahl 25/50/75/100 %.
* CLMM / DAMM V2: Abzug nach **0–100 %**; bei 100 % wird das Position-NFT geschlossen.

### 4. Signatur bestätigen

Bestätige die Gebühr von **0,005 SOL** und signiere. Die abgezogenen Assets gehen an die aktuell verbundene Wallet. Die Seite zeigt keine genaue Auszahlungssumme vorab; maßgeblich ist die Abrechnung on-chain.

## Ergebnis und Hinweise

* Position nicht gefunden: meist falsche Quote-Währung oder falscher Pooltyp – oder die Position liegt auf einer anderen DEX.
* Willst du dauerhaft auf die Entnahme verzichten, nutze stattdessen [Liquidität verbrennen](burn-liquidity.md).
* Bei mehreren PumpSwap-Positionen hilft das [Entfernen im Batch](batch-remove-liquidity.md).

## FAQ

### F: Sehe ich vor dem Abzug, wie viel ich zurückbekomme?

**A:** Die Seite zeigt Pool- und LP-Informationen; die tatsächliche Menge richtet sich nach dem Verhältnis im Pool zum Zeitpunkt der Ausführung.

### F: Was kostet es außer den 0,005 SOL?

**A:** Netzwerk- und Prioritätsgebühren von Solana, gezahlt von der verbundenen Wallet.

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
