---
description: "Collecte groupée sur Sui : regrouper les actifs de plusieurs portefeuilles vers une seule adresse."
---

# Guide : collecte groupée sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/batchTool/batchTransfer/manyToOne)** <!-- tool-cta -->

Le mode « plusieurs vers un » de la distribution par lots GTokenTool sert à regrouper les actifs de **plusieurs portefeuilles** vers **une seule adresse cible**. Importez les clés privées des portefeuilles sources et indiquez l’adresse de réception pour lancer l’opération : idéal pour récupérer du SUI ou des tokens dispersés dans différents portefeuilles.

Les frais de service de la plateforme sont de **0.1 SUI / portefeuille source**, auxquels s’ajoute le gas réseau. Chaque portefeuille source doit contenir au moins 0.102 SUI (0.1 de frais de service + 0.002 de gas réservé) ; en dessous de ce solde, il est ignoré.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Les clés privées des portefeuilles à collecter (une par ligne).
3. L’adresse de réception de la collecte (tous les actifs des portefeuilles sources y seront envoyés).
4. Un peu de SUI sur chaque portefeuille source pour payer le gas et les frais de service.

## Étapes

### 1. Ouvrez la page « plusieurs vers un »

Collecte groupée : [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

En haut à droite, vérifiez que le réseau est « Mainnet » ; vous pouvez aussi passer par « Ce module » à droite pour changer de mode.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Choisissez le token et l’adresse de réception

* **Token** : choisissez SUI ou le token précis à collecter ;
* **Adresse de réception** : tous les tokens collectés y seront envoyés ;
* **Quantité par portefeuille** : si le champ est vide, tout est collecté ; laissé vide pour le SUI natif, le gas est d’abord déduit.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Paramètres de collecte"><figcaption><p>Paramètres : token, adresse de réception et quantité par portefeuille</p></figcaption></figure>

### 3. Vérifiez les frais de service

Les frais sont prélevés par portefeuille source (0.1 SUI / portefeuille) et payés avec la transaction de collecte de ce portefeuille. La page affiche le total estimé ; les portefeuilles ignorés, en échec ou au solde insuffisant ne sont pas facturés.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Frais de service"><figcaption><p>Frais de service : 0.1 SUI / portefeuille source</p></figcaption></figure>

### 4. Importez les portefeuilles sources

Dans « Importer les portefeuilles sources », collez une clé privée par ligne ou importez un fichier ; les formats `suiprivkey…`, Base64 et Hex sont acceptés. Les clés privées ne servent qu’à la signature, en mémoire locale : elles ne sont ni envoyées ni stockées dans le navigateur.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Import des portefeuilles sources"><figcaption><p>Import des portefeuilles sources : signature locale uniquement</p></figcaption></figure>

### 5. Lancez la collecte

Cliquez sur « Lancer la collecte » : la signature et l’envoi se font localement, lot par lot. La page affiche le nombre de portefeuilles détectés et le résultat de l’exécution.

## Résultat et points importants

* Une fois la collecte réussie, le solde de l’adresse de réception augmente et la transaction est visible sur Suiscan.
* Les frais sont de **0.1 SUI / portefeuille source** ; chaque portefeuille source doit contenir au moins 0.102 SUI, sinon il est ignoré.
* Pour le SUI natif, le gas est simulé puis déduit précisément, l’objectif étant de vider le portefeuille source.
* Seuls les portefeuilles dont la transaction de collecte est bien partie sont facturés ; ceux au solde insuffisant, ignorés ou en échec ne le sont pas.
* Les clés privées restent locales ; utilisez malgré tout des portefeuilles temporaires dédiés et commencez par un petit test avant une collecte en lot.

## Questions fréquentes

### Q : Le solde des portefeuilles sources tombe-t-il à 0 après la collecte ?

**R :** Pour le SUI natif, le gas est simulé et déduit précisément afin de vider le portefeuille source.

### Q : Pourquoi certains portefeuilles sont-ils ignorés ?

**R :** Un portefeuille source dont le solde est inférieur à 0.102 SUI (frais de service + gas réservé) est ignoré. Ajoutez du SUI et réessayez.

### Q : Les clés privées sont-elles envoyées à la plateforme ?

**R :** Non. Elles restent en mémoire sur cette page pour la signature locale : elles ne sont ni envoyées ni stockées dans le navigateur.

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
