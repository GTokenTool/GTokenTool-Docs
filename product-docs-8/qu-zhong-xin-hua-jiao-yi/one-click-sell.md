---
description: "Vente en un clic : choisir entre FOUR.MEME, PancakeSwap V2 et PancakeSwap V3, frais et sécurité des clés privées."
---

# Vente en un clic (FOUR / V2 / V3)

**[Ouvrir l'outil](https://www.gtokentool.com/fr/FourSell?chainId=56)** <!-- tool-cta -->

La vente en un clic passe par une seule et même entrée, avec un choix de DEX : **FOUR.MEME (marché interne)**, **SWAP(V2)** ou **SWAP(V3)**. Après l’import de plusieurs portefeuilles, vous saisissez la quantité à vendre pour chacun : approbation, vente et frais de service sont soumis ensemble, dans le même bloc si possible, pour éviter qu’une grosse vente unique ne casse le prix.

Le choix dépend de l’endroit où se trouve actuellement la liquidité du token. Les étapes détaillées sont réparties dans les trois pages ci-dessous :

* [Guide de vente en un clic FOUR](../kun-bang-zhuan-qu/four-sell.md) : le token est encore sur le marché interne de FOUR.MEME.
* [Guide de vente en un clic PancakeSwap V2](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md) : le token est dans un pool V2 standard.
* [Guide de vente en un clic PancakeSwap V3](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md) : le token est dans un pool V3 à liquidité concentrée, il faut choisir le Fee Tier.

## Prérequis

1. Un ordinateur ou un téléphone.
2. Un portefeuille BSC ([tutoriel d’installation de MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. L’adresse du token à vendre et le DEX où il se trouve : FOUR, V2 ou V3.
4. Pour V2/V3, le token de base à confirmer ; pour V3, également le palier de frais (0,01 % / 0,05 % / 0,25 % / 1 %).
5. La clé privée de chaque portefeuille détenant le token à vendre, avec environ 0,001 BNB de gas réservé par portefeuille.
6. Les frais de service : 0,008 BNB par adresse jusqu’à 10 adresses, puis 0,005 BNB par adresse au-delà, payés en une fois par le premier portefeuille.

## Étapes

### 1. Vérifier d’abord dans quel pool se trouve le token

* Encore sur le marché interne de FOUR.MEME : utilisez la vente en un clic FOUR.
* Déjà diplômé sur PancakeSwap V2 : utilisez SWAP(V2).
* Dans un pool V3 à liquidité concentrée : utilisez SWAP(V3) et vérifiez le Fee Tier.

Avec le mauvais DEX, aucune cotation ne sera lue.

### 2. Ouvrir la page de vente en un clic et choisir le DEX

Ouvrez [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56) et vérifiez que le réseau affiché en haut à droite est **BNB Chain**. La page ne demande pas de connecter un portefeuille.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Page de vente en un clic : vérifier BNB Chain en haut à droite</p></figcaption></figure>

Dans « Choix du DEX », cliquez sur l’option correspondante : FOUR.MEME, SWAP(V2) ou SWAP(V3).

### 3. Renseigner le token, le token de base et le slippage

* Saisissez l’adresse du contrat du token et vérifiez le nom, le symbole et la précision.
* Pour V2/V3, choisissez le token de base ; pour V3, choisissez aussi le Fee Tier.
* Réglez le slippage : la cotation de chaque portefeuille est minorée de ce pourcentage, qui sert de montant minimal d’exécution. Un slippage trop faible fait échouer la vente, un slippage trop élevé peut accepter un mauvais prix.

### 4. Importer ou générer les portefeuilles

Cliquez sur « Générer un portefeuille » ou « Importer un portefeuille » :

* **Générer un portefeuille** : indiquez le nombre, les portefeuilles sont générés et chiffrés dans le navigateur local ; exportez immédiatement les clés privées pour les sauvegarder.
* **Importer un portefeuille** : collez une clé privée par ligne.

Conservez au moins 0,001 BNB de gas dans chaque portefeuille.

### 5. Saisir la quantité à vendre ligne par ligne

Dans la colonne « Quantité à vendre », renseignez la quantité de chaque portefeuille :

* Quantité identique : saisissez une valeur dans « Quantité de vente uniforme » et cliquez sur « Appliquer à tous ».
* Tout vendre : cliquez sur « Max » sur la ligne concernée.
* Chaque ligne doit être remplie ; une ligne vide est signalée par un message.

### 6. Cliquer sur « Vente en un clic »

La page enchaîne : récupération des cotations → récupération des nonces → simulation du lot complet → signature locale → envoi du bundle → attente d’inclusion. Si une simulation échoue, tout s’arrête avant la signature, sans frais.

En cas de succès, le statut affiche **On-chain** et la page liste, pour chaque portefeuille, l’approbation, la vente et les frais de service ; le hash est consultable via « Explorateur de blocs ».

## Résultat et points importants

* La vente depuis plusieurs adresses dans le même bloc limite l’impact d’une grosse vente unique sur le prix ; cela réduit cet impact, sans garantir de vendre au plus haut.
* Les frais de service sont facturés par palier d’adresses et payés en une fois par le premier portefeuille ; chaque portefeuille doit conserver du gas en plus.
* Les clés privées ne servent qu’à signer en local et ne sont jamais envoyées à un serveur ; utilisez des portefeuilles neufs dédiés et remplacez-les rapidement après la vente.
* Si la simulation échoue, rien n’est envoyé on-chain et aucun frais de service n’est prélevé ; corrigez d’abord le solde, l’approbation ou la cotation comme indiqué sur la page.
* Jusqu’à 46 portefeuilles sont pris en charge ; la page fonctionne sur mainnet et testnet, mais pour une opération réelle, fiez-vous au mainnet.

## Questions fréquentes

### Q : Comment choisir entre FOUR, V2 et V3 ?

**R :** Selon l’emplacement de la liquidité du token : encore sur le marché interne FOUR, choisissez FOUR ; diplômé sur PancakeSwap V2, choisissez SWAP(V2) ; dans un pool V3 à liquidité concentrée, choisissez SWAP(V3).

### Q : Comment déterminer le Fee Tier en V3 ?

**R :** Ouvrez le pool de ce token sur PancakeSwap et relevez le taux de frais (0,01 % / 0,05 % / 0,25 % / 1 %), puis sélectionnez le même palier sur la page. Un mauvais choix se traduit généralement par « cotation illisible ».

### Q : Comment sont calculés les frais de service ?

**R :** 0,008 BNB par adresse jusqu’à 10 adresses, puis 0,005 BNB par adresse au-delà, payés en une fois par le premier portefeuille ; prévoyez en plus environ 0,001 BNB de gas par portefeuille.

### Q : Les clés privées sont-elles en sécurité ?

**R :** Les clés privées ne servent qu’à signer en local et ne sont jamais envoyées à un serveur. Utilisez de préférence des portefeuilles neufs dédiés et remplacez-les rapidement après la vente.

### Q : Pourquoi une transaction d’approbation apparaît-elle ?

**R :** Si le portefeuille n’a pas encore approuvé le token auprès du routeur concerné, le système approuve d’abord automatiquement, puis vend ; l’approbation et la vente figurent toutes deux dans la liste des résultats.

## Se connecter à GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**
