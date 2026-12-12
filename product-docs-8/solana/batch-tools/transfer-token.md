---
description: "Envoi par lots sur Solana : une seule signature pour envoyer des SOL ou des tokens SPL à plusieurs adresses."
---

# Solana : envoyer des tokens par lots

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/batchTool/batchTransfer)** <!-- tool-cta -->

L’outil d’envoi par lots de GTokenTool permet d’envoyer des SOL ou des tokens SPL depuis **un seul portefeuille** vers plusieurs adresses : renseignez le token, collez ou importez les adresses et les montants, confirmez, puis signez lot par lot. Idéal pour les airdrops, la distribution de récompenses et la répartition entre plusieurs adresses.

Les frais de service de la plateforme sont de **0.004 SOL / transaction**. Une transaction peut contenir jusqu’à **19** adresses pour les SOL et jusqu’à **8** adresses pour les tokens SPL ; au-delà, l’envoi est découpé en plusieurs transactions et nécessite plusieurs signatures.

## Tutoriel vidéo

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Les SOL ou tokens SPL à envoyer, ainsi que la liste des adresses de réception.
3. Gardez assez de SOL dans le portefeuille : en plus des frais de service, il faut couvrir les frais de réseau ; si l’adresse de réception est nouvelle, l’envoi de SOL immobilise aussi environ **0.001 SOL** de rent de compte.
4. Choisissez le réseau **Mainnet (Main)**. Les captures de démonstration peuvent afficher « Connect » sans connexion réelle : pour l’opération réelle, connectez le portefeuille et sélectionnez le mainnet.

## Étapes

### 1. Ouvrir l’envoi par lots et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

En haut à droite, choisissez **Solana Mainnet**, puis cliquez sur « Connect » pour connecter le portefeuille. Une fois connecté, la zone de confirmation affiche le solde et les autres informations.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Formulaire d'envoi par lots (actif à envoyer / adresses / confirmation)"><figcaption><p>Formulaire d'envoi par lots (actif à envoyer / adresses / confirmation)</p></figcaption></figure>

### 2. Choisir l’actif à envoyer

Dans « Actif à envoyer », saisissez l’adresse Mint du token ; **laissez vide pour envoyer des SOL**. Le solde correspondant s’affiche. Les tokens SPL Token-2022 avec frais sont pris en charge.

La page vous le rappelle : une nouvelle adresse qui reçoit des SOL pour la première fois consomme environ **0.001 SOL** de rent ; pour un envoi de SOL vers une nouvelle adresse, prévoyez un montant supérieur à **0.002 SOL**, sinon le solde sera trop faible pour un usage ultérieur.

### 3. Saisir les adresses et les montants

Dans la zone « Adresses de réception », saisissez une ligne par destinataire, au format :

```
adresse,montant
```

Vous pouvez aussi ne saisir que les adresses, puis cliquer sur « Remplir automatiquement les montants » pour compléter les montants d’un coup. Options disponibles :

* **Importer un fichier** : importer une liste d’adresses ou de paires « adresse,montant »
* **Effacer** : vider la zone de saisie en cours
* **+ Adresse aléatoire** : générer des adresses aléatoires à titre d’exemple (remplacez-les par de vraies adresses avant l’envoi réel)

Le système déduplique les adresses et affiche leur nombre. La zone « Confirmer » à droite récapitule le total nécessaire, le solde et le nombre d’adresses.

### 4. Remplir automatiquement les montants (facultatif)

Cliquez sur « Remplir automatiquement les montants », puis choisissez :

* **Montant identique** : le même montant pour toutes les adresses
* **Aléatoire dans une plage** : un montant aléatoire entre le minimum et le maximum pour chaque adresse

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Remplissage automatique : montant identique"><figcaption><p>Remplissage automatique : montant identique</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Remplissage automatique : aléatoire dans une plage"><figcaption><p>Remplissage automatique : aléatoire dans une plage</p></figcaption></figure>

### 5. Vérifier et envoyer la transaction

Une fois le récapitulatif de droite vérifié, cliquez sur le bouton d’envoi à côté de « Connect » (il envoie la transaction une fois le portefeuille connecté). Le portefeuille affiche une demande de confirmation ; signez lot par lot.

* SOL : jusqu’à 19 adresses par transaction
* SPL : jusqu’à 8 adresses par transaction

Si le nombre d’adresses dépasse la limite d’une transaction, il faut signer plusieurs fois. Une fois tout terminé, la page affiche le résultat de l’envoi.

{% hint style="info" %}
Les clés privées et les signatures restent côté front-end : la plateforme ne stocke jamais votre clé privée. En cas de doute, opérez avec un nouveau portefeuille contenant un petit montant.
{% endhint %}

## Résultats et points importants

* La page indique un succès et vous pouvez vérifier sur [Solscan](https://solscan.io) avec le hash de transaction ou l’adresse de réception : le lot est bien on-chain.
* Les frais et limites de référence sont ceux affichés en bas de page (actuellement 0.004 SOL / transaction ; 19 adresses en SOL, 8 en SPL).
* Une nouvelle adresse de réception qui reçoit des SOL immobilise du rent ; un montant trop faible peut la rendre quasiment inutilisable pour de futures transactions.

## Questions fréquentes

### Q : Peut-on envoyer un montant différent à chaque adresse ?

**R :** Oui. Saisissez `adresse,montant` ligne par ligne, ou utilisez « Aléatoire dans une plage » pour remplir automatiquement des montants différents.

### Q : Comment importer les adresses de réception ?

**R :** Collez-les manuellement ou cliquez sur « Importer un fichier ». Les listes d’adresses seules comme le format « adresse,montant » sont acceptés.

### Q : L’adresse et le solde sont corrects, pourquoi l’envoi échoue-t-il ?

**R :** Le plus souvent, il s’agit d’un incident de nœud ou de réseau. Changez de nœud, actualisez et réessayez ; vérifiez aussi que le solde en SOL couvre les frais de service et les frais de réseau.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion présent sur cette plateforme. Les prix des actifs virtuels sont très volatils et le trading d’actifs virtuels comporte un risque élevé. **Investissez avec prudence.**
