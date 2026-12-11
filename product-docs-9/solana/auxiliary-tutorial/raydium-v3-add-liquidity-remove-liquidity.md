---
description: "Hilfe zum Hinzufügen und Entfernen von Pools in der offiziellen Raydium-Oberfläche (Standard / CPMM usw.), im Vergleich zu GTokenTool CreatePool."
---

# Raydium V3: Liquidität hinzufügen/entfernen

„Raydium V3“ meint in Community-Dokumenten meist den Weg über **Standard-Pools ohne eigenen OpenBook-Markt und zu geringeren Kosten (CPMM usw.)**. Die genauen Button-Beschriftungen richten sich nach der aktuellen Oberfläche auf der Raydium-Website; bei GTokenTool entspricht das den Optionen **CPMM** (sowie CLMM usw.) in CreatePool.

## Videotutorial

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Vorbereitung

1. Solana-Wallet; beim Token freeze-/mint-Berechtigungen nach Raydium-Vorgaben behandeln (üblich ist das Aufgeben der Freeze-Berechtigung).
2. Anlegegebühr (offiziell bei CPMM üblich etwa **0,2 SOL**) und Netzwerkgebühr einplanen; GTokenTool berechnet zusätzlich **0,08 SOL pro Pool**.
3. Wissen: Einige Sniper- und Dashboard-Tools von Drittanbietern unterstützen CPMM/CLMM nur unvollständig.

## Schritte

### Empfohlen: GTokenTool

1. Öffne [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Wähle **CPMM** (Standard mit konstantem Produkt) oder **CLMM**.
3. Token-Paar und Mengen/Preis eintragen → signieren. Details im [Raydium CPMM-Tutorial](../liquidity-management/raydium-cpmm-create-liquidity.md) und [CLMM-Tutorial](../liquidity-management/raydium-clmm-create-liquidity.md).

### Pool in der offiziellen Oberfläche anlegen (ergänzend)

1. Öffne [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (oder den Liquiditäts-Einstieg in der Navigation der Website) und verbinde die Wallet. Über die Einstellungen oben rechts lässt sich die Sprache umstellen:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Wähle Erstellen → Standard-AMM / CPMM (für konzentrierte Liquidität CLMM – etwas komplexer).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Token-Menge, Quote-Menge, Startzeit und Startpreis eintragen → initialisieren und in der Wallet bestätigen.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Zur Startzeit zeigt Raydium meist UTC und lokale Zeitzone nebeneinander:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Pool-Informationen aus der Erfolgsmeldung speichern.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Liquidität entfernen

* Offiziell: unter Portfolio / Meine Positionen den Standard-Pool finden und anteilig entfernen.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Oder bei GTokenTool [Liquidität entfernen](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) nutzen.

Hast du eine Startzeit in der Zukunft gesetzt, ist die Position vor dem Start eventuell nicht sichtbar.

## FAQ

### F: Was sind die Vorteile von V3/CPMM gegenüber dem alten V2?

**A:** In der Regel musst du keine Markt-ID selbst anlegen, das Anlegen ist günstiger und Token-2022 lässt sich einfacher unterstützen. Nachteil: Manche ältere Toolchains sind eventuell noch nicht angepasst.

### F: Ich habe die Freeze-Berechtigung nicht aufgegeben?

**A:** Gib sie in der [Token-Verwaltung](https://sol.gtokentool.com/zh-CN/Token/management) auf und versuche es erneut; scheitert es weiter, leere den Cache oder wechsle das Netzwerk.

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
