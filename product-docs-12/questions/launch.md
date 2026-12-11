---
description: "Logo toevoegen, pool toevoegen, vergrendelen en marktkapitalisatie beheren, plus de vragen die na de lancering opkomen"
---

# Listing en omloop

Logo toevoegen, pool toevoegen, vergrendelen en marktkapitalisatie beheren, plus de vragen die na de lancering opkomen. De stappen zelf staan in de tutorials per functie.

## Gerelateerde tutorials

- [Liquiditeit en pool aanmaken](../evm/liquidity/README.md)
- [Vergrendelen](../evm/lock/README.md)
- [Marktkapitalisatie-bot](../evm/market/README.md)

Een token moet na de uitgifte in omloop komen om waarde te krijgen; «klaar» ben je dus niet bij de deploy. Tokenbeheer, handelsondersteuning en het oplossen van problemen bepalen of een project soepel loopt — daar gaat dit deel over.

### 1. Waar staan mijn tokens na de uitgifte?

* Alle tokens komen op het walletadres dat je bij het aanmaken van het token had verbonden.

### 2. Waarom zie ik geen tokens in mijn wallet?

* Niet elke wallet toont tokens automatisch; voeg ze handmatig toe via «token toevoegen».

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. Hoe maak ik het contract open source en verifieer ik de code?

