---
description: "Verwijder meerdere PumpSwap LP-posities uit je wallet in één keer; servicekosten 0.001 SOL per gekozen positie."
---

# Solana: liquiditeit in bulk verwijderen

**[Tool openen](https://sol.gtokentool.com/nl/liquidityManagement/batchRemove)** <!-- tool-cta -->

De tool **liquiditeit in bulk verwijderen** van GTokenTool scant je huidige wallet op **PumpSwap**-LP-posities en laat je meerdere posities in één keer terugtrekken. Wat vergrendeld is, wordt niet in bulk verwijderd; wacht tot de vergrendeling afloopt en handel het af via het beheer van locks.

De servicekosten van het platform bedragen **0.001 SOL per gekozen positie** (samenvatting op de pagina: `Servicekosten 0.001 SOL × N`). Netwerkkosten betaal je apart.

## Vereisten

1. Een wallet met PumpSwap-LP ([installatiehandleiding voor Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), **Solana Mainnet**.
2. Reserveer `0.001 SOL × aantal posities` plus netwerkkosten.
3. Wil je maar één positie in een pool verwijderen die geen PumpSwap-pool is, gebruik dan [liquiditeit verwijderen](remove-liquidity.md).

## Stappen

### 1. Open de bulkpagina en verbind je wallet

Open de pagina: [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="Leeg formulier voor liquiditeit in bulk verwijderen"><figcaption><p>Liquiditeit in bulk verwijderen (posities 0 / servicekosten 0.001 SOL × 0)</p></figcaption></figure>

### 2. Bekijk het overzicht en de lijst met posities

Na het verbinden toont de pagina alle PumpSwap-posities met een LP-saldo boven 0, met onderscheid tussen verwijderbaar, gedeeltelijk vergrendeld en volledig vergrendeld. Vergrendelde LP komt niet in de bulkverwijdering terecht.

### 3. Vink de posities aan die je wilt verwijderen

Elke positie kun je apart aanvinken. De bulkpagina verwijdert **alle** LP van de aangevinkte posities; een deel terugtrekken kan niet. Wil je een deel verwijderen, gebruik dan de pagina voor één pool.

### 4. Controleer de samenvatting en onderteken

Controleer "Geselecteerd" en "Servicekosten 0.001 SOL × N", start de actie en bevestig in je wallet. Elke pool is meestal een aparte transactie, dus je wallet kan meerdere handtekeningen achter elkaar vragen.

## Resultaat en aandachtspunten

* De teruggetrokken SOL en tokens komen in je huidige wallet terecht.
* Vergrendelde LP moet je na het aflopen van de vergrendeling ophalen of verwerken in [Locks beheren](https://sol.gtokentool.com/zh-CN/locks/managementLock).

## Veelgestelde vragen

### V: Kan ik maar een deel van de posities kiezen?

**A:** Ja, vink gewoon de vakjes aan van de posities die je wilt.

### V: Waarom zijn er meerdere transacties?

**A:** Elke pool gaat apart on-chain; de pagina verstuurt ze één voor één.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor om deze kennisgeving op elk moment en naar eigen goeddunken, om welke reden dan ook, te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> De informatie hierboven is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk; beleggen en handelen in virtuele activa brengt grote risico's met zich mee. **Beleg voorzichtig.**
