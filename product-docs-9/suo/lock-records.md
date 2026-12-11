---
description: Alle Token- und LP-Sperren einer Wallet ansehen, entsperren, Sperrdauer verlängern und Sperrmenge erhöhen.
---

# Meine Sperren: Entsperren, verlängern, erhöhen

Token- und LP-Sperren landen beide in „Meine Sperren“. Dort siehst du pro Wallet alle Sperren, die du angelegt hast; Sperrmenge, freigegebene Menge, Freigabezeitpunkt und Status kommen direkt aus dem Vertrag on-chain.

## Vorbereitung

1. Eine EVM-Wallet ([MetaMask installieren](../fu-zhu-xin-xi/metamask-installation.md)).
2. Mit der Wallet verbinden, die die Sperre damals angelegt hat, und ins passende Netzwerk wechseln.
3. Sperren werden pro Wallet und pro Chain geführt – andere Wallet oder andere Chain, keine Einträge.

## Schritte

### 1. Seite öffnen und Wallet verbinden

Öffne [https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56), verbinde die Wallet, die gesperrt hat, und wähle das passende Netzwerk.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Meine Sperren: Token- und LP-Sperren in einer Liste</p></figcaption></figure>

Die Liste zeigt Token- und LP-Sperren zusammen: laufende Nummer, Typ, Token- bzw. LP-Adresse, Name der Sperre, Sperrmenge, freigegebene Menge, Freigabezeitpunkt und Status.

Bleibt die Liste leer, prüfe zuerst, ob du mit der Wallet verbunden bist, die gesperrt hat, und ob das Netzwerk oben rechts stimmt.

### 2. Einträge suchen

Komplette Token- oder LP-Adresse ins Suchfeld eingeben und `Suchen` klicken – so siehst du nur die Sperren eines Tokens oder einer LP. `Alle anzeigen` holt die komplette Liste zurück.

### 3. Entsperren

Ist der Freigabezeitpunkt erreicht, wird der Eintrag freigebbar. Klick in der Zeile auf `Entsperren` und bestätige die Transaktion in der Wallet; die gesperrten Token oder LP landen wieder in der aktuellen Wallet.

Vor Ablauf erscheint kein Entsperren-Button, und der Vertrag erlaubt auch kein vorzeitiges Entsperren.

### 4. Sperrdauer verlängern

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>Nach „Sperrdauer verlängern“ einen späteren Freigabezeitpunkt eintragen</p></figcaption></figure>


Rechts im Eintrag auf `Sperrdauer verlängern` klicken und einen Zeitpunkt wählen, der später liegt als der aktuelle. Die Sperrmenge bleibt gleich, nur der Freigabezeitpunkt wandert nach hinten.

### 5. Sperrmenge erhöhen

Rechts im Eintrag auf `Sperrmenge erhöhen` klicken und die neue Gesamtmenge eintragen. Für den Differenzbetrag braucht es zuerst eine Freigabe, dann wird nachgesperrt. Der Freigabezeitpunkt bleibt gleich, es steigt nur die Menge.

Der Vertrag kennt nur Erhöhen, kein Verringern; trägst du weniger als die aktuelle Sperrmenge ein, wird der Vorgang blockiert.

## Ergebnis und Hinweise

* Nach dem Entsperren liegen die Token wieder in der Wallet und lassen sich normal transferieren oder handeln.
* Bei einer LP-Sperre bekommst du LP-Token zurück; Liquidität abziehen läuft danach über die jeweilige DEX.
* Verlängern und Erhöhen gehen nur nach oben – vorzeitig entsperren oder verringern ist nicht möglich.
* Jeder Schritt kostet Gas; Status und Mengen kommen aus dem Vertrag on-chain.

## FAQ

### F: Warum sehe ich meine gesperrten Token nicht in der Liste?

**A:** Prüfe, ob die Wallet verbunden ist, die damals gesperrt hat, und ob das Netzwerk stimmt. Sperren werden pro Wallet und pro Chain geführt – andere Wallet oder andere Chain, keine Einträge.

### F: Geht Entsperren auch vorzeitig?

**A:** Nein. Der Freigabezeitpunkt steht im Sperrvertrag, vorher kommt niemand daran.

### F: Kann ich nach dem Entsperren sofort verkaufen?

**A:** Nach einer Token-Sperre liegen die Token wieder in der Wallet und sind normal transferierbar und handelbar. Bei einer LP-Sperre bekommst du LP-Token zurück – Liquidität abziehen läuft danach über die jeweilige DEX.

### F: Lässt sich die Sperrmenge verringern?

**A:** Nein. Der Sperrvertrag kennt nur Nachlegen, kein Verringern; verlängern geht ebenfalls nur nach hinten.

### F: Wie beweise ich der Community, dass die Liquidität gesperrt ist?

**A:** Schick Sperrvertragsadresse oder Transaktions-Hash in die Community – Freigabezeitpunkt und Sperrmenge lassen sich im Block-Explorer öffentlich prüfen.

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
