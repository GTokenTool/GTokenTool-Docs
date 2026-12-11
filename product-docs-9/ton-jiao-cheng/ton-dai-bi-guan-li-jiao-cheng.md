---
description: Token-Infos ansehen, senden, nachprägen, verbrennen, Metadaten aktualisieren und Ownership abgeben.
---

# TON-Token verwalten (ansehen, senden, nachprägen, verbrennen, Ownership abgeben)

Die Seite „Token verwalten“ listet alle Jetton, die deine Wallet hält oder verwaltet; in der Detailansicht siehst du Guthaben, Gesamtangebot, Admin und Metadaten. Dort kannst du außerdem senden, nachprägen, verbrennen, Metadaten aktualisieren und die Ownership abgeben. Nachprägen und Ownership abgeben kosten je 2 TON Plattformgebühr, Gas extra.

## Vorbereitung

1. Tonkeeper-Wallet ([Tonkeeper installieren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Die Wallet, die den Ziel-Token hält oder verwaltet; nur zum Ansehen musst du keine Wallet verbinden.
3. Name, Kürzel oder Hauptvertragsadresse des Ziel-Jettons.
4. Nachprägen und Ownership abgeben kosten je 2 TON Gebühr; Senden, Verbrennen und Metadaten-Updates kosten nur das Gas on-chain – maßgeblich ist die Bestätigungsseite der Wallet.

## Schritte

### 1. „Token verwalten“ öffnen und Wallet verbinden

Öffne die Seite: [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

Klicke oben rechts auf „Wallet verbinden“, wähle Tonkeeper und bestätige. Danach listet die Seite alle Jetton, die deine Wallet hält oder verwaltet.

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="Liste der verwalteten Token"><figcaption><p>Token verwalten: Liste, Suche und Token öffnen</p></figcaption></figure>

### 2. Token finden

* **Über die Liste:** Nach dem Verbinden findest du den Token in der „Token-Liste“ über Name, Kürzel oder Guthaben und klickst ihn an.
* **Über die Adresse:** Füge die Hauptvertragsadresse des Jettons ins Suchfeld ein und klicke auf „Öffnen“ – die Token-Infos sind auch ohne verbundene Wallet sichtbar.

### 3. Token-Infos ansehen

Die Detailseite zeigt Name, Kürzel, Gesamtangebot, Anzahl der Holder-Adressen, Dezimalstellen, Admin-Adresse und Metadaten-Status. Als Admin siehst du zusätzlich „Nachprägen“, „Token bearbeiten“ und „Ownership abgeben“; rechts kannst du über „Meine Wallet“ direkt senden.

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="Token-Detailseite"><figcaption><p>Roter Rahmen: Nachprägen, Token bearbeiten, Ownership abgeben</p></figcaption></figure>

### 4. Senden

Fülle rechts in der Karte „Meine Wallet“ aus:

* **Empfängeradresse**: TON-Adressen gibt es in mehreren Varianten – prüfe die vollständige Adresse sorgfältig;
* **Betrag**: entsprechend den Dezimalstellen des Tokens; die Seite zeigt das verfügbare Guthaben.

Klicke auf „Senden“ und bestätige die Transaktion in Tonkeeper. Fürs Senden fällt nur das Gas on-chain an, die Plattform berechnet nichts extra.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Token senden"><figcaption><p>Roter Rahmen: Empfängeradresse und Betrag, dann auf „Senden“ klicken</p></figcaption></figure>

### 5. Admin-Aktionen

Die Detailseite zeigt je nach Rechten der aktuellen Wallet die passenden Einstiege. Bist du kein Admin, fehlen Nachprägen, Token bearbeiten und Ownership abgeben.

#### Nachprägen

Klicke oben auf „Nachprägen“ und gib die zusätzliche Menge ein; die Seite weist auf die Plattformgebühr von 2 TON hin, Gas extra. Nach „Absenden“ und Bestätigung in der Wallet steigt das Gesamtangebot.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Token nachprägen"><figcaption><p>Nachprägen: Menge eingeben, Plattformgebühr 2 TON</p></figcaption></figure>

#### Metadaten aktualisieren

Klicke auf „Token bearbeiten“, um Logo, Name, Kürzel und Beschreibung zu ändern. Prüfe die Angaben, klicke auf „Speichern“ und bestätige die Transaktion in der Wallet.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Token bearbeiten"><figcaption><p>Token bearbeiten: Logo ersetzen, Name/Kürzel/Beschreibung ändern</p></figcaption></figure>

#### Ownership abgeben

Klicke neben der Admin-Adresse auf „Ownership abgeben“. Das Fenster listet, was danach nicht mehr geht: Logo ändern, weiter nachprägen, Name und Beschreibung ändern. Bestätige mit „Abgeben“ – Plattformgebühr 2 TON, Gas extra, nicht rückgängig zu machen.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Ownership abgeben"><figcaption><p>Ownership abgeben: nach der Bestätigung unumkehrbar</p></figcaption></figure>

#### Verbrennen

Verbrennen reduziert das Token-Angebot und kostet nur das Gas on-chain; prüfe Menge und Token-Vertrag, bevor du signierst.

## Ergebnis und Hinweise

* Nach erfolgreichem Senden oder Ausführen aktualisiert die Detailseite Guthaben, Gesamtangebot und Admin-Status; die Transaktion lässt sich im TON-Block-Explorer prüfen.
* Nachprägen und Ownership abgeben kosten je 2 TON Plattformgebühr; alle anderen Aktionen kosten nur das Gas on-chain – maßgeblich ist die Bestätigungsseite der Wallet.
* Nach dem Abgeben zeigt der Admin „Ownership abgegeben“; danach sind Nachprägen, Änderungen und das Zurückholen der Rechte nicht mehr möglich.
* Senden, Verbrennen und Ownership abgeben sind unumkehrbar – prüfe Adresse, Menge und Token-Vertrag vor der Signatur.

## FAQ

### F: Ich sehe meinen Token nicht auf der Verwaltungsseite?

**A:** Prüfe, ob die verbundene Wallet den Token erstellt hat oder hält. Alternativ fügst du die Hauptvertragsadresse des Jettons direkt ein und öffnest die Details über „Öffnen“.

### F: Was kosten Nachprägen und Ownership abgeben?

**A:** Je 2 TON Plattformgebühr, Gas on-chain extra – maßgeblich ist der Betrag auf der Bestätigungsseite der Wallet.

### F: Kann ich Token-Daten nach dem Abgeben der Ownership noch ändern?

**A:** Nein. Das Abgeben ist unumkehrbar; danach sind Nachprägen sowie Änderungen an Name, Kürzel, Beschreibung und Logo nicht mehr möglich.

### F: Kostet Senden eine Plattformgebühr?

**A:** Nein, die Plattform berechnet nur das Gas on-chain. Prüfe Empfängeradresse und Menge und bestätige dann in der Wallet.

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
