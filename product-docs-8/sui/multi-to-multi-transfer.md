---
description: "Transfert plusieurs vers plusieurs sur Sui : combinez librement portefeuilles d’envoi et adresses de réception."
---

# Guide : transfert plusieurs vers plusieurs sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/batchTool/batchTransfer/manyToMany)** <!-- tool-cta -->

Le mode « plusieurs vers plusieurs » de la distribution par lots GTokenTool permet de **combiner librement plusieurs portefeuilles d’envoi et plusieurs adresses de réception** : montant uniforme, montant personnalisé par adresse de réception, ou envoi de tout le solde disponible de chaque portefeuille. Il convient aux projets qui gèrent en même temps plusieurs séries de portefeuilles et d’adresses.

Les frais de service sont ceux affichés sur la page, auxquels s’ajoute le gas du réseau.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Les clés privées des portefeuilles d’envoi (une par ligne, clés privées Sui Ed25519 uniquement).
3. La liste des adresses de réception (une par ligne, les doublons sont supprimés automatiquement).
4. Un peu de SUI sur chaque portefeuille d’envoi pour payer le gas.

## Étapes

### 1. Ouvrez la page « plusieurs vers plusieurs »

Transfert plusieurs vers plusieurs : [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

En haut à droite, vérifiez que le réseau est « Mainnet » ; vous pouvez aussi passer par « Ce module » à droite. La page se déroule en trois étapes : « préparation → confirmation → envoi par lots ».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Choisissez le token et le mode de montant

* **Token** : choisissez le SUI ou le token précis à envoyer ;
* **Mode de montant** :
  * **Montant fixe** : chaque adresse de réception reçoit la même quantité ;
  * **Montant personnalisé** : un montant distinct pour chaque adresse de réception ;
  * **Utiliser tout le solde** : tout le solde disponible du portefeuille d’envoi est transféré.

### 3. Renseignez les portefeuilles d’envoi et les adresses de réception

* **Portefeuilles d’envoi (clés privées)** : collez une clé privée par ligne ou importez un fichier ; seules les clés privées Sui Ed25519 sont acceptées ;
* **Adresses de réception** : une adresse par ligne ou un fichier ; les doublons sont supprimés automatiquement.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Paramètres plusieurs vers plusieurs"><figcaption><p>Mode de montant, portefeuilles d’envoi et adresses de réception</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Quantités et envoi"><figcaption><p>Quantité par adresse de réception, vérification des soldes et correspondance envois / réceptions</p></figcaption></figure>

### 4. Définissez la quantité par adresse de réception

Dans « Quantité par adresse de réception », indiquez la quantité que chaque portefeuille d’envoi envoie à chaque adresse de réception (mode montant fixe).

### 5. Vérifiez les soldes puis envoyez

Cliquez sur « Vérifier les soldes » pour contrôler le solde des portefeuilles d’envoi et le détail des envois, puis passez à « Confirmer → Envoi par lots » et validez transaction par transaction dans le portefeuille.

## Résultat et points importants

* Une fois l’envoi terminé, chaque transaction peut être vérifiée sur Suiscan ; la page affiche la correspondance entre envois et réceptions ainsi que le résultat.
* Les clés privées ne servent qu’à signer localement dans ce navigateur et ne sont jamais envoyées ; exportez-les et sauvegardez-les avant de commencer.
* Si un portefeuille d’envoi n’a pas assez de SUI pour le gas, ses transactions peuvent échouer : ajoutez du SUI et réessayez.
* Les frais de service et le mode de regroupement des transactions sont ceux affichés sur la page, plus le gas réseau.

## Questions fréquentes

### Q : Le nombre de portefeuilles d’envoi doit-il être égal au nombre d’adresses de réception ?

**R :** Non. Les deux se combinent librement ; le mode de montant et la « quantité par adresse de réception » déterminent les envois.

### Q : Quels formats de clé privée sont acceptés ?

**R :** Uniquement les clés privées Sui Ed25519 (une par ligne). Exportez-les depuis un portefeuille, puis collez-les ou importez un fichier.

### Q : Les adresses peuvent-elles être en double ?

**R :** Les adresses de réception sont dédupliquées automatiquement : aucune vérification manuelle n’est nécessaire.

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
