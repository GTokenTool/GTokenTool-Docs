---
description: "Créer un pool de liquidité Cetus sur Sui : choisissez la paire, le prix initial et la quantité à déposer."
---

# Guide : créer un pool stable Cetus sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/LiquidityManagement/createPool)** <!-- tool-cta -->

L’outil de création de liquidité de GTokenTool permet de créer un pool de liquidité pour un token sur Cetus : connectez le portefeuille, choisissez le token de base et le token de cotation, saisissez le prix initial et la quantité à déposer, puis signez dans le portefeuille pour créer le pool et y injecter la liquidité.

Les frais de service de la plateforme sont de **1 SUI / transaction**, auxquels s’ajoutent les frais de création de pool de Cetus et le gas du réseau.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Prévoyez dans le portefeuille **les deux tokens** (token de base et token de cotation) ainsi que suffisamment de SUI.
3. Vérifiez que le solde des deux tokens est suffisant, sinon l’ajout échoue.

## Étapes

### 1. Ouvrez la création de liquidité et connectez le wallet

Créer de la liquidité : [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

En haut à droite, vérifiez que le réseau est « Mainnet » et cliquez sur « Connecter le wallet ». Sui Wallet (Slush) est recommandé.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Choisissez le token de base et le token de cotation

* **Token de base** : choisissez le token que vous avez émis ou que vous souhaitez mettre en pool (la liste provient des tokens du portefeuille connecté) ;
* **Token de cotation** : ouvrez la liste déroulante et choisissez SUI, USDC ou USDT.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="Sélection de la paire"><figcaption><p>Paire : token de base et token de cotation</p></figcaption></figure>

### 3. Définissez le prix initial

Le « prix d’ouverture » correspond au nombre de tokens de cotation pour 1 token de base : par exemple, `0.001` signifie qu’un token de base est valorisé 0.001 token de cotation.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Définition du prix initial"><figcaption><p>Prix d’ouverture : nombre de tokens de cotation pour 1 token de base</p></figcaption></figure>

### 4. Saisissez la quantité à déposer

Indiquez la quantité de token de cotation : la quantité de token de base est calculée automatiquement à partir du prix initial. Les raccourcis 20 % / 50 % / 80 % / 100 % sont également disponibles.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Saisie de la quantité à déposer"><figcaption><p>Quantité : saisissez le montant en token de cotation, le token de base est calculé automatiquement</p></figcaption></figure>

### 5. Cliquez sur « Créer » et signez

Vérifiez la paire, le prix initial, les quantités et les « frais de 1 SUI » affichés sur la page, cliquez sur le bouton de création, puis confirmez la transaction et le paiement des frais de création dans le portefeuille.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Création et frais"><figcaption><p>Vérifiez les frais de 1 SUI, cliquez sur le bouton et signez dans le portefeuille</p></figcaption></figure>

## Résultat et points importants

* La page affiche un hash de transaction et le pool est visible sur Suiscan / Cetus : le pool a bien été créé.
* Le prix initial fixe le prix d’ouverture du pool : vérifiez-le avant de valider ; ensuite, le prix dépend des échanges dans le pool.
* Les deux tokens doivent disposer d’un solde suffisant : si l’un des deux manque, l’opération échoue.
* Les frais de service de la plateforme sont de **1 SUI / transaction**, auxquels s’ajoutent les frais de création de pool de Cetus et le gas réseau, selon les indications de la page.

## Questions fréquentes

### Q : Quel type de pool est créé ?

**R :** Cet outil crée un pool de liquidité sur Cetus ; la page affiche les frais en vigueur et les paires prises en charge.

### Q : Comment renseigner le prix initial ?

**R :** Indiquez combien de tokens de cotation vaut 1 token de base. Par exemple, si 1 token de base est valorisé 0.01 USDT, saisissez 0.01.

### Q : Que faire si la création échoue ?

**R :** Les causes courantes sont un solde insuffisant sur l’un des deux tokens, un prix initial aberrant ou un réseau saturé. Complétez les soldes, vérifiez les paramètres et réessayez.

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
