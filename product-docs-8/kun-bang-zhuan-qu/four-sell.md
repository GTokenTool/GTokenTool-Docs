---
description: "Vendre des tokens du marché interne FOUR.MEME depuis plusieurs adresses en une fois, avec une quantité propre à chaque adresse, le tout regroupé dans un seul bloc pour éviter de casser le prix."
---

# FOUR : vendre en un clic

**[Ouvrir l'outil](https://www.gtokentool.com/fr/FourSell?chainId=56)** <!-- tool-cta -->

La **vente en un clic de GTokenTool** réunit dans un même lot la vente des tokens détenus sur plusieurs portefeuilles : vous saisissez la quantité à vendre de chaque portefeuille, puis approbation, vente et frais de service sont soumis ensemble, dans le même bloc si possible. Cette page prend l’exemple d’un token du marché interne FOUR.MEME ; pour un token déjà diplômé sur PancakeSwap, utilisez plutôt le [guide de vente en un clic PancakeSwap V2](pancakeswap-v2-sell.md) ou le [guide de vente en un clic PancakeSwap V3](pancakeswap-v3-sell.md).

## Prérequis

1. Un ordinateur ou un téléphone.
2. Un portefeuille BSC ([tutoriel d’installation du portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. L’adresse du token FOUR.MEME à vendre, encore coté sur le marché interne.
4. La clé privée de chaque portefeuille détenant le token à vendre, avec le BNB de gas réservé sur chacun.

## Étapes

### 1. Ouvrir la page et vérifier le réseau

Rendez-vous sur `https://www.gtokentool.com/FourSell?chainId=56` et vérifiez que le réseau affiché en haut à droite est **BNB Chain**.

Cette page **ne demande pas de connecter un portefeuille** : les portefeuilles sont ajoutés ensuite par import de clé privée ou par génération directe, et les clés privées restent en local.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Page de vente en un clic : vérifier BNB Chain en haut à droite</p></figcaption></figure>

### 2. Saisir l’adresse du token et choisir FOUR.MEME

Dans « Adresse du token », collez l’adresse du contrat du token à vendre. Une fois le contrat lu, le **nom du token, son symbole et sa précision** s’affichent en dessous, pour vérifier qu’il s’agit bien du token voulu.

Dans « Choix du DEX », cliquez ensuite sur **FOUR.MEME**. La page vérifie si ce token dispose encore d’un pool interne actif sur FOUR.MEME ; la route n’est utilisable qu’avec le message « Pool trouvé pour ce token sur FOUR.MEME ».

Si le message « Ce token a déjà été diplômé de FOUR.MEME » apparaît, le marché interne est fermé : choisissez **SWAP(V2)** ou **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>Saisir l’adresse du token, choisir FOUR.MEME et vérifier que le pool est utilisable</p></figcaption></figure>

### 3. Régler le slippage

Le « Réglage du slippage » est de 10 % par défaut et détermine le montant minimal accepté pour chaque portefeuille : le système minore la cotation de ce pourcentage et refuse l’exécution en dessous.

Les memecoins sont très volatils : un slippage trop faible fait souvent échouer la vente ; ne montez pas non plus le slippage près de 100 % pour obtenir l’exécution, au risque d’accepter un très mauvais prix.

### 4. Importer ou générer les portefeuilles

Cliquez sur « Générer un portefeuille » ou « Importer un portefeuille » pour ouvrir la gestion des portefeuilles.

* **Générer un portefeuille** : indiquez le nombre et cliquez sur « Générer » ; les nouveaux portefeuilles sont chiffrés et conservés dans le navigateur local. Cliquez immédiatement sur « Exporter la clé privée » pour sauvegarder : après un nettoyage du cache, un changement d’appareil ou une réinstallation du navigateur, ils sont irrécupérables.
* **Importer un portefeuille** : collez une clé privée par ligne dans le champ « Importer une clé privée ».

Une fois l’import terminé, fermez la fenêtre : les portefeuilles apparaissent dans le tableau en dessous. Chaque portefeuille doit conserver un peu de BNB pour le gas, au minimum 0,001 BNB.

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>Gestion des portefeuilles : importer une clé privée ou générer directement un nouveau portefeuille</p></figcaption></figure>

### 5. Saisir la quantité à vendre ligne par ligne

Dans la colonne « Quantité à vendre (symbole) » du tableau, saisissez la quantité à vendre de chaque portefeuille.

* Pour une quantité identique, saisissez une valeur dans « Quantité de vente uniforme » et cliquez sur « Appliquer à tous ».
* Pour vider un portefeuille, cliquez sur « Max » sur sa ligne : le solde actuel du token est repris.
* Chaque ligne doit être remplie ; une ligne vide est signalée en nommant le portefeuille concerné.

Le « Total des ventes » au-dessus du tableau récapitule les quantités de tous les portefeuilles : vérifiez que le total est correct.

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>Trois portefeuilles avec leur quantité de vente ; les frais de service sont totalisés par palier</p></figcaption></figure>

### 6. Cliquer sur « Vente en un clic »

Après avoir cliqué sur « Vente en un clic », la page exécute dans l’ordre :

1. **Récupération des cotations** : lecture de la cotation actuelle de la quantité vendue par chaque portefeuille, qui sert de montant minimal d’exécution ;
2. **Récupération des nonces** : lecture du prochain nonce de chaque portefeuille ;
3. **Simulation du lot complet** : simulation préalable ; si une transaction échoue, tout s’arrête sans frais ;
4. **Signature locale** : signature de chaque transaction sur votre machine ;
5. **Envoi du bundle / attente d’inclusion** : remise du lot au nœud de bundle et attente de l’inclusion dans un bloc.

En cas de succès, le « Statut » passe à **On-chain** et la page liste chaque transaction du lot (approbation et vente de chaque portefeuille, ainsi que les frais de service payés par le premier portefeuille) ; chaque hash est consultable via « Explorateur de blocs ».

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>Vente réussie : approbations, ventes et frais de service sont inclus on-chain</p></figcaption></figure>

## Résultat et points importants

* La vente depuis plusieurs adresses dans le même bloc limite l’impact d’une grosse vente unique sur le prix ; cela réduit cet impact, sans garantir de vendre au plus haut.
* Les frais de service sont de 0,008 BNB par adresse (jusqu’à 10), puis de 0,005 BNB par adresse au-delà, payés en une fois par le premier portefeuille ; prévoyez environ 0,001 BNB de gas par portefeuille.
* Si la simulation échoue, rien n’est envoyé on-chain et aucun frais de service n’est prélevé ; corrigez d’abord le solde, l’approbation ou la cotation comme indiqué sur la page.
* Pour un token du marché interne FOUR, utilisez la page FOUR ; une fois diplômé sur PancakeSwap V2/V3, utilisez la vente en un clic V2/V3 correspondante.
* Les clés privées ne servent qu’à signer en local : utilisez des portefeuilles neufs dédiés et remplacez-les rapidement après la vente.

## Questions fréquentes

### Q : Faut-il d’abord connecter un portefeuille ?

**R :** Non. La vente en un clic utilise les clés privées importées (ou les portefeuilles générés en local) et ne dépend pas d’une connexion de portefeuille de navigateur.

### Q : Pourquoi une « transaction d’approbation » apparaît-elle dans la liste des réussites ?

**R :** Si un portefeuille n’a pas encore approuvé ce token auprès du contrat de vente, le système envoie d’abord une approbation, puis la transaction de vente. Les deux figurent dans les résultats : c’est le déroulement normal.

### Q : Comment sont calculés les frais de service ?

**R :** 0,008 BNB par adresse jusqu’à 10 adresses, puis 0,005 BNB par adresse au-delà, payés en une fois par le premier portefeuille. Chaque portefeuille doit en plus conserver environ 0,001 BNB de gas.

### Q : Les clés privées sont-elles en sécurité ?

**R :** Les clés privées ne sont signées que localement dans le navigateur et ne sont jamais envoyées à un serveur. Utilisez tout de même un portefeuille neuf dédié, remplacez-le rapidement après la vente et n’opérez jamais depuis un portefeuille qui stocke vos actifs à long terme.

### Q : Que faire si le message « cotation illisible » apparaît ?

**R :** Vérifiez d’abord le DEX : pour un token FOUR encore sur le marché interne, choisissez **FOUR.MEME** ; pour un token diplômé, **SWAP(V2)/(V3)**. Si le DEX est correct, le pool est probablement trop mince ou le nœud n’arrive pas à lire les données : réessayez plus tard.

### Q : Combien de portefeuilles au maximum ?

**R :** Jusqu’à 46 portefeuilles. Plus le nombre est élevé, plus le lot contient de transactions : testez d’abord avec un petit lot.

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
