---
description: "Was Einsteiger bei Token-Ausgabe und Pools auf Solana zuerst klären sollten: Pooltypen, Berechtigungen sowie der Unterschied zwischen interner Ausgabe und Ein-Klick-Ausgabe."
---

# Wichtigste Grundlagen

Bevor du auf Solana Token und Liquidität erstellst, solltest du Pooltypen und die Bedeutung der Berechtigungen unterscheiden – und den Unterschied zwischen interner Ausgabe („Inland“) und Ein-Klick-Ausgabe kennen. Das erspart dir viele Umwege.

## Vorbereitung

1. Eine installierte Wallet (siehe [Phantom installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Etwas SOL in der Wallet für Netzwerkgebühren und Servicegebühren der Tools.
3. Klarheit, was du willst: Standard-Ausgabe mit eigenem Pool oder ein internes Modell wie Pump.

## Wichtige Punkte

### Gängige Pooltypen (im Raydium-Kontext)

* **AMM / AMM V4 (oft als V2-Standardpool bezeichnet)**: mit OpenBook-Markt verbunden; GTokenTool CreatePool erstellt bei AMM V4 den Markt automatisch. Der klassische Weg unterstützt Token-2022 schlechter.
* **CPMM**: neuerer Pool mit konstantem Produkt, **braucht** in der Regel **keinen** eigenen OpenBook-Markt und passt besser zu Token-2022.
* **CLMM**: konzentrierte Liquidität (ähnlich Uniswap V3), mit Preisbereich und komplexeren Parametern; erlaubt auch „stabilere“ Market-Making-Bereiche.

Bei GTokenTool findest du alle Einstiege in [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).

### Was die Berechtigungen bewirken

* **Update-Berechtigung aufgeben**: Name, Logo und andere Metadaten lassen sich nicht mehr ändern.
* **Freeze-Berechtigung aufgeben**: Token-Konten von Holdern lassen sich nicht mehr einfrieren; viele DEXs verlangen beim Anlegen, dass die Freeze-Berechtigung bereits aufgegeben ist.
* **Mint-Berechtigung aufgeben**: es lassen sich keine neuen Token prägen, die Gesamtmenge ist fest.

Nach dem Aufgeben ist es in der Regel **nicht wiederherstellbar** – plane das vor der Ausgabe.

### Interne Ausgabe vs. Ein-Klick-Ausgabe

| Typ | Liquiditätspool | Token-Verteilung | Kontrolle |
| -------------- | --------------------------------------------------------------------------------- | --------------- | -------- |
| Interne Ausgabe (z. B. Pump) | meist über Bonding-Curve / internen Mechanismus | Projekt hält nicht zwingend von Anfang an den gesamten Umlauf | viele Mechanik-Vorgaben |
| Ein-Klick-Ausgabe (SPL) | erfordert eigenes [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) | Token landen in der Regel zuerst in deiner Wallet | mehr Freiheit bei Berechtigungen und Pool |

### Muss der Pool mit der Gesamtmenge gefüllt werden?

Nein. Die erste Einzahlung kann ein Teil der Gesamtmenge sein; wie viel du zurückhältst, entscheidest du (nicht mehr als Guthaben und Gesamtmenge zulassen).

### Kann ein Pool leer gekauft werden?

Bei konstantem Produkt sinkt der Token-Bestand im Pool mit jedem Kauf und der Preis steigt; theoretisch nähert sich der Bestand 0, aber „leer gekauft“ wird er nicht. Überweise **keine** Token direkt an die Pool-Adresse – Fehlüberweisungen können Verluste verursachen.

### In wessen Wallet fließt das Geld der Käufer?

Kaufgelder landen in den **Pool-Reserven**, nicht automatisch bei der Projektadresse. Will das Projekt über Liquidität Geld entnehmen, muss es nach den Regeln [Liquidität entfernen](../liquidity-management/remove-liquidity.md) (sofern LP vorhanden und nicht verbrannt bzw. gesperrt).

## FAQ

### F: Wie verhindere ich, dass der Pool abgezogen wird?

**A:** Du kannst [Liquidität verbrennen](../liquidity-management/burn-liquidity.md) oder [LP sperren](../lock/create-lock.md). Beides bedeutet etwas anderes: Verbrennen gibt die Ansprüche dauerhaft auf, Sperren macht sie bis zum Ablauf unbeweglich.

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
