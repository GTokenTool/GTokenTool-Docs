---
description: "Gli indirizzi Solana non hanno praticamente checksum: prima di inviare vanno controllati per intero, per non finire in un \"indirizzo buco nero\"."
---

# Precauzioni per gli indirizzi Solana

Gli indirizzi dei portafogli Solana usano la codifica Base58 e di solito sono lunghi 43 o 44 caratteri: entrambe le lunghezze possono essere valide.

A differenza di alcune chain con checksum robusti, con Solana è **difficile accorgersi da come è scritto l'indirizzo che manca un carattere**: la stringa modificata resta spesso "formalmente valida" ma non ha alcun rapporto con la chiave privata originale, e gli asset che ci arrivano di solito **non si recuperano** (equivale a un buco nero).

## Consigli operativi

1. Prima di inviare confronta i primi e gli ultimi 4-6 caratteri, oppure usa la rubrica del portafoglio.
2. Prova prima con un importo piccolo e poi manda quello grande.
3. Quando prelevi da un exchange scegli con cura la rete e l'indirizzo **Solana**.
4. Non aggiungere o togliere caratteri a mano per "correggere" la lunghezza.

## Domande frequenti

### D: Sono giusti 43 o 44 caratteri?

**R:** Entrambi possono esserlo, dipende da come è codificato l'indirizzo. Fai riferimento all'indirizzo completo mostrato dal portafoglio e non aggiungere né togliere caratteri.

## Connettiti a GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Community Telegram**: [Entra nel gruppo ufficiale](https://t.me/gtokentool)
* **Twitter (X)**: [Segui le novità](https://x.com/gtokentool)
* **Documentazione ufficiale**: [Consulta la documentazione GitBook](https://docs.gtokentool.com/)
* **Codice open source**: [Visita il repository GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorial**: [Iscriviti al canale YouTube](https://www.youtube.com/@GTokenTool)

> **Avviso sui rischi ed esclusione di responsabilità**
>
> GTokenTool si riserva il diritto di modificare, cambiare o annullare questo avviso in qualsiasi momento, a sua esclusiva discrezione e per qualsiasi motivo, senza preavviso.
>
> Le informazioni sopra riportate sono solo di riferimento; GTokenTool non fornisce alcuna raccomandazione o garanzia su asset virtuali, prodotti o promozioni su questa piattaforma. Il prezzo degli asset virtuali è molto volatile e investire o negoziare asset virtuali comporta rischi elevati. **Investi con prudenza.**
