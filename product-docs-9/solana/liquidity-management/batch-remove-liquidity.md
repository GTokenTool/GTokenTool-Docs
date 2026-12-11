---
description: "PumpSwap-LP-Positionen im Wallet im Batch entfernen; Servicegebühr 0,001 SOL pro gewählter Position."
---

# Liquidität im Batch entfernen

Das Tool **Liquidität im Batch entfernen** von GTokenTool durchsucht die aktuelle Wallet nach **PumpSwap**-LP-Positionen und zieht mehrere davon mit einem Klick ab. Bereits gesperrte Anteile werden nicht im Batch entfernt; sie müssen nach Ablauf über die Sperrverwaltung bearbeitet werden.

Die Servicegebühr der Plattform beträgt **0,001 SOL pro gewählter Position** (Zusammenfassung auf der Seite: `Servicegebühr 0,001 SOL × N`). Netzwerkgebühren kommen extra.

## Vorbereitung

1. Wallet mit PumpSwap-LP ([Phantom installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), **Solana Mainnet**.
2. Je nach Positionszahl `0,001 SOL × Anzahl` plus Netzwerkgebühr einplanen.
3. Willst du nur einen einzelnen Pool außerhalb von PumpSwap abziehen, nutze [Liquidität entfernen](remove-liquidity.md).

## Schritte

### 1. Batch-Seite öffnen und Wallet verbinden

Öffne: [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="Leerer Zustand für Liquidität im Batch entfernen"><figcaption><p>Liquidität im Batch entfernen (Positionen 0 / Servicegebühr 0,001 SOL × 0)</p></figcaption></figure>

### 2. Positionsübersicht und Liste prüfen

Nach dem Verbinden listet die Seite PumpSwap-Positionen mit LP-Guthaben über 0 und unterscheidet abziehbar / teilweise gesperrt / vollständig gesperrt. Gesperrte LP landen nicht im Batch.

### 3. Positionen anhaken

Jede Position lässt sich einzeln anhaken. Die Batch-Seite zieht **alle** LP der gewählten Positionen ab, keine Teilbeträge; für Teilabzüge nutzt du die Seite für einen einzelnen Pool.

### 4. Zusammenfassung prüfen und signieren

Prüfe „Ausgewählt“ und „Servicegebühr 0,001 SOL × N“, starte die Aktion und bestätige in der Wallet. Jeder Pool ist in der Regel eine eigene Transaktion; die Wallet fragt eventuell nach mehreren Signaturen hintereinander.

## Ergebnis und Hinweise

* Die abgezogenen SOL und Token gehen zurück in die aktuelle Wallet.
* Gesperrte LP werden nach Ablauf in der [Sperrverwaltung](https://sol.gtokentool.com/zh-CN/locks/managementLock) abgeholt bzw. bearbeitet.

## FAQ

### F: Kann ich nur einen Teil der Positionen wählen?

**A:** Ja, über die Ankreuzfelder mehrere auswählen.

### F: Warum gibt es mehrere Transaktionen?

**A:** Jeder Pool geht separat on-chain; die Seite sendet sie nacheinander.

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
