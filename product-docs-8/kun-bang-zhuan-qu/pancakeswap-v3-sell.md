---
description: "Vendre des tokens d’un pool à liquidité concentrée PancakeSwap V3 depuis plusieurs adresses en une fois, avec une quantité propre à chaque adresse, le tout regroupé dans un seul bloc pour éviter de casser le prix."
---

# PancakeSwap V3 : vendre en un clic

**[Ouvrir l'outil](https://www.gtokentool.com/fr/FourSell?chainId=56)** <!-- tool-cta -->

La **vente en un clic de GTokenTool** prend en charge les pools à liquidité concentrée PancakeSwap V3 : après l’import de plusieurs portefeuilles, vous saisissez la quantité à vendre de chacun, puis approbation, vente et frais de service sont soumis ensemble, dans le même bloc si possible.

La différence avec le V2 : **une même paire peut avoir plusieurs paliers de frais** (0,01 %, 0,05 %, 0,25 %, 1 %). À la vente, il faut sélectionner le Fee Tier du pool réel, sinon aucune cotation n’est lue. Pour un token encore sur le marché interne FOUR.MEME, utilisez le [guide de vente en un clic FOUR](four-sell.md) ; pour un pool V2 standard, le [guide de vente en un clic PancakeSwap V2](pancakeswap-v2-sell.md).

## Prérequis

1. Un ordinateur ou un téléphone.
2. Un portefeuille BSC ([tutoriel d’installation du portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. L’adresse du token à vendre, le token de base correspondant et le palier de frais du pool V3 où se trouve le token.
4. La clé privée de chaque portefeuille détenant le token à vendre, avec le BNB de gas réservé sur chacun.

## Étapes

### 1. Ouvrir la page et vérifier le réseau

Rendez-vous sur `https://www.gtokentool.com/FourSell?chainId=56` et vérifiez que le réseau affiché en haut à droite est **BNB Chain**. Cette page ne demande pas de connecter un portefeuille.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Page de vente en un clic : vérifier BNB Chain en haut à droite</p></figcaption></figure>

### 2. Saisir l’adresse du token et choisir SWAP(V3)

Collez l’adresse du contrat du token, vérifiez le nom, le symbole et la précision, puis cliquez sur **SWAP(V3)** dans « Choix du DEX ».

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>Choisir SWAP(V3), puis le token de base et le Fee Tier</p></figcaption></figure>

### 3. Choisir le token de base

Le token de base est **WBNB** par défaut ; vous pouvez aussi choisir un token courant dans la liste déroulante ou coller directement l’adresse du token de base.

Il doit correspondre au pool V3 réel du token ; sinon, la page indique qu’aucune cotation n’est lisible.

### 4. Choisir le Fee Tier

Dans « Fee Tier », sélectionnez le palier de frais du pool : **0,01 % / 0,05 % / 0,25 % / 1 %**.

Une même paire peut exister sur plusieurs paliers, mais la liquidité se concentre généralement sur un seul. Un mauvais palier empêche la lecture de la cotation ; le message « Pool trouvé pour ce token sur SWAP(V3) » confirme que la route est utilisable.

En cas de doute sur le palier, consultez le taux de frais du pool sur la page du token dans PancakeSwap.

### 5. Régler le slippage

Le « Réglage du slippage » est de 10 % par défaut : la cotation de la quantité vendue par chaque portefeuille est minorée de ce pourcentage pour servir de montant minimal d’exécution. Les prix bougent plus vite dans un pool à liquidité concentrée V3 : sur un pool peu profond, élargissez un peu la marge, sans monter le slippage à un niveau extrême pour obtenir l’exécution.

### 6. Importer ou générer les portefeuilles

Cliquez sur « Générer un portefeuille » ou « Importer un portefeuille » :

* **Générer un portefeuille** : indiquez le nombre et cliquez sur « Générer » ; les portefeuilles sont chiffrés et conservés en local. Exportez immédiatement les clés privées pour les sauvegarder ;
* **Importer un portefeuille** : une clé privée par ligne.

Conservez au moins 0,001 BNB de gas dans chaque portefeuille.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>Gestion des portefeuilles : importer une clé privée ou générer un nouveau portefeuille</p></figcaption></figure>

### 7. Saisir la quantité à vendre ligne par ligne

Dans la colonne « Quantité à vendre (symbole) », renseignez la quantité de chaque portefeuille ; pour une quantité identique, utilisez « Appliquer à tous » ; pour tout vendre, cliquez sur « Max » sur la ligne. Chaque ligne doit être remplie.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>Trois portefeuilles avec leur quantité de vente ; les frais de service sont totalisés par palier</p></figcaption></figure>

### 8. Cliquer sur « Vente en un clic »

La page enchaîne **récupération des cotations → récupération des nonces → simulation du lot complet → signature locale → envoi du bundle → attente d’inclusion**. Si la simulation échoue, tout s’arrête avant la signature, sans frais.

En cas de succès, le « Statut » affiche **On-chain** et la page liste l’approbation et la vente de chaque portefeuille ainsi que les frais de service payés par le premier portefeuille.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>Vente réussie : approbations, ventes et frais de service sont inclus on-chain</p></figcaption></figure>

## Résultat et points importants

* La vente depuis plusieurs adresses dans le même bloc limite l’impact d’une grosse vente unique sur le prix ; aucune garantie de vendre au plus haut.
* Les frais de service sont de 0,008 BNB par adresse (jusqu’à 10), puis de 0,005 BNB par adresse au-delà, payés en une fois par le premier portefeuille ; prévoyez environ 0,001 BNB de gas par portefeuille.
* En V3, le Fee Tier doit être correct (0,01 % / 0,05 % / 0,25 % / 1 %) ; sinon, aucune cotation n’est lue.
* Si la simulation échoue, rien n’est envoyé on-chain et aucun frais de service n’est prélevé ; élargissez un peu le slippage sur un pool peu profond, sans le pousser à l’extrême.
* Les clés privées ne servent qu’à signer en local : utilisez des portefeuilles neufs dédiés et remplacez-les rapidement après la vente.

## Questions fréquentes

### Q : Comment déterminer le Fee Tier ?

**R :** Ouvrez la page du pool de ce token sur PancakeSwap et relevez son taux de frais (0,01 %, 0,05 %, 0,25 % ou 1 %), puis sélectionnez le même palier sur la page. Un mauvais palier se traduit généralement par « cotation illisible ».

### Q : Comment choisir entre V3 et V2 ?

**R :** Selon le type de pool où se trouve la liquidité du token. Le V3 est un pool à liquidité concentrée, organisé par paliers de frais ; le V2 est un pool standard à frais fixes. Avec le mauvais DEX, aucune cotation n’est lue.

### Q : Pourquoi une transaction d’approbation apparaît-elle ?

**R :** Si le portefeuille n’a pas encore approuvé le token auprès du routeur V3, le système approuve d’abord automatiquement, puis vend ; l’approbation et la vente figurent toutes deux dans la liste des résultats.

### Q : Comment sont calculés les frais de service ?

**R :** 0,008 BNB par adresse jusqu’à 10 adresses, puis 0,005 BNB par adresse au-delà, payés en une fois par le premier portefeuille ; prévoyez environ 0,001 BNB de gas par portefeuille.

### Q : Les clés privées sont-elles en sécurité ?

**R :** Les clés privées ne servent qu’à signer en local et ne sont jamais envoyées à un serveur. Utilisez de préférence des portefeuilles neufs dédiés et remplacez-les rapidement après la vente.

## Se connecter à GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**
