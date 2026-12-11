---
description: "LP-Token oder Positions-NFT von Raydium-, PumpSwap-, Meteora-Pools usw. verbrennen und das Recht auf Liquiditätsentnahme endgültig aufgeben; Servicegebühr 0,01 SOL."
---

# Pool-Liquidität verbrennen

Das Tool **Liquidität verbrennen** von GTokenTool zerstört LP-Token oder Positions-NFTs in unterstützten Pools und entfernt damit die zugehörigen Liquiditätsansprüche endgültig. Die Reserven des Pools bleiben für den Handel darin, aber die verbrannten Anteile lassen sich später nicht mehr abziehen.

Die Servicegebühr der Plattform beträgt **0,01 SOL** (Seite: `Gebühr 0,01 SOL`). Dazu kommt die Netzwerkgebühr von Solana.

Unterstützte Pooltypen: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Vorbereitung

1. Solana-Wallet ([Phantom Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), in der die zu verbrennenden LP bzw. Positionen liegen.
2. **0,01 SOL** Servicegebühr plus Netzwerkgebühr einplanen.
3. Wissen, mit welchem **Pooltyp** und welcher **Quote-Währung** (SOL / USDT / USDC) du damals den Pool angelegt hast.
4. Sicher sein, dass du wirklich dauerhaft auf die Entnahme verzichten willst – der Vorgang ist unumkehrbar.

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

Prüfe Chinesisch und **Solana Mainnet** und klicke auf „Connect“.

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Leeres Formular zum Verbrennen von Liquidität"><figcaption><p>Liquidität verbrennen (nicht verbunden / Gebühr 0,01 SOL)</p></figcaption></figure>

### 2. Token eintragen, Quote-Währung und Pooltyp wählen

* Gib den **Token-Vertrag** ein (auch LP- oder Pool-Adresse möglich, die Seite erkennt sie automatisch).
* Wähle die Quote-Währung: **SOL / USDT / USDC**.
* Wähle den Pooltyp: **V4 / CP / CL / PS / D2** (muss dem beim Anlegen entsprechen).

### 3. Positionsdetails prüfen

Nach erfolgreicher Zuordnung zeigt die Seite Pool-ID, LP-Informationen und dein Guthaben. Meldet sie keine Position, prüfe, ob Pooltyp und Quote-Währung stimmen.

### 4. Verbrennungsmenge festlegen und bestätigen

* AMM V4 / CPMM / PumpSwap: LP-Menge bis zum Guthaben eingeben oder die Schnellwahl **25 % / 50 % / 75 % / 100 %** nutzen.
* CLMM / DAMM V2: Die Position ist ein NFT und wird **komplett** verbrannt; ein Feld für Teilbeträge gibt es nicht.

Bestätige die Gebühr von **0,01 SOL**, sende ab und signiere in der Wallet.

{% hint style="danger" %}
Verbrennen ist unumkehrbar: Sind die LP zerstört oder das Positions-NFT an eine Burn-Adresse übertragen, lässt sich die Liquidität nicht mehr zurückholen, und es fallen auch keine Handelsgebühren mehr an.
{% endhint %}

## Ergebnis und Hinweise

* Verbrennen ist nicht Entfernen: Die Reserven bleiben im Pool und die Preiskurve ändert sich nicht; verschwunden sind nur deine LP-Ansprüche.
* Willst du nur deine Token zurück, nutze [Liquidität entfernen](remove-liquidity.md) statt Verbrennen.

## FAQ

### F: Worin unterscheiden sich Verbrennen und Entfernen?

**A:** Entfernen schickt SOL und Token anteilig zurück in die Wallet; Verbrennen zerstört die LP-Ansprüche, ohne das Kapital zu erstatten – damit kann man belegen, dass die Liquidität „nicht abziehbar“ ist.

### F: Kann ich nur einen Teil verbrennen?

**A:** Bei ersetzbaren LP-Pools ja; CLMM / DAMM V2 nur komplett.

### F: Wie hoch ist die Gebühr?

**A:** **0,01 SOL** Servicegebühr pro Vorgang plus Netzwerkgebühr.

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
