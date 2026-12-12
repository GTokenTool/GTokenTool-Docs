---
description: "Créer un pool de liquidité PancakeSwap V2 et réaliser le premier achat depuis plusieurs portefeuilles : création du pool et achats regroupés dans le même bloc."
---

# Créer le pool et acheter en même temps (BNB uniquement)

**[Ouvrir l'outil](https://www.gtokentool.com/fr/createLiquidityAndBuy?chainId=56)** <!-- tool-cta -->

Un token fraîchement émis n’a pas de prix tant qu’aucune paire n’existe : le prix n’existe que dans le pool de liquidité. **Créer le pool et acheter en même temps** regroupe en un seul lot la « création du pool de liquidité V2 » et le « premier achat depuis plusieurs portefeuilles ». La transaction de création et les achats de chaque portefeuille visent le même bloc, ce qui réduit la fenêtre pendant laquelle un bot peut passer devant.

Tout le processus **ne demande pas de connecter un portefeuille de navigateur** : la création du pool et les frais de plateforme sont déclenchés par la clé privée du portefeuille créateur que vous saisissez, et les portefeuilles d’achat sont ajoutés par import de clé privée ou par génération. Les clés privées ne servent qu’à signer en local.

## Prérequis

1. Un ordinateur ou un téléphone.
2. Un portefeuille BSC ([tutoriel d’installation de MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. La clé privée du portefeuille créateur : elle crée le pool et paie les frais de plateforme ainsi que le gas.
4. Les adresses de TokenA (token de référence) et de TokenB (token du projet) et les quantités à déposer.
5. La clé privée de chaque portefeuille participant au premier achat et le montant d’achat correspondant.
6. Des frais de service de 0,005 BNB par adresse, payés en une fois par le portefeuille créateur ; prévoyez en plus environ 0,001 BNB de gas par portefeuille d’achat.

## Étapes

### 1. Ouvrir la page et vérifier le réseau

Rendez-vous sur [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56) et vérifiez que le réseau affiché en haut à droite est **BNB Chain**.

La page ne demande pas de connecter un portefeuille : le portefeuille créateur est importé via sa clé privée à l’étape 2.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Créer le pool et acheter en même temps : création et premiers achats multi-portefeuilles dans le même bloc</p></figcaption></figure>

### 2. Saisir la clé privée du portefeuille créateur

Dans « Clé privée du portefeuille créateur de liquidité », saisissez la clé privée (64 caractères hexadécimaux, avec ou sans 0x).

L’**adresse du portefeuille** correspondante et son **solde BNB** s’affichent en dessous. La création du pool, les frais de plateforme et le gas du premier achat du portefeuille créateur sont prélevés sur ce solde : il doit être suffisant.

{% hint style="danger" %}
Utilisez un portefeuille créateur entièrement neuf, jamais un portefeuille qui stocke vos actifs à long terme. La clé privée ne sert qu’à signer en local : elle n’est ni envoyée ni enregistrée.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>Saisir la clé privée du portefeuille créateur : la page affiche l’adresse et le solde BNB</p></figcaption></figure>

### 3. Renseigner les paramètres de liquidité

* **TokenA** : le token de référence, WBNB par défaut ; choisissez un token courant dans la liste déroulante ou collez directement une adresse de contrat ERC-20.
* **Quantité de TokenA** : la quantité de token de référence à placer dans le pool.
* **Adresse de TokenB** : l’adresse du contrat du token que vous avez émis.
* **Quantité de TokenB** : la quantité de tokens du projet à placer dans le pool.

Les deux quantités déterminent le prix d’ouverture : `quantité de TokenA ÷ quantité de TokenB` donne le prix initial. Une fois les champs remplis, la page affiche le symbole, la précision et le solde du portefeuille.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>Saisir les adresses de TokenA / TokenB et les quantités à déposer</p></figcaption></figure>

### 4. Configurer l’interrupteur de trading (facultatif)

Si le contrat de TokenB possède une méthode sans argument du type « ouvrir le trading » (par exemple `openTrading`), cochez « Interrupteur de trading » et saisissez le nom de la méthode. Elle sera appelée après la création du pool, ce qui évite d’aller ouvrir le trading manuellement ensuite.

Si vous n’êtes pas sûr que TokenB dispose de cette méthode, laissez la case décochée.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>Interrupteur de trading : appeler la méthode sans argument de TokenB après la création du pool pour ouvrir les échanges</p></figcaption></figure>

### 5. Importer ou générer les portefeuilles d’achat

Dans « Paramètres d’achat · Boîte à outils », cliquez sur « Générer un portefeuille » ou « Importer un portefeuille » :

* Le montant d’achat de chaque portefeuille se saisit directement dans la colonne « Montant d’achat » du tableau : chaque ligne doit être remplie ;
* Pour un montant identique, utilisez « Montant d’achat uniforme » + « Appliquer à tous » ;
* Prévoyez environ 0,001 BNB de gas par portefeuille ;
* Les frais de service et les frais de création de pool sont payés en une fois par le portefeuille créateur ; les portefeuilles du tableau ne prennent en charge que leur propre achat et leur gas.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>Générer 3 portefeuilles d’achat et saisir un montant d’achat ligne par ligne</p></figcaption></figure>

### 6. Cliquer sur « Confirmer »

Vérifiez le « Total des frais de service » (0,005 BNB par adresse) et le total des achats, puis cliquez sur « Confirmer ».

La page simule d’abord l’ensemble du lot : si une seule transaction échoue, tout s’arrête sans rien dépenser. Une fois la simulation validée, les transactions sont signées en local puis envoyées :

1. les frais de service de la plateforme ;
2. l’approbation de TokenB (si nécessaire) ;
3. la création du pool de liquidité V2 ;
4. le premier achat de chaque portefeuille.

En cas de succès, le champ « Statut » affiche **On-chain** et la page liste chaque transaction du lot (6 transactions avec 3 portefeuilles) ; le hash est consultable via « Explorateur de blocs ».

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Pool créé et achats réussis : frais de plateforme, création du pool et achats de chaque portefeuille regroupés dans le même bloc</p></figcaption></figure>

## Résultat et points importants

* La création du pool et les premiers achats de chaque portefeuille visent le même bloc, ce qui donne un rang d’achat plus précoce ; cela réduit le décalage temporel, sans garantir l’obtention du prix le plus bas.
* Les frais de service sont de 0,005 BNB par adresse, payés en une fois par le portefeuille créateur ; chaque portefeuille d’achat doit conserver du gas en plus.
* Avant la création, l’ensemble du lot est simulé : si une transaction échoue, tout s’arrête sans frais ; l’envoi n’a lieu qu’après validation de la simulation.
* Les clés privées ne servent qu’à signer en local et ne sont jamais envoyées à un serveur. Utilisez de préférence des portefeuilles neufs et remplacez-les rapidement une fois l’opération terminée.
* La page prend en charge le mainnet et le testnet BNB Chain, mais le testnet ne dispose pas du véritable service de regroupement dans un même bloc : pour une émission réelle, fiez-vous au mainnet.

## Questions fréquentes

### Q : Pourquoi l’opération échoue-t-elle parfois ?

**R :** Le plus souvent, le solde BNB du portefeuille créateur ne couvre pas les frais de plateforme, la création du pool et le gas, ou un portefeuille d’achat manque de BNB. La page indique quelle transaction a échoué ; la phase de simulation ne coûte rien.

### Q : Comment sont calculés les frais de service ?

**R :** 0,005 BNB par adresse, payés en une fois par le portefeuille créateur ; le gas de création du pool et le gas propre à chaque portefeuille d’achat sont facturés en plus. Jusqu’à 46 portefeuilles sont pris en charge.

### Q : Les quantités déposées doivent-elles respecter un ratio ?

**R :** Aucune contrainte imposée. Quantité de TokenA ÷ quantité de TokenB donne le prix initial : réglez-le selon votre modèle économique et le prix d’ouverture visé.

### Q : Faut-il obligatoirement renseigner l’interrupteur de trading ?

**R :** Uniquement si le contrat de TokenB contient une méthode sans argument du type « ouvrir le trading » ; sinon, laissez le champ vide, cela ne bloque ni la création du pool ni les achats.

### Q : La page fonctionne-t-elle sur testnet ?

**R :** Elle prend en charge le mainnet et le testnet BNB Chain, mais pour une émission réelle, fiez-vous au mainnet ; le testnet ne dispose pas du véritable service de regroupement dans un même bloc et le comportement peut différer.

### Q : Les clés privées sont-elles en sécurité ?

**R :** Les clés privées ne servent qu’à signer en local et ne sont jamais envoyées à un serveur. Utilisez un portefeuille neuf dédié et remplacez-le rapidement une fois la création terminée.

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
