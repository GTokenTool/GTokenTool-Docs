---
description: "Bot de capitalisation sur Sui : achats et ventes automatiques avec des portefeuilles en lot, génération de volume et pump."
---

# Guide : bot de gestion de capitalisation sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/market)** <!-- tool-cta -->

Le bot de capitalisation Sui de GTokenTool utilise des portefeuilles en lot pour acheter, vendre ou générer du volume à intervalle défini, avec trois modes : pump, dump et volume. Importez d’abord les portefeuilles, choisissez le token de base et le token cible, réglez les paramètres, puis lancez le bot.

Les frais de service de la plateforme sont de **0.02 SUI par transaction on-chain**, auxquels s’ajoute le gas du réseau.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Un ordinateur ou un téléphone.
2. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. Les clés privées des portefeuilles qui doivent trader.
4. Les tokens nécessaires aux transactions par lots.
5. Assez de SUI et de tokens de réserve dans les portefeuilles : un solde insuffisant fait échouer les transactions.

## Étapes

### 1. Ouvrez le bot de capitalisation et connectez le wallet

Bot de capitalisation : [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

Une fois sur la page, vérifiez en haut à droite que le réseau est « Mainnet » et cliquez sur « Connecter le wallet ». Sui Wallet (Slush) est recommandé.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Sélectionnez la paire

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="Paire de tokens"><figcaption><p>Paire : token de base et token cible</p></figcaption></figure>

**Token de base (token de valeur) :** cliquez sur la zone du token de base et choisissez SUI, USDC ou USDT dans la fenêtre :

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Sélection du token de base"><figcaption><p>Token de base : SUI / USDC / USDT</p></figcaption></figure>

**Token cible :** cliquez sur la zone du token cible et saisissez le type Sui complet du token (format `0x…::module::SYMBOL`, par exemple `0x0eab…369c::echo::ECHO`), puis lancez la recherche et sélectionnez-le. La connexion du portefeuille est nécessaire pour rechercher un token on-chain.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Sélection du token cible"><figcaption><p>Token cible : saisissez le type complet du token puis lancez la recherche</p></figcaption></figure>

### 3. Choisissez le mode et réglez les paramètres

* **Achat (pump) :** le prix cible doit être supérieur au prix actuel ; le montant correspond au nombre de SUI dépensés.
* **Vente (dump) :** le prix cible doit être inférieur au prix actuel ; le montant correspond à la quantité de tokens à vendre.
* **Génération de volume :** achats et ventes aléatoires, avec probabilité d’achat et de vente, montants et seuil minimal configurables.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Paramètres du mode vente"><figcaption><p>Paramètres du mode vente (dump)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Paramètres du mode génération de volume"><figcaption><p>Paramètres du mode génération de volume</p></figcaption></figure>

Paramètres d’exécution :

* **Intervalle d’exécution :** nombre de secondes entre chaque achat ou vente.
* **Slippage :** perte maximale acceptée par transaction ; augmentez-le légèrement pour un token qui vient d’être listé.
* **Choix du DEX :** sélectionnez le type de pool correspondant, sinon la transaction risque d’échouer.
* **GAS :** environ 0.01 SUI par défaut, environ 0.02 SUI en mode rapide, ou une valeur personnalisée.
* **Paramètres avancés :** multithreading (concurrence entre portefeuilles, quelques échecs possibles), plafond d’achat, nombre de cycles, etc. À déplier selon vos besoins.

### 4. Importez les portefeuilles du bot

Cliquez sur l’onglet « Portefeuilles du bot » à droite (ou sur « Gérer les portefeuilles »), puis sur « Importer un portefeuille » :

* importez les clés privées de portefeuilles existants, ou générez un lot de nouveaux portefeuilles ;
* après l’import, « Rafraîchir les portefeuilles » met à jour les soldes et « Tout supprimer » vide la liste ;
* seuls les portefeuilles cochés participent aux transactions.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Portefeuilles du bot"><figcaption><p>Portefeuilles du bot : importez-les et cochez ceux qui participent</p></figcaption></figure>

### 5. Lancez l’exécution

Revenez à l’onglet « Bot de capitalisation », cochez les portefeuilles et cliquez sur « Démarrer » : le journal s’affiche en temps réel. Cliquez sur « Arrêter » pour interrompre. Chaque exécution enregistre une entrée dans l’historique.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Journal d’exécution"><figcaption><p>Journal : démarrer / arrêter, logs et prix actuel</p></figcaption></figure>

## Résultat et points importants

* Si le journal indique un succès et que la transaction est visible sur Suiscan, elle est bien enregistrée on-chain.
* Le slippage, le prix cible, le gas et le multithreading influencent le taux de réussite ; pour un token qui vient d’être listé, commencez par un petit test.
* Les clés privées ne servent qu’à la signature côté client : la plateforme ne les conserve pas. Changez de portefeuille après utilisation.
* Les frais de service sont de **0.02 SUI / transaction**, plus le gas réseau, selon l’affichage de la page.
* Changer d’onglet de navigateur, réduire la fenêtre, mettre l’ordinateur en veille ou le verrouiller peut retarder l’exécution ; fermer la page arrête les transactions suivantes.

## Questions fréquentes

### Q : Pourquoi le token cible est-il introuvable ?

**R :** Il faut saisir le type Sui complet du token (`0x…::module::SYMBOL`), et non la seule adresse ; la connexion du portefeuille est également nécessaire pour lancer la recherche.

### Q : Pourquoi les transactions échouent-elles systématiquement ?

**R :** Les causes courantes sont un slippage trop bas, un gas insuffisant, un mauvais pool DEX ou un solde insuffisant dans les portefeuilles. Augmentez le slippage et le gas, puis réessayez.

### Q : Les clés privées sont-elles en sécurité ?

**R :** Elles ne servent qu’à signer localement et ne sont jamais envoyées à la plateforme. Utilisez tout de même des portefeuilles dédiés avec de petits montants et changez-les après l’opération.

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
