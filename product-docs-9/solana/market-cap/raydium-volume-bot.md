---
description: Derselbe Market-Cap-Bot über den Raydium-Einstieg, standardmäßig mit Raydium AMM als DEX.
---

# Raydium Market-Cap-Bot

Der Raydium-Einstieg öffnet dasselbe Tool zur Marktkapitalisierung, nur mit Raydium in der Navigation links, „dieses Modul · Raydium-Bereich“ rechts und Raydium AMM als voreingestelltem DEX. Der Seitentitel bleibt „Market-Cap-Management“; die vier Modi, die Wallet-Liste und das Laufprotokoll sind identisch mit denen des Jup-Einstiegs. Die vollständigen Angaben zu Token-Paaren, Modi und Gebühren stehen unter [Market-Cap-Bot](jup-volume-bot.md).

## Videotutorial

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Vorbereitung

1. Ein Rechner oder Handy mit Solana-Wallet ([Phantom-Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Die Adresse des Ziel-Tokens und die Wallets, die handeln sollen.
3. Die importierten Wallets brauchen eigenes SOL für Servicegebühr, Netzwerkgebühr und Gas-Prioritätsgebühr; zum Kaufen zusätzlich genug Basis-Token.
4. Gebühren wie beim Jup-Einstieg: 0,001 SOL Servicegebühr pro Wallet-Transaktion, für Mitglieder 0,0001 SOL; dazu Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage.
5. Während des Laufs muss die Seite offen bleiben.

## Schritte

### 1. Über den Raydium-Einstieg ins Market-Cap-Management

Öffne den Raydium-Einstieg: [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

Prüfe, dass links Raydium steht, rechts „dieses Modul · Raydium-Bereich“ und „DEX-Auswahl“ auf Raydium AMM. Klicke oben rechts auf **Connect** und prüfe Netzwerk **Solana Mainnet** und Sprache Deutsch. Die Screenshots hier zeigen den leeren Zustand ohne verbundenes Wallet.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Über den Raydium-Einstieg ins Market-Cap-Management, DEX standardmäßig Raydium AMM"><figcaption><p>Der Raydium-Einstieg trägt weiterhin den Titel Market-Cap-Management, DEX ist standardmäßig Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Token-Paar, DEX-Auswahl standardmäßig Raydium AMM"><figcaption><p>Derselbe Token-Paar-Bereich wie beim Jup-Einstieg, nur mit Raydium AMM als Standard-DEX</p></figcaption></figure>

Auf der Seite gibt es weder RaydiumV2 noch RaydiumV3 noch ein eigenes Bedienelement „Pool-Typ“. Willst du innerhalb der Raydium-Familie den Pool wechseln, ändere die „DEX-Auswahl“ auf Raydium AMM, Raydium CPMM oder Raydium CLMM. Die vollständige Liste mit 11 Einträgen und der Widerspruch zwischen „Raydium Auto“ im Seitentext und dem Dropdown stehen unter [Market-Cap-Bot](jup-volume-bot.md).

### 2. Token-Paar wählen, Wallets importieren, Modus setzen

Wie im Haupttutorial: Wähle unter „Token-Paar“ Ziel- und Basis-Token, klicke in der „Wallet-Liste“ auf „Wallet importieren“ und wähle dann Pump, Dump, Volumen-Generierung oder Anti-Sandwich-Volumen. Auch der Hinweis „Vor der Nutzung lesen“ gilt: Slippage nicht zu hoch, Käufe nicht zu schnell; gibt es mehrere Pools, wähle den passenden DEX.

### 3. Auf „Start“ klicken und die Seite offen lassen

Die Buttons im „Laufprotokoll“ sind ebenfalls „Start“, „Stop“, „Log leeren“ und „Liquiditätspool abfragen“; rechts steht „Gebühr: 0,001 SOL“. Nach „Start“ lässt du die Seite offen, zum Beenden klickst du auf „Stop“. Hier gibt es keine Screenshots von Ergebnissen, und „Liquiditätspool abfragen“ bzw. „Alles verkaufen“ wurden nicht ausgelöst.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Laufprotokoll: Start, Stop, Gebühr 0,001 SOL"><figcaption><p>Das Laufprotokoll des Raydium-Einstiegs ist identisch mit dem des Jup-Einstiegs, Gebühr 0,001 SOL</p></figcaption></figure>

## Ergebnis und Hinweise

* Das ist der Raydium-Einstieg in dasselbe Tool zur Marktkapitalisierung, kein zweites Produkt. Standard-DEX ist Raydium AMM, nicht PumpFun AMM.
* Auf der Seite gibt es weder RaydiumV2 noch RaydiumV3 noch ein eigenes Bedienelement „Pool-Typ“.
* Pro Wallet-Transaktion fallen 0,001 SOL Servicegebühr an, für Mitglieder 0,0001 SOL; dazu Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage.
* Während des Laufs muss die Seite offen bleiben. Jede Transaktion geht echt on-chain.

## FAQ

### F: Wohin zeigt die alte Adresse marketManagement heute?

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` leitet auf den Jup-Einstieg `https://sol.gtokentool.com/zh-CN/market/jupMarket` um. Willst du über den Raydium-Einstieg mit vorausgewähltem Raydium AMM hinein, nutze `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`.

### F: Kann ich noch Raydium V2 oder V3 wählen?

**A:** Auf der aktuellen Seite gibt es weder RaydiumV2 noch RaydiumV3 noch ein eigenes Bedienelement „Pool-Typ“. Wähle in der „DEX-Auswahl“ direkt Raydium AMM, Raydium CPMM oder Raydium CLMM.

### F: Sind Gebühren und Modi wie im Jup-Tutorial?

**A:** Ja. Die vier Modi, die Wallet-Liste, das Laufprotokoll und die Gebühren liegen alle auf derselben Seite. Die vollständigen Schritte stehen unter [Market-Cap-Bot](jup-volume-bot.md).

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
