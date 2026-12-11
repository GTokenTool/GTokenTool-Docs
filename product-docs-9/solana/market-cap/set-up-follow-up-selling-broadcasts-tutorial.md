---
description: Ergebnisse des Copy-Sell-Bots in eine Telegram-Gruppe schicken.
---

# Copy-Sell-Broadcasts einrichten

Der Copy-Sell-Bot kann erkannte Kaufaufträge und Verkaufsergebnisse in eine Telegram-Gruppe deiner Wahl schicken. Dafür brauchst du zuerst die Gruppen-ID, dann den Broadcast-Bot in der Gruppe und zum Schluss die Gruppen-ID auf der Copy-Sell-Seite.

## Vorbereitung

1. Ein Telegram-Konto und eine Gruppe für die Meldungen (am besten erst eine Testgruppe).
2. Die Gruppen-ID. Du kannst sie per Bot ermitteln, siehe die Schritte unten. Bei Supergruppen beginnt die ID meist mit `-100`.
3. Die Copy-Sell-Seite geöffnet, das Feld „Gruppen-ID“ wartet auf die Eingabe. Wie du dorthin kommst, steht unter [Copy-Sell-Bot auf Solana](solana-follow-up-robot-tutorial.md).

## Schritte

### 1. Telegram-Gruppen-ID ermitteln

Lade <mark style="color:purple;">@raw\_data\_bot</mark> in die Gruppe ein und sende `/start`. Der Bot antwortet mit den vollständigen Daten der Gruppe, darunter die Gruppen-ID. Notier sie dir – sie kommt gleich auf der Copy-Sell-Seite hinein.

Beispiel (die Zahlen sind Platzhalter, nimm deine eigene Gruppen-ID):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` ist die ID, die du eintragen musst. Bei einer Supergruppe beginnt sie meist mit `-100`.

### 2. Den Broadcast-Bot einladen

Lade in derselben Gruppe <mark style="color:purple;">@hdjfnmdbot</mark> ein. Danach musst du auf der Copy-Sell-Seite die Benachrichtigung einschalten und die Gruppen-ID eintragen, damit die Meldungen ankommen.

### 3. Gruppen-ID auf der Copy-Sell-Seite eintragen

Öffne die Seite des Copy-Sell-Bots: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Unter „Verkaufsregeln“ findest du „Benachrichtigungen und Infrastruktur“. Das ist optional – ohne Angaben läuft die Überwachung trotzdem. Auf der Copy-Sell-Seite ist „Telegram-Benachrichtigung“ standardmäßig an. Trage unter „Gruppen-ID“ die kopierte ID ein; der Platzhalter lautet „Deine Telegram-Gruppen-ID eingeben“.

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram-Benachrichtigung und Gruppen-ID unter Benachrichtigungen und Infrastruktur"><figcaption><p>Gruppen-ID unter „Gruppen-ID“ eintragen</p></figcaption></figure>

Danach startest du die Überwachung und lässt die Seite offen. Stimmt die Konfiguration, kommen die Verkaufsmeldungen in der Gruppe an. Der Screenshot unten zeigt ein älteres Broadcast-Format – nur zum Abgleich des Aufbaus, nicht das Ergebnis dieses Durchlaufs.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Beispiel einer Telegram-Verkaufsmeldung"><figcaption><p>Beispiel für das Telegram-Format (nicht das Ergebnis dieses Durchlaufs)</p></figcaption></figure>

## Ergebnis und Hinweise

* Eine falsche Gruppen-ID, ein fehlender <mark style="color:purple;">@hdjfnmdbot</mark> oder eine ausgeschaltete „Telegram-Benachrichtigung“ führt dazu, dass keine Meldungen ankommen.
* „Benachrichtigungen und Infrastruktur“ ist optional: Ohne Gruppen-ID läuft die Überwachung normal, es gehen nur keine Broadcasts an Telegram.
* Solange der Copy-Sell läuft, muss die Seite offen bleiben – sonst können Überwachung und Meldungen abbrechen.
* Poste echte persönliche IDs oder Gruppen-IDs nicht öffentlich.

## FAQ

### F: Warum kommen trotzdem keine Meldungen?

**A:** Prüfe der Reihe nach: Ist <mark style="color:purple;">@hdjfnmdbot</mark> in der Gruppe? Ist auf der Copy-Sell-Seite „Telegram-Benachrichtigung“ an und die Gruppen-ID korrekt? Läuft die Überwachung, und ist die Seite noch offen?

### F: Geht Copy-Sell auch ohne Gruppen-ID?

**A:** Ja. Die Seite schreibt „optionale Einstellung, die Überwachung läuft auch ohne“. Die Gruppen-ID entscheidet nur darüber, ob nach Telegram gesendet wird.

### F: Wo trage ich die Gruppen-ID ein?

**A:** Auf der Seite aus [Copy-Sell-Bot auf Solana](solana-follow-up-robot-tutorial.md): „Benachrichtigungen und Infrastruktur“ öffnen und „Telegram-Benachrichtigung“ samt „Gruppen-ID“ nutzen.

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
