---
description: "Minter des tokens sur Sui : émettez des tokens supplémentaires depuis la page de gestion."
---

# Guide : minter des tokens sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/Token/management)** <!-- tool-cta -->

La page de gestion des tokens Sui de GTokenTool intègre le mint : ouvrez « Gérer les tokens », recherchez ou sélectionnez un token, puis basculez sur l’onglet « Minter des tokens » pour émettre des tokens supplémentaires sans changer de page. Vous pouvez minter vers plusieurs adresses en une seule fois, ce qui convient à la distribution de récompenses comme au renforcement de la liquidité.

Les frais de service de la plateforme sont de **1 SUI / transaction** (montant affiché sur la page), auxquels s’ajoute le gas du réseau.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Prévoyez au moins **2 SUI** dans le portefeuille : 1 SUI de frais de service, plus de quoi couvrir le gas du réseau.
3. Le portefeuille connecté doit détenir la permission de mint (TreasuryCap) de ce token.

## Étapes

### 1. Ouvrez la gestion des tokens et connectez le portefeuille

Gérer les tokens : [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

En haut à droite, vérifiez que le réseau est « Mainnet » et cliquez sur « Connecter le wallet ». Sui Wallet (Slush) est recommandé.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Recherchez ou sélectionnez le token

Saisissez l’adresse du token dans « Rechercher un token » et cliquez sur « Rechercher » ; vous pouvez aussi cliquer directement sur le token concerné dans « Mes tokens ».

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Recherche ou sélection du token"><figcaption><p>Recherchez un token ou sélectionnez-le dans « Mes tokens »</p></figcaption></figure>

### 3. Basculez sur « Minter des tokens » et renseignez les adresses et les quantités

Une fois le token sélectionné, cliquez sur l’onglet « Minter des tokens » en haut de la page. Dans la zone d’édition, saisissez une ligne par entrée au format « adresse,quantité » ; vous pouvez aussi cliquer sur « Importer un fichier ». Le bouton « Ajouter automatiquement la quantité » permet d’uniformiser les montants.

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Opérations de gestion des tokens"><figcaption><p>Gestion des tokens : zone d’action de l’onglet</p></figcaption></figure>

### 4. Cliquez sur « Minter » et confirmez dans le portefeuille

Vérifiez les adresses et les quantités (attention à la précision du token), cliquez sur le bouton de mint, puis confirmez la transaction et le paiement dans la fenêtre du portefeuille.

### 5. Consultez le résultat

Une fois la transaction réussie, la page affiche un hash de transaction ; cliquez dessus pour voir la transaction et le mint sur Suiscan.

## Résultat et points importants

* La page affiche un hash de transaction et la transaction est visible sur Suiscan : le mint a réussi.
* Seul un portefeuille détenant la permission de mint (TreasuryCap) peut minter ; si la permission a été abandonnée ou transférée, l’opération est impossible.
* Les quantités saisies sont converties selon la précision du token : vérifiez-la avant de valider pour éviter de minter trop ou pas assez.
* Les frais de service sont ceux affichés sur la page (actuellement 1 SUI / transaction), plus le gas réseau.

## Questions fréquentes

### Q : Où se trouve l’entrée du mint ?

**R :** Ouvrez « Gérer les tokens », recherchez ou sélectionnez le token, puis cliquez sur l’onglet « Minter des tokens » en haut de la page. Aucune page dédiée n’est nécessaire.

### Q : Peut-on minter vers plusieurs adresses en une seule fois ?

**R :** Oui. Saisissez une ligne par adresse au format « adresse,quantité » ; une seule signature suffit.

### Q : Pourquoi le bouton de mint est-il inactif ?

**R :** Les causes les plus fréquentes : aucun token sélectionné, portefeuille non connecté, ou portefeuille sans permission de mint sur ce token.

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
