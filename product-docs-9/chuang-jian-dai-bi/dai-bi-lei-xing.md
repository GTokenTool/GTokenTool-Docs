---
description: "Mechanik und Auswahlhilfe für die 7 Token-Typen von GTokenTool: Standard, Blackhole-Dividende, Marketing, Holder-Dividende, LP-Dividende, Zins, NFT-Dividende."
---

# Token-Typen (7 Varianten)

Du legst den Typ einmal unter „Token-Typ wählen“ auf der Erstellungsseite fest; er bestimmt Handelsmechanik und Gebührenstruktur des Vertrags. Ein falscher Typ lässt sich nur durch ein neues Deployment korrigieren – prüfe deinen Bedarf deshalb vorher an der Tabelle.

## Video-Tutorial

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Typ | Mechanik | Passt zu | Gebühr BSC | Hinweis |
| --- | --- | --- | --- | --- |
| [Standard-Token](../evm/start/duo-lian-zhi-chi.md) | keine Handelssteuer, keine Zusatzmechanik, sauberer Vertrag | Projekte, die einen universellen Vertrag brauchen und selbst betreiben | 0,05 BNB | Wallet, DEX und Block-Explorer erkennen ihn als Standard-Token |
| [Blackhole-Dividende](black-hole-dividends.md) | Handelsgebühr geht in die Blackhole-Adresse und wird verbrannt, daraus entsteht Dividenden-Gewicht für Holder | deflationäres Modell, bei dem das Handelsvolumen die Holder belohnt | 0,01 BNB; beim Handel 0,25 % Abzug | komplexe Logik, höheres Gas beim Handeln, auf Chains mit teurem Gas nicht empfohlen |
| [Marketing-Token](liquidity-generator-token.md) | Handelssteuer fließt in die Marketing-Wallet und wird automatisch für Rückkäufe und Liquidität genutzt | langfristiges Werbebudget, laufende Betriebsmittel | 0,05 BNB | Kauf- und Verkaufssteuer getrennt einstellbar |
| [Holder-Dividende](baby-token.md) | Handelssteuer wird anteilig als gängiger Token an die Holder ausgeschüttet | Community-Projekte, Anreiz zum langfristigen Halten | 0,05 BNB | Mindestausschüttung und Mindestbestand einstellbar; höheres Gas |
| [Liquidität hinzufügen (LP-Dividende)](add-pool-lp-dividend-token.md) | Handelssteuer wird anteilig an die LP-Halter verteilt | tieferen Pool aufbauen, Slippage senken | 0,05 BNB | Nutzer müssen erst Liquidität hinzufügen, sonst gibt es keine LP zum Verteilen |
| [Zins-Token (Zinseszins)](interest-bearing-token.md) | Halten genügt: das Guthaben verzinst sich automatisch und wächst mit der Zeit | langfristiges Halten statt schnellem Verkauf | 0,05 BNB | Parameter vor dem Start änderbar, danach gesperrt; ohne Zinseszins keine Zinsen, später aktivierbar |
| [NFT-Dividende + LP-Dividende](nft-dividend-token.md) | Handelssteuer geht gleichzeitig an NFT-Holder und LPs | bestehende NFT-Community, NFT und Token verknüpfen | 0,05 BNB | NFT-Vertrag muss vorher existieren; Gewichtung NFT zu LP einstellbar |

Die Preise in der Tabelle gelten für den Standard-Token auf BSC. Auf ETH, Base und Arbitrum sind es 0,02 ETH, auf X Layer 0,2 OKB, auf Core 1 CORE; für andere Chains und andere Typen gilt die Erstellungsseite. Gas kommt extra dazu. Welche der 7 Typen je Chain tatsächlich wählbar sind, zeigt ebenfalls die Erstellungsseite.

## So wählst du: drei Fragen vorab

1. **Brauchst du eine Handelssteuer?** Wenn nicht, nimm den Standard-Token – einfacherer Vertrag und weniger Einschränkungen bei späteren Tools.
2. **Wer soll die Steuer bekommen?** Holder → Holder-Dividende; Werbung → Marketing-Token; tieferer Pool → LP-Dividende; Deflation → Blackhole-Dividende.
3. **Gibt es noch andere Assets?** Mit einer NFT-Community kannst du die NFT-Dividende dazunehmen; Zinseszins-Wachstum bekommst du mit dem Zins-Token.

## Die Rate ist kein Plattform-Anteil

Die 0,25 %, die der Blackhole-Token vom Handelsvolumen abzieht, führt der Token-Vertrag selbst aus – das ist nicht die Servicegebühr der Plattform. Die Servicegebühr fällt einmalig beim Deployment an; Beträge stehen unter [Servicegebühren](../fu-wu-fei-yong.md).

## FAQ

### F: Lässt sich die Steuer nachträglich ändern, wenn ich einen Typ mit Steuer gewählt habe?

**A:** Das hängt davon ab, ob der Vertrag des Typs eine Änderung vorsieht – die Erstellungsseite weist darauf hin. Ohne Änderungsfunktion steht die Steuer beim Deployment fest.

### F: Wann sind die Parameter beim Zins-Token fixiert?

**A:** Vor dem Start des Zinseszinses kannst du die Verteilungsparameter ändern; mit dem Start sind sie gesperrt. Zinseszins abschalten stoppt nur die Zinsen, ein späteres Wieder-Einschalten ist möglich.

### F: Kann ich auf einer Chain Standard- und Dividenden-Token parallel ausgeben?

**A:** Ja. Zwei getrennte Deployments ergeben zwei unabhängige Verträge, jede Ausgabe kostet einmal die Servicegebühr.

### F: Wie kombiniere ich Typ und Chain?

**A:** Der Typ gilt auf allen EVM-Chains, der Ablauf ist identisch. Wähle zuerst hier den Typ und dann Chain und Einstieg in der [Anleitung zur Token-Ausgabe pro Chain](biao-zhun-dai-bi/README.md).

