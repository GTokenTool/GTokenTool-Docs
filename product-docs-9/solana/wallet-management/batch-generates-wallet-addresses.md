---
description: "Solana-Wallet-Adressen samt privaten Schlüsseln lokal im Batch erzeugen, als Excel exportieren und ohne Servicegebühr nutzen."
---

# Wallet-Adressen im Batch erstellen

Das Tool **Wallets im Batch erzeugen** von GTokenTool generiert mehrere Solana-Adressen und private Schlüssel direkt im Browser: Anzahl eintragen, auf „Wallets erzeugen“ klicken und anschließend „Excel exportieren“. Praktisch für temporäre Adressmatrizen, Airdrop-Verteilungen und Ähnliches.

Die Servicegebühr der Plattform beträgt **keine**. Die Erzeugung läuft vollständig lokal; die Plattform erhält weder Seed-Phrase noch private Schlüssel.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=7WbdDzfv_20" %}

## Vorbereitung

1. Ein Rechner oder Smartphone mit Browser genügt (dieses Tool **braucht keine verbundene Wallet**).
2. Exportiere die Wallets direkt nach der Erzeugung und sichere sie gut; nutze sie besser nur als temporäre Wallets und bewahre dort keine Kernassets auf.
3. Netzwerk **Solana Mainnet** wählen. Demo-Screenshots können „Connect“ ohne echte Verbindung zeigen; das Tool selbst verlangt keine Verbindung.

## Schritte

### 1. Seite „Wallets im Batch erzeugen“ öffnen

Öffne: [https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

Prüfe oben rechts, dass die Sprache Chinesisch und das Netzwerk **Solana Mainnet** ist. Die Seite weist darauf hin, dass die Erzeugung vollständig auf deinem lokalen Rechner stattfindet.

<figure><img src="../../.gitbook/assets/01-batch-create-wallet-form.png" alt="Formular zum Erzeugen von Wallets im Batch"><figcaption><p>SOL-Wallet-Adressen im Batch erzeugen (Anzahl eingeben / Wallets erzeugen / Excel exportieren)</p></figcaption></figure>

### 2. Anzahl eingeben und erzeugen

Trage unter „Anzahl eingeben“ die gewünschte Zahl an Wallets ein und klicke auf „Wallets erzeugen“. Die Seite listet die Adressen und privaten Schlüssel (Base58) auf.

{% hint style="warning" %}
Das Ergebnis enthält private Schlüssel. Mach keine Screenshots zum Weitergeben und arbeite nicht auf fremden Geräten. Exportiere die Wallets direkt nach der Erzeugung als Backup.
{% endhint %}

### 3. Excel exportieren und sichern

Klicke auf „Excel exportieren“ und speichere Adressen und private Schlüssel lokal. Prüfe, dass die Datei sich öffnen lässt, bevor du die Seite schließt.

{% hint style="info" %}
Private Schlüssel und Erzeugung laufen lokal im Frontend; die Plattform speichert deine privaten Schlüssel nicht. Nutze erzeugte Wallets besser nur vorübergehend und wirf sie danach weg; für langfristige Nutzung musst du selbst sauber sichern.
{% endhint %}

## Ergebnis und Hinweise

* Wenn die Seite Adressen und private Schlüssel auflistet und die Excel-Datei sich öffnen lässt, ist die Erzeugung abgeschlossen.
* Die Servicegebühr ist keine; für spätere On-Chain-Aktionen brauchst du weiterhin eigenes SOL für Netzwerkgebühren.
* Nutze niemals nicht gesicherte private Schlüssel für größere Beträge.

## FAQ

### F: Haben die erzeugten Wallets private Schlüssel, und wie exportiere ich sie?

**A:** Ja. Zu jedem Wallet entsteht ein eigener privater Schlüssel; speichere sie nach der Erzeugung über „Excel exportieren“.

### F: Werden private Schlüssel auf die Plattform hochgeladen?

**A:** Nein. Erzeugung und Umgang mit den Schlüsseln passieren im lokalen Browser; die Plattform lädt oder speichert keine privaten Schlüssel.

### F: Kann ich die Wallets für Kernassets verwenden?

**A:** Davon raten wir ab. Behandle sie als temporäre Wallets; für längere Nutzung sichere private Schlüssel bzw. Seed-Phrase offline und prüfe, dass das Backup vollständig ist.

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
