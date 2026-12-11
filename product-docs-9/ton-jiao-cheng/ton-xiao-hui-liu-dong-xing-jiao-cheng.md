---
description: LP-Token an die Blackhole-Adresse senden und diese Liquidität dauerhaft verbrennen.
---

# Liquidität auf TON verbrennen

Mit dem Tool sendest du STON.fi-LP-Token aus deiner Wallet an die Blackhole-Adresse und nimmst sie damit dauerhaft aus dem Umlauf. Danach kann niemand diese LP mehr einlösen; die zugehörige Liquidität im Pool bleibt für immer gesperrt. Das ist eine **unumkehrbare** Aktion.

Die Plattformgebühr beträgt **2 TON pro Wallet-Aktion**, Gas on-chain kommt extra. Du kannst eine Wallet verbinden oder privaten Schlüssel bzw. Seed-Phrase importieren und lokal signieren.

## Vorbereitung

1. Die Wallet mit den LP oder der private Schlüssel bzw. die Seed-Phrase zum Importieren.
2. Sei dir sicher, dass du diese LP nicht mehr einlösen willst – nach dem Verbrennen gibt es keinen Weg zurück.
3. Plattformgebühr 2 TON pro Wallet-Aktion, Gas on-chain extra.
4. Teste am besten zuerst mit einer kleinen LP-Menge, damit du siehst, ob Ablauf und Hinweise passen.

## Schritte

### 1. Seite zum Verbrennen öffnen

Öffne die Seite: [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

Oben auf der Seite wählst du den Modus:

* **Wallet-Aktion**: die verbundene Wallet nutzen, jede Aktion wird einmal signiert;
* **Schlüssel-Aktion**: privaten Schlüssel oder Seed-Phrase importieren und lokal signieren.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="Liquidität verbrennen"><figcaption><p>Seite zum Verbrennen von Liquidität</p></figcaption></figure>

### 2. LP-Position finden und wählen

Nach dem Verbinden oder Importieren klickst du auf „Aktualisieren“; unter „Meine Liquidität“ listet die Seite Pools, LP-Guthaben und Anteil der Adresse. Prüfe den Pool und klicke auf „Wählen“.

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="LP-Position"><figcaption><p>Roter Rahmen: die LP-Position zum Verbrennen wählen</p></figcaption></figure>

### 3. Menge eingeben und Unumkehrbarkeit bestätigen

Wähle 25 %, 50 %, 75 % oder 100 % oder gib eine eigene LP-Menge ein. Die Seite zeigt die zu verbrennenden LP, den dauerhaft gesperrten Wert und den Hinweis „Beim Verbrennen gehen die LP an die Blackhole-Adresse, niemand kann sie zurückholen“.

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Menge"><figcaption><p>Roter Rahmen: 100 % wählen oder Menge eingeben; darunter der Hinweis zur Unumkehrbarkeit</p></figcaption></figure>

### 4. Verbrennen signieren

Prüfe Pool, LP-Menge und den Hinweis zum Impermanent Loss und klicke dann auf „LP aus N Wallets verbrennen“; bestätige die Transaktion in der Wallet. Danach kannst du im TON-Block-Explorer nachsehen – das LP-Guthaben ist gesunken.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Schaltfläche Verbrennen"><figcaption><p>Roter Rahmen: nach der Prüfung auf „LP aus 1 Wallet verbrennen“ klicken</p></figcaption></figure>

## Ergebnis und Hinweise

* Nach der Transaktion liegen die LP-Token auf der Blackhole-Adresse; diese Liquidität bleibt für immer im Pool und kann nicht eingelöst werden.
* Plattformgebühr 2 TON pro Wallet-Aktion, Gas on-chain extra; mehrere Wallets werden einzeln signiert und abgerechnet.
* Verbrannt werden nur die LP-Nachweise, nicht die Token im Pool; die Assets bleiben da, aber die Kontrolle über diesen Anteil ist endgültig aufgegeben.
* Das Verbrennen ist unumkehrbar – prüfe vor der Signatur Pool, LP-Menge und die Folgen für das Projekt.

## FAQ

### F: Werden beim Verbrennen von LP die Token im Pool vernichtet?

**A:** Nein. Die Token bleiben im Pool, aber die LP-Nachweise für diesen Anteil werden dauerhaft vernichtet – diese Liquidität kann nie wieder eingelöst werden.

### F: Kann ich das rückgängig machen?

**A:** Nein. Die LP gehen an die Blackhole-Adresse, niemand kann sie zurückholen; die Aktion ist unumkehrbar.

### F: Was ist der Unterschied zwischen Verbrennen und Entfernen von Liquidität?

**A:** Beim Entfernen werden die LP verbrannt und beide Assets ausbezahlt; beim Verbrennen werden nur die LP vernichtet und die zugehörige Liquidität bleibt dauerhaft im Pool gesperrt.

### F: Was kostet das Verbrennen?

**A:** 2 TON Plattformgebühr pro Wallet-Aktion, Gas on-chain extra – maßgeblich ist der Betrag auf der Bestätigungsseite der Wallet.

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
