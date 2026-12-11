---
description: "Häufige Program-Error-Meldungen bei Solana und GTokenTool und wie du sie einordnest."
---

# Häufige Fehler auf der Chain

Fehler on-chain entstehen meist, weil ein einzelner Befehl fehlschlägt. `Instruction #N Failed` in Wallet oder Seite bedeutet, dass der N-te Befehl fehlgeschlagen ist; hier die wichtigsten Bedeutungen.

## Vorbereitung

1. Den vollständigen Fehlertext kopieren (inklusive Instruction-Nummer).
2. Auf [Solscan](https://solscan.io) die Transaktionssignatur öffnen und die Logs ansehen.
3. Prüfen, dass das Netzwerk Mainnet ist und das Wallet-Guthaben reicht.

## Häufige Fehlermeldungen

### Account is frozen

**Bedeutung:** Das Token-Konto ist eingefroren. Solange die Freeze-Berechtigung nicht aufgegeben ist, kann die berechtigte Seite ATAs einfrieren, wodurch Überweisungen oder Handel scheitern.

**Vorgehen:** Bist du der Ausgeber, prüfe, ob versehentlich eingefroren wurde; ist das Konto der Gegenseite eingefroren, kommt kein Handel zustande. Soll der Token auf eine DEX, gib in der Regel die Freeze-Berechtigung auf.

### Instruction #N Failed – InvalidInput / null

**Bedeutung:** Die Parameter des N-ten Befehls sind ungültig oder die Eingabe ist leer.

**Vorgehen:** Prüfe Token-Adresse, Mengen, Pooltyp, Slippage, Startzeit usw. auf Tippfehler; lade die Seite neu und versuche es erneut; sende keine Testnetz-Adressen auf dem Mainnet.

### insufficient funds

**Bedeutung:** Guthaben reicht nicht (SOL oder ein SPL-Token).

**Vorgehen:** Lade SOL nach (Servicegebühr + Miete + Prioritätsgebühr) oder ergänze die Token-Menge und sende erneut.

### Weitere Reihenfolge der Prüfung

1. Offiziellen RPC wechseln / später erneut versuchen (bei Überlastung kommt es leicht zu Timeouts).
2. Website-Cache leeren (siehe [Chrome-Cache leeren](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Prüfen, ob der richtige Pooltyp gewählt ist (falsche DEX zeigt „keine Position“).
4. Beim Fragen in der Telegram-Gruppe **Transaktionssignatur** und Screenshots mitschicken.

## FAQ

### F: Haben #3 oder #5 im Fehler eine feste Bedeutung?

**A:** Die Nummer zeigt nur die Reihenfolge des Befehls; die Ursache steht in den Programmlogs dieses Befehls – aus der Zahl allein lässt sich nichts ableiten.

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
