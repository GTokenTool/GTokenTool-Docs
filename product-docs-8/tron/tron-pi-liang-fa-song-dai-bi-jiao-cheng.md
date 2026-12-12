# Envoyer des tokens par lots sur Tron

**[Ouvrir l'outil](https://tron.gtokentool.com/batchSender)** <!-- tool-cta -->

L’outil d’envoi par lots de GTokenTool permet d’envoyer des TRX ou des tokens TRC-20 depuis **un seul portefeuille** vers plusieurs adresses : collez ou importez la liste des adresses et des montants, vérifiez, puis signez une seule fois pour tout envoyer par lots. Idéal pour les airdrops, la distribution de récompenses et les virements vers plusieurs adresses.

Les frais de service sont de **30 TRX par lot**, avec **200** adresses maximum par lot : la facturation ne dépend pas du nombre d’adresses. L’énergie réseau est facturée en plus. Les TRX et n’importe quel token TRC-20 suivent le même parcours.

## Tutoriel vidéo

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Prérequis

1. TronLink, ou n’importe quel portefeuille de navigateur qui injecte l’objet Tron.
2. Les TRX ou tokens TRC-20 à envoyer, et la liste des destinataires : deux colonnes suffisent, adresse et montant.
3. Laissez assez de TRX dans le portefeuille : 30 TRX de frais de service par lot, plus l’énergie réseau ; une liste de plus de 200 adresses est découpée en plusieurs lots.
4. Sélectionnez le réseau « Mainnet ». Le contrat d’envoi par lots n’est déployé que sur le mainnet ; sur le testnet, la fonction est désactivée.

## Étapes

### 1. Ouvrir l’envoi par lots et connecter le portefeuille

Ouvrez la page : [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

Cliquez sur « Connecter le portefeuille » en haut à droite et autorisez TronLink, en restant sur le réseau « Mainnet ».

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Connecter le portefeuille"><figcaption><p>Vérifiez le réseau en haut à droite et connectez le portefeuille</p></figcaption></figure>

### 2. Choisir l’actif à distribuer

* **Champ d’adresse du token laissé vide** : vous envoyez du TRX natif.
* **Adresse de contrat TRC-20 renseignée** : vous envoyez ce token. Au premier envoi, il faut d’abord approuver le total du lot au contrat d’envoi ; un seul appel répartit ensuite votre quota, transfert par transfert, sans signature adresse par adresse.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Choisir l’actif à distribuer"><figcaption><p>Laissez vide pour envoyer du TRX, indiquez l’adresse du contrat pour un TRC-20</p></figcaption></figure>

### 3. Préparer la liste des destinataires

Deux méthodes sont possibles :

* coller la liste directement dans le champ, une adresse par ligne ;
* importer un fichier CSV, TXT ou XLSX. Le tableau doit contenir deux colonnes : adresse et montant ; l’ancien format `.xls` n’est pas pris en charge, enregistrez le fichier en `.xlsx` ou en CSV.

Un modèle de liste est téléchargeable depuis la page. Avant le calcul du total, les adresses en double sont automatiquement fusionnées en un seul versement et listées sur la page.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Préparer la liste des destinataires"><figcaption><p>Collez la liste ou importez un fichier CSV / TXT / XLSX</p></figcaption></figure>

### 4. Définir les montants

Une fois la liste en place, définissez les montants de deux façons :

* **Montant unique** : le même montant pour toutes les adresses ; saisissez-le puis cliquez sur « Appliquer à tous ».
* **Plage aléatoire** : indiquez un minimum et un maximum, répartis aléatoirement ligne par ligne, avec 6 décimales maximum.

Les montants doivent respecter le nombre de décimales du token.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Définir les montants"><figcaption><p>Montant unique ou plage aléatoire</p></figcaption></figure>

### 5. Vérifier l’aperçu et les frais

L’aperçu des paires affiche chaque adresse avec le montant correspondant, ligne par ligne, à contrôler avant l’envoi.

Les frais se décomposent en deux parties :

* **Frais de service** : 30 TRX fixes par lot, jusqu’à 200 adresses.
* **Énergie réseau** : estimée ligne par ligne via un dry-run on-chain ; sans données, 32,000 d’énergie servent de valeur de repli, majorées de 10 % de marge.

Au-delà de 200 adresses, la liste est découpée automatiquement en lots consécutifs, facturés 30 TRX chacun.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Vérifier l’aperçu et les frais"><figcaption><p>Vérifiez l’aperçu des paires et les frais, puis cliquez sur « Lancer l’airdrop »</p></figcaption></figure>

### 6. Signer et envoyer

Une seule signature suffit pour toute la liste. Cliquez sur « Lancer l’airdrop » et confirmez dans la fenêtre TronLink ; la progression et le statut des transactions s’affichent en bas à droite, et vous pouvez vérifier le résultat ligne par ligne une fois l’envoi terminé.

{% hint style="info" %}
Pour un envoi de TRC-20, seul le total du lot est approuvé au contrat d’envoi ; le reste de votre solde n’est pas touché.
{% endhint %}

## Résultat et points importants

* La page signale le succès et vous pouvez vérifier le lot sur [TronScan](https://tronscan.org) avec le hash de transaction ou une adresse destinataire : le lot est bien on-chain.
* 200 adresses maximum par lot ; au-delà, la liste est découpée en plusieurs lots, facturés 30 TRX chacun.
* Les adresses en double sont fusionnées avant le calcul du total, pour éviter de payer deux fois la même personne.
* L’envoi par lots n’est disponible que sur le mainnet ; la fonction n’est pas ouverte sur le testnet.
* L’énergie réseau est estimée via un dry-run ; la consommation réelle est celle constatée on-chain.

## Questions fréquentes

### Q : L’envoi par lots est-il facturé à l’adresse ?

**R :** Non. Un lot de 200 adresses maximum coûte 30 TRX, auxquels s’ajoute l’énergie réseau de ces transactions ; un lot supplémentaire coûte à nouveau 30 TRX.

### Q : Que deviennent les adresses en double dans la liste ?

**R :** Elles sont fusionnées en un seul versement avant le calcul du total, et le résultat de la fusion est affiché sur la page.

### Q : Combien d’adresses peut-on traiter au maximum en une fois ?

**R :** 200 par lot. Une liste plus longue est découpée automatiquement en lots consécutifs, facturés 30 TRX chacun.

### Q : Pourquoi l’envoi par lots ne fonctionne-t-il pas sur le testnet ?

**R :** Le contrat d’envoi par lots n’est déployé et configuré que sur le mainnet ; la fonction est désactivée sur le testnet.

### Q : Faut-il confier sa clé privée à la plateforme ?

**R :** Non. Une fois le portefeuille connecté, c’est votre propre portefeuille qui signe ; la plateforme ne conserve jamais votre clé privée.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
