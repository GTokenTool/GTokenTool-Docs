---
description: "Projekt-Website erstellen: Projektinfos eintragen, Vorlage wählen, Texte entstehen automatisch, nach dem Check veröffentlichen."
---

# Projekt-Website erstellen

Auf [Projekt-Website erstellen](https://www.gtokentool.com/site/new?chainId=56) trägst du links die Projektinfos ein, rechts siehst du die Live-Vorschau. Mit einer Vertragsadresse liest die Seite Name, Symbol und Dezimalstellen des Tokens automatisch. Die Texte entstehen zuerst als automatischer Entwurf, du feilst daran, bis alle Checks grün sind, und veröffentlichst dann – deine eigene Website unter `{Präfix}.gtokensite.com`.

Das Veröffentlichen ist derzeit kostenlos; eine eigene Domain kaufst und konfigurierst du selbst.

## Vorbereitung

1. Eine Browser-Wallet: MetaMask oder eine beliebige EVM-Wallet. Die Website gehört zur Wallet-Adresse; Entwurf speichern, Veröffentlichen und Löschen brauchen eine Signatur. Beobachtungs-Wallets können nicht signieren.
2. Projektinfos: Projektname (maximal 6 Zeichen) und ein Satz zur Einordnung; bleibt die Beschreibung leer, wird sie aus On-Chain-Daten ergänzt.
3. Vertragsadresse (optional): Damit liest die Seite Name, Symbol und Dezimalstellen. Ohne sie lässt sich die Seite trotzdem anlegen, nur ohne Token-Daten.
4. Domain-Präfix: nur Buchstaben, Zahlen und Bindestriche, wer zuerst kommt, mahlt zuerst; die Standardadresse ist `{Präfix}.gtokensite.com`. Eine eigene Domain kaufst du selbst und setzt im DNS einen CNAME: Name `www`, Ziel `sites.gtokentool.com`.
5. Vorlage und Theme: 3 Vorlagen (Coral Chain, Cartoon Token, Field Journal), jede mit 3 Themes; das Logo ist optional – ohne Logo entsteht ein Platzhalterblock aus den Initialen.

## Schritte

### 1. Wallet verbinden

Veröffentlichungsseite öffnen und Wallet verbinden. Sobald die Adresse oben rechts steht, zeigt „Eigentümer-Wallet“ genau diese Adresse, und alle Speicher- und Veröffentlichungsvorgänge werden damit signiert.

<figure><img src="../../.gitbook/assets/site-form-2026-12.png" alt=""><figcaption><p>Links die Infos, rechts die Live-Vorschau</p></figcaption></figure>

### 2. Projektinfos eintragen

Nacheinander Projektname, Vertragsadresse (optional), Netzwerk, Projekttyp und die Ein-Satz-Beschreibung eintragen, dann das Domain-Präfix setzen oder „Aus Projektnamen übernehmen“ klicken; Logo bei Bedarf hochladen.

### 3. Vorlage und Theme wählen

Unter „Vorlage“ eine Vorlage anklicken, unter „Theme“ die Farbwelt wählen. Die Checkliste rechts prüft parallel Vorlage, Texte, Projektname, Compliance und SEO.

<figure><img src="../../.gitbook/assets/site-templates-2026-12.png" alt=""><figcaption><p>3 Vorlagen, 3 Themes – ein Klick genügt zum Wechseln</p></figcaption></figure>

### 4. Texte, SEO und Kontakt feinjustieren

„Texte“, „SEO“ und „Kontakt“ sind bereits automatisch gefüllt und lassen sich aufklappen und ändern. Kontakt darf leer bleiben; gefüllt erscheint er im Footer der Website. Die Compliance-Prüfung stoppt Formulierungen, die Renditen versprechen.

### 5. Domain eintragen und veröffentlichen

Unter „Veröffentlichen“ das Subdomain-Präfix prüfen; für eine eigene Domain diese eintragen und beim Anbieter den CNAME wie beschrieben setzen.

Auf „Website veröffentlichen“ klicken (oder zuerst „Entwurf speichern“) und in der Wallet signieren. Veröffentliche erst, wenn alle Checks grün sind; danach lautet die Adresse `{Präfix}.gtokensite.com`.

<figure><img src="../../.gitbook/assets/site-publish-2026-12.png" alt=""><figcaption><p>Subdomain, eigene Domain und Veröffentlichen-Button</p></figcaption></figure>

## Ergebnis und Hinweise

* Die Standardadresse ist `{Präfix}.gtokensite.com`; eine eigene Domain braucht die DNS-Auflösung – meist 10 Minuten, bei frisch registrierten Domains bis etwa 1 Stunde.
* Nach Änderungen am Entwurf erneut veröffentlichen: Die Live-Seite wird aus demselben Projekt aktualisiert, neu anlegen musst du nichts.
* Die Website gehört zur Wallet; mit einer anderen Wallet siehst du fremde Seiten nicht. Löschen braucht ebenfalls eine Signatur.
* Das Veröffentlichen selbst ist kostenlos; eigene Domain und Verlängerung liegen bei dir.
* In den Texten keine Renditeversprechen oder Kapitalgarantien – die Compliance-Prüfung stoppt das.

## FAQ

### F: Muss ich Webseiten schreiben können?

**A:** Nein. Vorlage wählen, Projektinfos eintragen, der Rest entsteht automatisch; die Texte kannst du anpassen.

### F: Woher kommen die Inhalte?

**A:** Name, Symbol, Gesamtmenge und Vertragsadresse werden on-chain gelesen – die Seite kann also nicht vom Vertrag abweichen.

### F: Wird die Seite indexiert?

**A:** Ja. Sie liefert echtes HTML mit eigenen Meta-Daten, und vor dem Veröffentlichen läuft ein SEO-Check.

### F: Kann ich nach dem Veröffentlichen noch ändern?

**A:** Ja. Entwurf anpassen und erneut veröffentlichen – die Live-Seite wird aus demselben Projekt aktualisiert.

### F: Wie richte ich eine eigene Domain ein?

**A:** Domain selbst kaufen und im DNS einen CNAME setzen: Name `www`, Ziel `sites.gtokentool.com`. Erst nach der Auflösung öffnet die Domain die Website.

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
