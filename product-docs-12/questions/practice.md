---
description: "Van het openen van de aanmaakpagina tot een geslaagde deploy: wallet verbinden, parameters invullen en kosten bevestigen"
---

# Uitgifte in de praktijk

Van het openen van de aanmaakpagina tot een geslaagde deploy: wallet verbinden, parameters invullen en kosten bevestigen. De stappen zelf staan in de tutorials per functie.

## Gerelateerde tutorials

- [Standaardtoken](../chuang-jian-dai-bi/standard-token.md)
- [Tokentypes vergelijken](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Servicekosten](../fu-wu-fei-yong.md)

Dit onderdeel gaat over het technische traject van een uitgifte, van ketenkeuze tot deploy, in gewone taal uitgelegd. De belangrijkste vragen:

### 1. De basisparameters

* **Volledige naam:** de naam van het token, zoals Bitcoin. Mag in het Nederlands, in het Engels of een combinatie.
* **Afkorting:** het symbool van het token, zoals BTC of ETH. Ook hier mag je zelf kiezen.
* **Totale voorraad:** het maximale aantal tokens; we raden 1 miljard tot 10 miljard aan. (Het aantal komt in één keer op je adres; je kunt het niet in delen uitgeven of laten minen.)
* **Decimalen:** de kleinste eenheid waarin het token te splitsen is; laat de standaardwaarde staan.
* **Logo:** sommige ketens ondersteunen een logo, zoals Solana; andere niet, zoals BSC. Ook met logo is het niet gezegd dat het overal getoond wordt.

### 2. Wat de geavanceerde functies doen

* **Extra minten:** je kunt onbeperkt bijmaken, dus er is geen maximum aan het aantal tokens.
* **Blacklist:** staat een adres op de blacklist, dan kan dat adres geen tokens meer versturen of verkopen.
* **Whitelist:** staat een adres op de whitelist, dan is het vrijgesteld, bijvoorbeeld van belasting of van de maximale holdings.
* **Burn-kosten:** een deel van elke transactie gaat naar het burnadres, wat een deflatoir effect geeft.
* **Marketingkosten:** een deel van elke transactie gaat automatisch naar de marketingwallet, voor promotie door het project.
* **Terugvloei-kosten:** een deel van elke transactie wordt automatisch aan de pool toegevoegd, zodat er altijd liquiditeit is.
* **Holding-dividendkosten:** een deel van elke transactie koopt het dividendtoken en keert dat uit aan de houders.
* **LP-dividendkosten:** een deel van elke transactie koopt het dividendtoken en keert dat uit aan de LP-houders.
* **Maximale holdings:** hoeveel tokens één walletadres maximaal mag houden, om te voorkomen dat een «whale» het token naar zijn hand zet.
* **Verwijzingsbonus:** gebruikers kunnen via een airdrop een boven- en onderrelatie vastleggen; handelt de onderliggende partij, dan krijgt de bovenliggende partij een deel van de kosten. Je kunt maximaal 3 niveaus toevoegen; de verwijzingsbelasting wordt in % opgegeven.
* **Handel handmatig openen:** na het aanmaken van de liquiditeitspool moet je deze functie aanzetten, anders kan het token niet verhandeld worden.
* **Meer houdersadressen:** bij elke transactie wordt de kleinste eenheid token naar willekeurige adressen gestuurd om het aantal houders te laten groeien; maximaal 10.
* **Botkillers:** bij het openen van de handel worden adressen die binnen korte tijd kopen als «bot» gemarkeerd en geblokkeerd, zodat bots de start niet kunnen verstoren.
* **Standaardtoken:** geen functies, belasting of autoriteiten; een puur token met een volledig groene risicocheck.
* **Holding-dividend:** houd je het token, dan krijg je dividend in een ander token (zoals USDT of BNB).
* **Marketing-terugvloeitoken:** dit model laat je een belasting instellen die automatisch liquiditeit toevoegt, zodat de pool nooit leegloopt. Met een marketingbelasting maak je extra inkomsten voor het project.
* **LP-dividendtoken:** adressen die liquiditeit toevoegen en LP worden, krijgen extra tokenbeloningen (meestal USDT of BNB).
* **Holding-rentetoken:** houd je het token, dan wordt er automatisch bijgemunt en groeit je saldo. (De eerste dividenden komen uit transacties, de samengestelde rente komt uit het bijminten.)
* **NFT-dividend + LP-dividend:** het token dat je uitkeert, moet een pool hebben in het gekozen handelspaar, of hetzelfde token als de basispool zijn: een U-pool keert U uit, een BNB-pool WBNB.
* **Burn-dividend:** stuur je tokens naar het burnadres, dan krijg je recht op dividend.
* **314-protocol:** een tokencontract waarmee je ook zonder Swap kunt handelen.
* **Runes:** je stuurt BNB of ETH naar het presaleadres om te minten en krijgt tokens terug (een manier om voor de start van een project geld op te halen).
* **Basispool-burn:** in de liquiditeitspool wordt periodiek een deel van de tokens gebrand; blijft de andere kant van de pool (USDT of BNB) gelijk, dan stijgt de tokenprijs automatisch.
* **LP-mining:** word je LP door liquiditeit toe te voegen, dan krijg je miningbeloningen.

### 3. Verschillen tussen blockchains

* **EVM-ketens (BSC, ETH, Base, X Layer enz.)**
  * Voordelen: de meeste functies, geschikt voor complexe contractlogica;
  * Nadelen: hogere kosten en meer handelingen;
  * Bijzonderheden: meestal wordt een logo niet direct ondersteund.
* **Solana**
  * Voordelen: populair; logo instelbaar; tokens met een stabiele prijs zijn mogelijk;
  * Nadelen: beperkte functies, alleen standaardtoken, feetoken (Token2022) en holding-dividend;
  * Bijzonderheden: wel blacklist, extra minten en het bijwerken van tokeninfo.
* **Sui**
  * Voordelen: logo instelbaar; tokens met een stabiele prijs zijn mogelijk;
  * Nadelen: één type token, geen belasting instelbaar;
  * Bijzonderheden: wel blacklist, extra minten en het bijwerken van tokeninfo.
* **TRON**
  * Voordelen: logo en beschrijving instellen en later aanpassen;
  * Nadelen: uitgifte is duur; weinig functies, op dit moment alleen standaardtokens en tokens met alleen transactiekosten;
  * Bijzonderheden: namen die een URL zijn, kopietokens en Chinese namen worden makkelijk geblokkeerd.
* **TON**
  * Voordelen: logo mogelijk;
  * Nadelen: weinig functies, één type token;
  * Bijzonderheden: extra minten en tokeninfo bijwerken.
