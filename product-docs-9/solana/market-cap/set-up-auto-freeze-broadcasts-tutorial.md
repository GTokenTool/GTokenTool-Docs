---
description: Hinweise zum automatischen Einfrieren in eine Telegram-Gruppe schicken.
---

# Auto-Freeze-Broadcasts einrichten

Das automatische Einfrieren kann erkannte Fälle in eine Telegram-Gruppe deiner Wahl schicken, damit du erst prüfst und dann handelst – es lässt sich aber auch mit dem automatischen Einfrieren kombinieren. Dafür brauchst du zuerst die Gruppen-ID, dann den Broadcast-Bot in der Gruppe und zum Schluss auf der Auto-Freeze-Seite die Benachrichtigung samt Gruppen-ID.

## Vorbereitung

1. Ein Telegram-Konto und eine Gruppe für die Hinweise (am besten erst eine Testgruppe).
2. Die Gruppen-ID. Du kannst sie per Bot ermitteln, siehe die Schritte unten. Bei Supergruppen beginnt die ID meist mit `-100`.
3. Die Auto-Freeze-Seite geöffnet, das Feld „Gruppen-ID“ wartet auf die Eingabe. Wie du dorthin kommst, steht unter [Automatisches Einfrieren auf Solana](solana-auto-freeze-tutorial.md).

## Schritte

### 1. Telegram-Gruppen-ID ermitteln

Lade <mark style="color:purple;">@raw\_data\_bot</mark> in die Gruppe ein und sende `/start`. Der Bot antwortet mit den vollständigen Daten der Gruppe, darunter die Gruppen-ID. Notier sie dir – sie kommt gleich auf der Auto-Freeze-Seite hinein.

Beispiel (die Zahlen sind Platzhalter, nimm deine eigene Gruppen-ID):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` ist die ID, die du eintragen musst. Bei einer Supergruppe beginnt sie meist mit `-100`.

### 2. Den Auto-Freeze-Broadcast-Bot einladen

Lade in derselben Gruppe <mark style="color:purple;">@OfflineTxBot</mark> ein. Danach musst du auf der Auto-Freeze-Seite „Telegram-Benachrichtigung“ einschalten und die Gruppen-ID eintragen, damit die Hinweise ankommen.

### 3. Auf der Auto-Freeze-Seite Benachrichtigung einschalten und Gruppen-ID eintragen

Öffne die Auto-Freeze-Seite: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Öffne unter „Überwachungseinstellungen“ die „Erweiterten Einstellungen“ (optional, standardmäßig eingeklappt). Auf dieser Seite ist „Telegram-Benachrichtigung“ standardmäßig aus und muss erst eingeschaltet werden. Trage dann unter „Gruppen-ID“ die kopierte ID ein; der Platzhalter lautet „Deine Telegram-Gruppen-ID eingeben“.

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Telegram-Benachrichtigung einschalten und Gruppen-ID eintragen"><figcaption><p>Auf der Auto-Freeze-Seite ist die Telegram-Benachrichtigung standardmäßig aus; einschalten und „Gruppen-ID“ eintragen</p></figcaption></figure>

Automatisches Einfrieren und Telegram-Hinweise sind zwei getrennte Schalter: Du kannst nur Hinweise senden, nur automatisch einfrieren oder beides. Lass die Seite nach dem Ausfüllen offen. Der Screenshot unten zeigt ein älteres Broadcast-Format – nur zum Abgleich des Aufbaus, nicht das Ergebnis dieses Durchlaufs.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Beispiel eines Telegram-Hinweises zum automatischen Einfrieren"><figcaption><p>Beispiel für das Telegram-Format (nicht das Ergebnis dieses Durchlaufs)</p></figcaption></figure>

## Ergebnis und Hinweise

* Eine falsche Gruppen-ID, ein fehlender <mark style="color:purple;">@OfflineTxBot</mark> oder eine ausgeschaltete „Telegram-Benachrichtigung“ führt dazu, dass keine Meldungen ankommen.
* Auf der Auto-Freeze-Seite ist die Telegram-Benachrichtigung standardmäßig aus – anders als auf der Copy-Sell-Seite. Erst einschalten, dann die Gruppen-ID eintragen.
* Solange das automatische Einfrieren läuft, muss die Seite offen bleiben – sonst können Überwachung und Hinweise abbrechen.
* Poste echte persönliche IDs oder Gruppen-IDs nicht öffentlich.

## FAQ

### F: Warum kommen trotzdem keine Hinweise?

**A:** Prüfe der Reihe nach: Ist <mark style="color:purple;">@OfflineTxBot</mark> in der Gruppe? Sind auf der Auto-Freeze-Seite „Erweiterte Einstellungen“ und „Telegram-Benachrichtigung“ an und die Gruppen-ID korrekt? Läuft die Überwachung, und ist die Seite noch offen?

### F: Geht nur Telegram-Benachrichtigung, ohne automatisches Einfrieren?

**A:** Ja. Die Seite beschreibt beides als getrennte Schalter – nur Hinweise senden oder beides gleichzeitig.

### F: Wo trage ich auf der Auto-Freeze-Seite die Gruppen-ID ein?

**A:** Auf der Seite aus [Automatisches Einfrieren auf Solana](solana-auto-freeze-tutorial.md): „Erweiterte Einstellungen“ öffnen und „Telegram-Benachrichtigung“ samt „Gruppen-ID“ nutzen.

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
