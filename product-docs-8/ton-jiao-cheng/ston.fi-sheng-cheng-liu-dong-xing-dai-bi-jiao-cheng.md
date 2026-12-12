---
description: "Ajoutez de la liquidité à un token TON sur STON.fi et générez des LP Token : la procédure complète."
---

# Générer un token de liquidité sur STON.fi

**[Ouvrir l'outil](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

STON.fi est l’un des principaux DEX AMM de l’écosystème TON : il permet de créer un pool, d’ajouter et de retirer de la liquidité avec du TON et n’importe quel Jetton. Après un ajout de liquidité, vous recevez des LP Token qui représentent votre part du pool ; les commissions générées par les échanges se reflètent dans la valeur des LP Token.

Ce tutoriel suit l’ordre « connecter le portefeuille → choisir le token → saisir la quantité → confirmer » et décrit le parcours complet d’ajout de liquidité sur STON.fi jusqu’à la génération des LP Token.

## Prérequis

1. Un portefeuille TON : Tonkeeper ([tutoriel d’installation](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), OpenMask ou MyTonWallet.
2. Du TON mainnet pour payer le gas ; prévoyez idéalement au moins 5 à 10 TON.
3. La paire de tokens que vous souhaitez fournir, avec des valeurs à peu près équivalentes des deux côtés.
4. Vérifiez l’adresse du contrat et les quantités ; la création du pool, gas compris, coûte généralement environ 1.7 TON en plus, et il faut au moins 2.7 TON dans le portefeuille pour lancer la transaction.
5. Sécurité : téléchargez le portefeuille depuis les canaux officiels, testez d’abord avec de petits montants avant d’engager des sommes importantes, et conservez la phrase de récupération hors ligne.

## Étapes

### 1. Connecter le portefeuille

Ouvrez le site officiel de STON.fi : [https://app.ston.fi/pools](https://app.ston.fi/pools) , puis cliquez sur `Connect Wallet` en haut à droite pour connecter le portefeuille.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

Une liste de portefeuilles s’affiche : choisissez Tonkeeper (ou l’extension que vous avez installée), une fenêtre s’ouvre, puis cliquez pour connecter le portefeuille.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. Générer de la liquidité

Cliquez sur `Add liquidity` et choisissez le token à ajouter au pool.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

Saisissez l’adresse du contrat du token et déterminez la quantité à ajouter.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. Confirmer la transaction

Une fois les informations vérifiées, cliquez sur `Confirm` : la fenêtre du portefeuille s’ouvre, confirmez-y l’opération.

## Résultat et points importants

* Après confirmation dans le portefeuille, la présence du LP Token correspondant sur la page du pool signifie que la liquidité a bien été ajoutée.
* La création du pool, gas compris, coûte généralement environ 1.7 TON en plus ; il faut au moins 2.7 TON dans le portefeuille pour lancer la transaction.
* La valeur des LP Token évolue avec le ratio des actifs du pool : c’est normal pour un pool AMM, pertes impermanentes comprises. Les commissions se reflètent dans la hausse de valeur des LP Token et ne sont pas affichées séparément par STON.fi.
* Si vous préférez ne pas passer par STON.fi, le site TON de GTokenTool propose aussi des outils de liquidité, avec 2 TON de frais de service par opération et le gas on-chain en plus : [Créer de la liquidité](https://ton.gtokentool.com/fluidity/create) · [Ajouter de la liquidité](https://ton.gtokentool.com/fluidity/add) · [Retirer la liquidité](https://ton.gtokentool.com/fluidity/remove) · [Brûler la liquidité](https://ton.gtokentool.com/fluidity/burn)

## Questions fréquentes

### Q : Mon token n’a pas d’avatar sur STON, que faire ?

**R :** Il faut déposer une demande auprès de STON et que le pool contienne plus de 10 000 U de liquidité pour entrer dans la liste par défaut et obtenir un avatar. Lien du formulaire : [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### Q : La création de liquidité indique un solde insuffisant ?

**R :** Créer un pool sur STON, gas compris, coûte environ 1.7 TON en plus : il faut au moins 2.7 TON dans le portefeuille pour lancer la transaction.

### Q : Les échanges sur STON sont-ils payants ?

**R :** Chaque transaction coûte 0.3 % de frais : 0.2 % alimentent le pool et rémunèrent les fournisseurs de liquidité, 0.1 % reviennent au protocole STON.fi.

### Q : Pourquoi la valeur de mes LP Token change-t-elle ?

**R :** C’est normal pour un pool AMM : la valeur suit le ratio des actifs du pool, pertes impermanentes comprises.

### Q : Pourquoi je ne vois pas de rendement après l’ajout de liquidité ?

**R :** Le rendement se traduit par la hausse de la valeur des LP Token eux-mêmes ; STON.fi n’affiche pas séparément les commissions perçues.

### Q : Quel est le montant minimum de liquidité à ajouter ?

**R :** En théorie, il n’y a pas de minimum, mais si la part de gas devient trop élevée l’opération n’est pas rentable : visez au moins l’équivalent de 10 TON.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoignez le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [Abonnez-vous à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et investir ou trader ces actifs comporte un risque majeur. **Investissez avec prudence.**
