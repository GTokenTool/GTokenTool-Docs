---
description: "Vendez avec un portefeuille et achetez avec plusieurs autres dans un même Jito Bundle."
---

# Vente puis achat groupé (bundled buy) sur Pump

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/pump/pumpSellAndBuy)** <!-- tool-cta -->

« Vendre puis racheter » vend le token avec un portefeuille et achète avec plusieurs autres portefeuilles dans le même Jito Bundle : la vente et les achats se font dans le même bloc. Chaque portefeuille acheteur utilise ses propres fonds et sa propre quantité. Les frais affichés sur la page sont de **0.005 SOL** ; le formulaire précise : **0.005 SOL** de frais de service par portefeuille acheteur coché (0.001 SOL pour les abonnés), payés en une fois par le **portefeuille vendeur** ; le pourboire (bribe) est facturé une seule fois par cycle, également par le portefeuille vendeur. Le formulaire vide ne comporte pas de liste déroulante DEX.

## Prérequis

1. Un ordinateur ou un téléphone, avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. L’adresse de contrat du token ; un portefeuille vendeur qui détient ce token ; un ou plusieurs portefeuilles acheteurs approvisionnés en SOL.
3. Le portefeuille vendeur doit couvrir : le total des frais de service, le pourboire du cycle et les frais de réseau.
4. **Frais** : « Frais 0.005 SOL » en bas de page. Texte du formulaire : les frais de service sont facturés par portefeuille acheteur coché, à raison de 0.005 SOL chacun (0.001 SOL pour les abonnés), le total étant payé en une fois par le portefeuille vendeur ; le pourboire est facturé une seule fois par cycle, par le portefeuille vendeur, quel que soit le nombre de portefeuilles acheteurs cochés ; les frais de réseau sont prélevés séparément sur chaque transaction. Le guide ajoute : 0.005 SOL × nombre d’adresses d’achat (VIP 0.001), réglés en une fois par le portefeuille vendeur. Paliers de pourboire : **0.0001 / 0.0003 / 0.0008** SOL.

## Étapes

### 1. Ouvrir la page Vendre puis racheter

Ouvrez : [https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

Le titre de la page est « Vendre puis racheter ». Sans connexion, l’action principale affiche **Connect**. Le formulaire vide ne comporte pas de sélecteur DEX.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="Page Vendre puis racheter, non connectée"><figcaption><p>Page avant connexion : adresse du token, portefeuille vendeur, portefeuilles acheteurs et pourboire d’accélération ; l’action principale est Connect</p></figcaption></figure>

### 2. Saisir l’adresse du token

Dans « 01 Adresse du token », renseignez-la en suivant l’indication « Sélectionnez ou saisissez l’adresse du token ».

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="Champ d’adresse du token vide"><figcaption><p>Saisir l’adresse du token à vendre puis racheter</p></figcaption></figure>

### 3. Facultatif : acheter vers une adresse spécifique

Si nécessaire, ouvrez ou renseignez « Acheter les tokens vers une adresse spécifique (facultatif) ». Sans valeur, l’achat suit la logique par défaut de la page et arrive sur chaque portefeuille acheteur.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="Champ facultatif d’adresse de réception"><figcaption><p>« Acheter les tokens vers une adresse spécifique (facultatif) »</p></figcaption></figure>

### 4. Configurer le portefeuille vendeur

Dans « Paramètres du portefeuille vendeur », saisissez la « Clé privée » du portefeuille vendeur et la « Quantité à vendre / TOKEN » (le bouton MAX est disponible). À l’état vide, l’adresse et le solde du portefeuille ne sont pas affichés.

{% hint style="warning" %}
Ne saisissez votre clé privée que sur la page officielle. Le portefeuille vendeur paie aussi les frais de service et le pourboire du cycle : prévoyez assez de SOL.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="Formulaire du portefeuille vendeur vide"><figcaption><p>Clé privée et quantité à vendre du portefeuille vendeur ; le solde reste vide tant que rien n’est saisi</p></figcaption></figure>

### 5. Importer les portefeuilles acheteurs

Dans « 02 Paramètres des portefeuilles acheteurs », cliquez sur « Importer des portefeuilles ». Vous pouvez aussi utiliser « Actualiser les portefeuilles », « Tout supprimer », « Transférer » et « Collecter ». L’état vide indique qu’aucun portefeuille n’est importé et invite à cliquer sur « Importer des portefeuilles ». Le tableau comporte notamment les colonnes case à cocher, adresse, solde SOL et quantité d’achat.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="Liste des portefeuilles acheteurs vide"><figcaption><p>Liste vide : cliquez sur « Importer des portefeuilles » pour ajouter des portefeuilles et saisir les quantités d’achat</p></figcaption></figure>

### 6. Vérifier les frais et le pourboire d’accélération

Explication des frais dans le formulaire (texte d’origine) :

* Frais de service : facturés par portefeuille acheteur coché, 0.005 SOL chacun (0.001 SOL pour les abonnés), le total étant payé en une fois par le portefeuille vendeur.
* Pourboire (bribe) : facturé une seule fois par cycle, par le portefeuille vendeur, quel que soit le nombre de portefeuilles acheteurs cochés.
* Frais de réseau : prélevés séparément sur chaque transaction, sur le portefeuille qui l’envoie.

Dans « 03 Pourboire d’accélération », choisissez un palier ou une valeur personnalisée. Sans connexion, l’action principale affiche **Connect** ; les frais en bas de page sont de **0.005 SOL**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="Frais et pourboire d’accélération"><figcaption><p>Vérifier les frais de service et le pourboire, puis choisir le pourboire d’accélération ; sans connexion, Connect s’affiche et les frais sont de 0.005 SOL</p></figcaption></figure>

## Résultat et points importants

* La vente et les achats sont envoyés dans le même Jito Bundle : l’ensemble réussit ou échoue ensemble.
* Les frais de service sont calculés sur les **portefeuilles acheteurs cochés** et payés par le portefeuille vendeur : vérifiez qu’il dispose d’assez de SOL.
* Le formulaire vide ne comporte pas de liste déroulante DEX.
* Ce tutoriel ne montre ni signature ni résultat envoyé.

## Questions fréquentes

### Q : Sur quoi portent les frais de service et qui les paie ?

**R :** 0.005 SOL par portefeuille acheteur coché (0.001 pour les abonnés), payés en une fois par le portefeuille vendeur ; le pourboire est facturé une fois par cycle, également par le portefeuille vendeur. Le guide indique : « 0.005 SOL × nombre d’adresses d’achat (VIP 0.001), réglés en une fois par le portefeuille vendeur ».

### Q : Le formulaire vide comporte-t-il une liste déroulante DEX ?

**R :** Non.

### Q : « Acheter les tokens vers une adresse spécifique » est-il obligatoire ?

**R :** Non, le champ est facultatif.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [s’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, pour quelque raison que ce soit et à sa seule discrétion, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion disponible sur sa plateforme. Le prix des actifs virtuels est très volatil : investir ou trader des actifs virtuels comporte des risques importants. **Investissez avec prudence.**
