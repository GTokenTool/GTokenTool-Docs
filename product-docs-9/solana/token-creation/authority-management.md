---
description: Mint-, Freeze- und Update-Recht eines Solana-Tokens aufgeben. Einmal aufgegeben, gibt es keinen Weg zurück.
---

# Berechtigungen verwalten (Mint, Freeze, Verzicht)

Diese Anleitung zeigt, wie du mit GTokenTool auf drei Rechte eines Solana-Tokens verzichtest: Mint, Freeze und Metadaten-Update. Nach dem Verzicht sind diese Einstellungen fix, auch das Team kommt nicht mehr heran – für viele Projekte ein Schritt vor dem Handelsstart oder vor dem Aufbau von Community-Vertrauen.

* **Mint-Recht aufgeben**: Das Gesamtangebot ist fixiert, neue Token lassen sich nicht mehr prägen.
* **Freeze-Recht aufgeben**: Kein Holder-Konto lässt sich mehr einfrieren.
* **Update-Recht aufgeben**: Die Token-Angaben (Name, Icon und so weiter) sind fixiert und nicht mehr änderbar.

{% hint style="success" %}
Token, die über GTokenTool ausgegeben und mit Logo hochgeladen wurden, tragen alle drei Rechte; bei anderen Plattformen sind es unter Umständen nur zwei oder eines. Egal, wo der Token entstanden ist – aufgegeben werden können die Rechte mit GTokenTool immer.
{% endhint %}

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Vorbereitung

1. Ein Solana-Wallet mit dem jeweiligen Recht am Token. Nur das Wallet, das das Recht aktuell hält, kann den Verzicht signieren.
2. Genug SOL im Wallet für die Gebühr (die Seite zeigt 0,05 SOL Servicegebühr).
3. Die Token-Adresse, um die es geht.

## Schritte

### 1. Seite „Rechte aufgeben“ öffnen und Wallet verbinden

Öffne die Berechtigungsseite: [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

Verbinde das Wallet und wähle als Netzwerk **Main** (Mainnet).

<figure><img src="../../.gitbook/assets/en-soltokb-auth-connect.png" alt=""><figcaption><p>Wallet verbinden und Mainnet wählen</p></figcaption></figure>

### 2. Token-Adresse eingeben und laden

Trage die Token-Adresse unter „Token-Adresse“ ein und lade sie. Die Seite zeigt die Token-Daten (Name, Token-Standard, Gesamtangebot); darunter listet der Bereich „Rechteverwaltung“ die drei Punkte Freeze-Recht aufgeben, Mint-Recht aufgeben und Update-Recht aufgeben.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-loaded.png" alt=""><figcaption><p>Token-Daten eingeben und laden</p></figcaption></figure>

### 3. Prüfen, ob du das jeweilige Recht hast

Wird ein Recht als bedienbarer Schalter angezeigt, hält das verbundene Wallet dieses Recht und du kannst darauf verzichten.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Recht noch nicht aufgegeben</p></figcaption></figure>

Steht bei einem Recht „aufgegeben“, hält das Wallet es nicht und du kannst nichts tun. Du kannst nur über Rechte verfügen, die dir gehören.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-revoked.png" alt=""><figcaption><p>Bereits aufgegeben</p></figcaption></figure>

### 4. Recht zum Aufgeben wählen und bestätigen

Schalte das Recht ein, auf das du verzichten willst, und klicke auf die Bestätigung (aktuell „Bestätigen und signieren“). Das Wallet fragt die Transaktion ab; nach der Bestätigung meldet die Seite den Erfolg.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Bestätigung im Wallet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>Erfolgsmeldung</p></figcaption></figure>

{% hint style="warning" %}
Mindestens ein Schalter muss aktiv sein, sonst lässt sich die Bestätigung nicht anklicken.
{% endhint %}

## Ergebnis und Hinweise

* Nach der Erfolgsmeldung lade den Token neu – das betreffende Recht steht dann auf „aufgegeben“.
* Ein Verzicht gilt dauerhaft und lässt sich nicht rückgängig machen. Prüfe vorher, dass du nicht das falsche Recht erwischt hast.
* Der Verzicht behindert den normalen Handel und das Übertragen des Tokens nicht.

## FAQ

### F: Kann ich ein aufgegebenes Recht wiederherstellen?

**A:** Nein. Einmal aufgegeben, gilt der Verzicht dauerhaft und lässt sich nicht rückgängig machen.

### F: Warum sollte ich Rechte aufgeben?

**A:** Der Verzicht schafft Transparenz und stärkt das Vertrauen der Community.

### F: Welche Rechte sind am wichtigsten?

**A:** Meist Mint und Freeze – sie sichern das Token-Angebot und die Konten der Holder ab.

### F: Beeinträchtigt der Verzicht den Handel mit dem Token?

**A:** Nein, normaler Handel und Übertragungen bleiben unberührt.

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
