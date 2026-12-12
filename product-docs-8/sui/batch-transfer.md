---
description: "Transfert par lots sur Sui : envoyer du SUI ou des tokens depuis un portefeuille vers plusieurs adresses."
---

# Guide : transfert par lots sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/batchTool/batchTransfer/Token)** <!-- tool-cta -->

L’outil de distribution par lots de GTokenTool propose quatre modes : **un vers plusieurs, plusieurs vers un, plusieurs vers plusieurs et transfert relais**. Ce guide présente le plus courant, « un vers plusieurs » : envoyer du SUI ou des tokens depuis un portefeuille vers plusieurs adresses. Vous pouvez coller les adresses ou importer une liste Excel / CSV / TXT, avec un montant uniforme ou aléatoire dans une fourchette.

Les frais de service de la plateforme sont de **2 SUI / transaction** (montant affiché sur la page), auxquels s’ajoute le gas du réseau.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Prévoyez assez de SUI dans le portefeuille : en plus des montants à envoyer, il faut couvrir les frais de service et le gas réseau.
3. Préparez la liste des adresses de réception (une adresse par ligne, avec ou sans montant).

## Étapes

### 1. Ouvrez la page de transfert par lots

Transfert par lots : [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

En haut à droite, vérifiez que le réseau est « Mainnet » et cliquez sur « Connecter le wallet ». Le panneau « Ce module » à droite permet de basculer entre les quatre modes ; le mode actif est « un vers plusieurs ».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Choisissez le token à envoyer

Dans « Destinataires de l’airdrop », cliquez sur le token pour choisir SUI ou un token précis ; le type de token, sa précision et le solde du portefeuille s’affichent à droite.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Sélection du token à distribuer"><figcaption><p>Destinataires : choisissez le token et consultez le solde</p></figcaption></figure>

### 3. Renseignez les adresses de réception

Dans « Adresses de réception », saisissez une ligne par entrée au format `adresse,montant`. Vous pouvez aussi :

* **Importer un fichier** : importez un Excel / CSV / TXT (tableau à deux colonnes, adresse et montant) ;
* **Coller directement** : une entrée par ligne, ou des valeurs séparées par des virgules ou des espaces ;
* si vous ne saisissez que les adresses, utilisez « Montant uniforme » à droite pour compléter les montants en une fois.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Saisie des adresses de réception"><figcaption><p>Adresses de réception : importez un fichier ou saisissez adresses et montants ligne par ligne</p></figcaption></figure>

### 4. Définissez le montant

Dans la zone « Montant », choisissez « Montant uniforme » ou « Aléatoire dans une fourchette », saisissez le montant puis cliquez sur « Appliquer aux N adresses » :

* **Montant uniforme** : toutes les adresses reçoivent la même quantité ;
* **Aléatoire dans une fourchette** : un montant est généré au hasard entre le minimum et le maximum pour chaque adresse.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Définition du montant"><figcaption><p>Montant : uniforme ou aléatoire dans une fourchette, puis appliquez à toutes les adresses</p></figcaption></figure>

### 5. Envoyez et confirmez dans le portefeuille

Vérifiez les adresses et les montants (chaque montant doit correspondre ligne par ligne à l’adresse de gauche), cliquez sur le bouton d’envoi et confirmez la transaction dans le portefeuille.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Frais et envoi"><figcaption><p>Zone de frais : vérifiez le total et les frais de service avant d’envoyer</p></figcaption></figure>

## Résultat et points importants

* Si la page confirme le succès et que la transaction est visible sur Suiscan, le lot a bien été envoyé.
* Les frais de service sont de **2 SUI / transaction** (montant affiché sur la page), plus le gas réseau.
* Adresses et montants doivent se correspondre ligne par ligne ; un décalage fait échouer la vérification.
* Les listes Excel / CSV / TXT sont acceptées, tout comme le collage direct ; vérifiez les adresses sur la page avant de valider.
* Avec de nombreuses adresses, l’envoi est traité par lots : confirmez chaque lot dans le portefeuille.

## Questions fréquentes

### Q : Peut-on envoyer un montant différent à chaque adresse ?

**R :** Oui. Saisissez une ligne « adresse,montant » par destinataire, ou utilisez « Aléatoire dans une fourchette » pour générer des montants différents en lot.

### Q : Quels formats de liste sont pris en charge ?

**R :** Le collage direct, Excel, CSV et TXT ; le tableau doit contenir deux colonnes, adresse et montant. Un modèle est téléchargeable sur la page.

### Q : Où trouver les trois autres modes ?

**R :** Le panneau « Ce module » à droite permet de passer à « plusieurs vers un », « transfert plusieurs vers plusieurs » et « transfert relais ».

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les dernières annonces](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou opération promotionnelle présenté sur sa plateforme. Le prix des actifs virtuels est extrêmement volatil ; investir et négocier des actifs virtuels comporte des risques majeurs. **Investissez avec prudence.**
