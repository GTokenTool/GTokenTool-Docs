---
description: In der DEX-Auswahl der Seite für Marktkapitalisierung „Bonk“ wählen. Eine eigene Letsbonk-Oberfläche gibt es aktuell nicht.
hidden: true
---

# Letsbonk-Token mit Jup-Bot

Liegt der Token, den du handeln willst, auf Bonk, nutzt du weiterhin dieselbe Seite für Marktkapitalisierung und wählst in der „DEX-Auswahl“ einfach „Bonk“. Im aktuellen Dropdown gibt es weder Letsbonk noch LetsBonk – und keine eigene Letsbonk-Oberfläche.

Die vollständigen Schritte (Token-Paar wählen, Wallets importieren, vier Modi, Gebühren und Laufprotokoll) stehen unter [Market-Cap-Bot](jup-volume-bot.md). Hier geht es nur darum, Bonk zu treffen.

## Videotutorial

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Vorbereitung

1. Ein Rechner oder Handy mit Solana-Wallet ([Phantom-Wallet installieren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Die Adresse des Ziel-Tokens und die Wallets, die handeln sollen. Prüfe, dass der Pool des Tokens auf Bonk liegt.
3. Gebühren wie bei den anderen Optionen: 0,001 SOL Servicegebühr pro Wallet-Transaktion, für Mitglieder 0,0001 SOL; dazu Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage.
4. Während des Laufs muss die Seite offen bleiben.

## Schritte

### 1. Seite für Marktkapitalisierung öffnen

Öffne [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket). Links steht „Market Cap“, Standard-DEX ist PumpFun AMM. Auch über den [Raydium-Einstieg](raydium-volume-bot.md) kommst du hinein. Klicke oben rechts auf **Connect** und prüfe Netzwerk **Solana Mainnet**. Die Screenshots hier zeigen den leeren Zustand ohne verbundenes Wallet.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Seite für Marktkapitalisierung, Standard-DEX PumpFun AMM"><figcaption><p>Seite für Marktkapitalisierung öffnen. Das ist keine eigene Letsbonk-Oberfläche</p></figcaption></figure>

### 2. In der „DEX-Auswahl“ „Bonk“ wählen

Öffne im „Token-Paar“ die „DEX-Auswahl“. Das Dropdown hat 11 Einträge, darunter „Bonk“ – aber kein Letsbonk und kein LetsBonk. Die vollständige Liste: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

Nach „Bonk“ wählst du Ziel- und Basis-Token, klickst in der „Wallet-Liste“ auf „Wallet importieren“ und stellst Pump, Dump, Volumen-Generierung oder Anti-Sandwich-Volumen ein. Die Schritte sind wie im Haupttutorial und werden hier nicht wiederholt.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="In der DEX-Auswahl ist Bonk zu sehen"><figcaption><p>In der DEX-Auswahl „Bonk“ wählen. Der Name Letsbonk steht nicht im Menü</p></figcaption></figure>

### 3. Nach den üblichen Schritten starten

Prüfe die Parameter und klicke im „Laufprotokoll“ auf „Start“; lass die Seite offen. Ein Pump-Beispiel steht unter [Market-Cap-Bot](jup-volume-bot.md), Anti-Sandwich-Volumen unter [Anti-Sandwich-Volumen](pump.fun-market-cap-anti-pinch-brush-amount.md), Dump und Multithreading unter [Schneller Multithread-Dump](market-cap-multi-threaded-rapid-market-dumping.md).

## Ergebnis und Hinweise

* Bonk ist nur eine Option in der „DEX-Auswahl“ derselben Seite, kein eigenes Letsbonk-Produkt und keine zweite Oberfläche.
* Pro Wallet-Transaktion fallen 0,001 SOL Servicegebühr an, für Mitglieder 0,0001 SOL; dazu Netzwerkgebühr, Gas-Prioritätsgebühr, Gebühren der Handelsplätze und Slippage.
* Hat der Token mehrere Pools, wähle den passenden DEX. Der falsche Handelsplatz kann zu fehlgeschlagenen Transaktionen oder Verlusten führen.
* Während des Laufs muss die Seite offen bleiben. Jede Transaktion geht echt on-chain.

## FAQ

### F: Gibt es aktuell noch einen DEX namens Letsbonk?

**A:** Im Dropdown „DEX-Auswahl“ heißt der Eintrag „Bonk“, nicht Letsbonk oder LetsBonk. Wähle nach den Menülabels.

### F: Ändern sich Modus oder Gebühren, wenn ich Bonk wähle?

**A:** Es gibt keinen eigenen Parametersatz. Die vier Modi, die Wallet-Liste, das Laufprotokoll und die Gebühren sind wie bei den anderen DEX-Optionen, siehe [Market-Cap-Bot](jup-volume-bot.md).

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