* Elke blockchain stelt andere eisen aan contractverificatie:
* EVM-ketens (BSC, ETH, Base enz.): standaard open source, je hoeft niets te doen;
* X Layer: je moet zelf open source publiceren ([handleiding](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng));
* Solana, Sui en TON: voorlopig niet nodig;
* TRON: je moet zelf open source publiceren ([handleiding](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. Hoe kan het token verhandeld worden?

* Daarvoor moet je een liquiditeitspool voor het token aanmaken. Hoe je een pool toevoegt, verschilt per blockchain en per handelsplatform; lees de tutorials hieronder:
* [Liquiditeit aanmaken op Solana met Raydium AMM (pool toevoegen)](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Liquiditeit aanmaken op Solana met Raydium CPMM (pool toevoegen)](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Liquiditeit toevoegen voor een stablecoin op Solana (CLMM)](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Liquiditeit aanmaken en kopen op Solana met PumpSwap](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Liquiditeit aanmaken op Solana met Meteora DLMM](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Liquiditeit aanmaken op BNB Chain (BSC) en 100% vooraf inkopen](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Een Cetus-stablepool aanmaken op Sui](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. Kan ik tokens versturen zonder pool?

* Ja. Het versturen van tokens hangt niet af van een pool; je kunt ze altijd overmaken.

### 6. Waarom krijgt mijn token een hoog risico?

* Een standaardtoken heeft geen enkel risico. Veel risico- en bewaarplatforms beoordelen op contractautoriteiten, poolgrootte, verdeling van houders en meer, en elke scanner werkt anders; complexe functies (extra minten, blacklist) worden sneller gemarkeerd. Hetzelfde token kan bij OKX probleemloos zijn en bij Binance niet. Maak je je zorgen over de risicoscore, maak dan gewoon een **standaardtoken**.

### 7. Waarom zie ik geen logo bij mijn token?

* Dat verschilt per wallet, keten en platform:
* **Tegen betaling:** sommige platforms (zoals Ave of de TP-wallet) tonen het logo alleen als je betaalt;
* **Automatisch:** sommige platforms (zoals de OKX-wallet) tonen standaard het logo van Solana-tokens;
* **Handmatig uploaden:** sommige ketens (zoals BSC en ETH) vragen je het logo zelf te uploaden, samen met een website en socials ter controle;
* **Data-aanlevering:** sommige platforms (zoals PancakeSwap of de Trust-wallet) halen gegevens uit CMC en CG.
* Voor een logo kun je terecht bij de groepsbeheerder [@xuxugege](https://t.me/xuxugege)

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. Waarom heeft mijn token geen prijs?

* De prijs wordt door het platform bepaald:
* Wel: zodra de pool er is en er gehandeld wordt, tonen Ave, Dextools, GMGN en vergelijkbare platforms een prijs; de OKX-wallet vaak ook;
* Niet: platforms als de TP-wallet tonen pas een prijs bij veel handelsvolume, veel houders en een grote pool; er is geen vaste regel.

### 9. Heb ik een website en whitepaper nodig?

* Dat raden we aan (als budget en techniek het toelaten). Een volwassen tokenproject heeft een website, whitepaper, Telegram-groep, X-account, Medium-blog en Discord.
* Verder kun je:
* een auditbureau vragen om een tokenaudit;
* je token aanmelden bij CMC (CoinMarketCap);
* je token aanmelden bij CG (CoinGecko).

### 10. Kan ik mijn token koppelen aan een offline bedrijf of app?

* Dat hangt af van hoe complex de koppeling is; in de praktijk is het meestal niet haalbaar. Er is technische begeleiding nodig en het token moet ook compliant zijn.

### 11. Kan ik mijn token op andere blockchains gebruiken?

* Technisch kan dat, maar je hebt een cross-chain bridge nodig om het token van de ene naar andere ketens te brengen. Zonder bridge lukt het niet.

### 12. Kan ik een presale doen als ik geen geld heb voor een pool of logo?

* Ja. Met een presale haal je juist met je eigen tokens geld op, dat je vervolgens voor de marketing van het token gebruikt.
* [Runes-presale](https://www.gtokentool.com/createInscription), [IDO-particuliere presale](https://www.gtokentool.com/idov2?chainId=56).

### 13. Wie mag een liquiditeitspool aanmaken?

* In principe elk adres met tokens, maar meestal doet het project het zelf. Heb je «handel handmatig openen» aangezet, dan kan niemand anders dan het project een pool aanmaken.

### 14. Hoe en waar handelen gebruikers nadat ik de pool heb aangemaakt?

Meestal waar jij de pool hebt gemaakt, bijvoorbeeld PancakeSwap voor BSC, Uniswap voor ETH of Raydium voor Solana.

### 15. Kan het token direct in de OKX Web3-wallet of TP-wallet geruild worden?

Niet altijd. Wallets gebruiken geaggregeerde DEX'en die alleen tokens ondersteunen die aan hun eisen voldoen (denk aan TP Swap of de ingebouwde swap van Phantom). Werkt je token niet in een bepaalde wallet, vraag het dan na bij de support van die wallet.

### 16. Hoeveel geld moet er in een pool? Is er een minimum?

Bij de eerste pool bestaat er geen wereldwijd geldend «minimum»: in theorie kan er heel weinig in. Hoeveel je erin stopt (USDT, BNB, ETH enz.) hangt helemaal af van je budget en je doel; er is geen vaste norm.

### 17. Maakt het uit of ik veel of weinig geld in de pool stop?

Over het algemeen: hoe meer geld erin zit, hoe groter de bedragen die gebruikers in één keer kunnen kopen.

* Met 100 USDT in de pool kan een gebruiker per keer 100\~200 USDT aan tokens kopen;
* Met 10 USDT kan een gebruiker per keer maar 10 USDT aan tokens kopen.

### 18. Kan ik met weinig geld in de pool toch grote aankopen mogelijk maken?

* Normaal moet er een gelijkwaardig bedrag aan USDT in de pool staan voordat gebruikers kunnen kopen. Met een stablepool kan het wel.
* Op Solana kan dat via een [CLMM-stablepool](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity): je voegt via «liquiditeit met één token» alleen je eigen munt toe, zonder USDT, en gebruikers kunnen toch kopen. Zo krijg je «kleine pool, grote bedragen».

### 19. Moet ik alle tokens in de pool stoppen? Kan ik een deel reserveren?

Natuurlijk. Bij de eerste pool kun je een willekeurig aantal tokens toevoegen (niet meer dan de totale voorraad); alles hoeft niet in de pool. Hoeveel je reserveert, bepaal je zelf.

### 20. Kan de pool leeggekocht worden? Wat gebeurt er dan?

Door de contractlogica van een pool kan «leeggekocht» niet gebeuren. Het aantal tokens in de pool neemt af bij het kopen, maar de prijs stijgt. Het aantal nadert nul en de prijs stijgt richting oneindig. De pool raakt dus nooit echt leeg, maar er komt steeds minder beschikbaar en de prijs wordt steeds hoger. Meer tokens in de pool? Voeg dan liquiditeit toe.

* <mark style="color:blue;">Belangrijk:</mark> stuur nooit tokens rechtstreeks naar het pooladres; daardoor kan de USDT in de pool verdwijnen.

### 21. Kan ik het geld uit de pool terugkrijgen?

Bij het aanmaken van een pool krijg je een LP-token (liquiditeitsbewijs) dat je aandeel in de pool vertegenwoordigt. Zolang je dat LP-token niet hebt gebrand, kun je de tokens uit de pool altijd opnemen; hoeveel precies, hangt af van wat er op dat moment in de pool zit.

### 22. Waar gaat het geld naartoe als iemand mijn token koopt? Komt dat op mijn adres?

Nee. Een koper stopt het geld in de pool en de pool geeft hem tokens. Bij een verkoop gaat het token de pool in en krijgt de verkoper geld. Alles loopt dus via de pool. Wil je het geld van kopers, dan moet je de liquiditeit uit de pool halen.

* Koper: geld naar de pool, de pool geeft tokens;
* Verkoper: tokens naar de pool, de pool geeft geld;
* Project: alleen door liquiditeit te verwijderen krijg je het geld van kopers.

### 23. Kan ik iemand blokkeren zodat hij mijn token niet kan verkopen?

Als je token een blacklist heeft, ja. Maar dat is riskant: een token met die functie wordt vaak als hoog risico gemarkeerd.

### 24. Hoe wordt de prijs van een token bepaald?

De startprijs hangt af van de verhouding bij de eerste pool. Stop je 100 U en 100 tokens in de pool, dan is de startprijs 1 U. Stop je 100 U en 10000 tokens, dan is de startprijs 0.01 U, enzovoort.

* 100 USDT + 100 tokens → startprijs 1 USDT per token;
* 100 USDT + 10000 tokens → startprijs 0.01 USDT per token.
* De prijs beweegt alleen door vraag en aanbod. Is er meer vraag dan aanbod, dan stijgt de prijs; andersom daalt hij. Simpel gezegd: meer kopen betekent een hogere prijs, meer verkopen een lagere.

### 25. Kan de prijs van een token vastgezet worden?

Met een stablepool blijft de prijs van je token binnen een klein bereik schommelen en dus relatief stabiel.

* [CLMM-stablepool aanmaken op Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Liquiditeit aanmaken op Solana met Meteora DLMM](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Een Cetus-stablepool aanmaken op Sui](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. Ik hoorde dat je op Solana een markt-ID nodig hebt voor een pool. Klopt dat?

Niet helemaal. Op Solana biedt het platform zes pooltypes: AMM, AMM V4, CPMM, CLMM, PumpSwap en DLMM-stablepool. Alleen AMM heeft een markt-ID nodig (je maakt er eerst een aan en betaalt daarvoor). Wil je die kosten vermijden, kies dan een ander type; zie de tutorials hieronder:

* [Liquiditeit aanmaken op Solana met Raydium AMM (pool toevoegen)](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Liquiditeit aanmaken op Solana met Raydium CPMM (pool toevoegen)](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Liquiditeit toevoegen voor een stablecoin op Solana (CLMM)](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Liquiditeit aanmaken en kopen op Solana met PumpSwap](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Liquiditeit aanmaken op Solana met Meteora DLMM](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. Wat is een markt-ID eigenlijk?

Een Openbook Market ID is een unieke ID waarmee je token op DeFi-platforms verhandelbaar is. Aan de hand van die ID herkennen handelsplatforms je liquiditeit, dus één ID hoort bij één handelspaar (zoals USDT/SOL). Het is een overblijfsel uit het verleden en niet verplicht.

* [Tool voor markt-ID](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [handleiding markt-ID](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. Ik heb een pool gemaakt, maar krijg bij het handelen toch «onvoldoende liquiditeit». Hoe kan dat?

Meestal zijn er twee oorzaken:

* De DEX ondersteunt die liquiditeit niet (de geaggregeerde DEX van de OKX-wallet ondersteunt bijvoorbeeld niet elke pool);
* Het transactiebedrag is groter dan wat er in de pool zit; voeg liquiditeit toe of verlaag het bedrag.

### 29. Mijn liquiditeit is een BNB-handelspaar; kan ik met USDT kopen?

* Geen probleem. De pool zet USDT automatisch om naar BNB, dus je kunt vrij wisselen.
