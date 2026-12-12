---
description: "Token à dividendes « trou noir » : une partie de la taxe de transaction est détruite, l’autre récompense ceux qui détruisent ; frais de déploiement de 0.01 BNB sur BSC."
---

# Créer un token à dividendes « trou noir »

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tokenfactory?chainId=56)** <!-- tool-cta -->

Le token à dividendes « trou noir » prélève des frais sur les achats et les ventes : une partie est envoyée à l’adresse trou noir pour destruction, l’autre récompense les détenteurs qui transfèrent volontairement leurs tokens vers cette adresse. La devise des dividendes et la répartition des taux se choisissent au déploiement ; la devise des dividendes ne peut plus être modifiée ensuite.

Les dividendes dépendent du volume réel de transactions et des destructions volontaires des utilisateurs : ils n’apparaissent pas par magie. Ce type de contrat a une logique complexe et un gas de transaction plus élevé ; il est déconseillé sur les chaînes où le gas coûte cher, comme Ethereum.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## Prérequis

1. Un portefeuille EVM : MetaMask ou tout portefeuille de navigateur compatible avec le réseau visé. Les étapes d’installation sont détaillées dans [Installer le portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Les frais : sur BSC, les frais de déploiement du token à dividendes « trou noir » sont de **0.01 BNB** ; sur les autres réseaux, le montant affiché sur la page de création fait foi. Le gas on-chain est payé en plus.
3. Les informations du token : nom, symbole, décimales (18 par défaut) et offre totale. Les décimales et l’offre totale ne sont plus modifiables une fois on-chain.
4. Le portefeuille marketing : l’adresse qui perçoit les frais marketing ; le bouton « Utiliser le portefeuille actuel » la remplit rapidement.
5. Les paramètres de dividendes : plateforme d’échange/routeur, devise du pool et devise des dividendes. Utilisez des ERC-20 standard sans taxe pour la devise du pool et celle des dividendes ; la devise des dividendes est définitive après le déploiement.

## Étapes

### 1. Choisir le réseau et connecter le portefeuille

Ouvrez la page d’émission [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), sélectionnez le réseau dans le menu en haut de page, cliquez sur « Connecter le portefeuille » en haut à droite et choisissez **Injected** (portefeuille en extension de navigateur, comme MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Sélectionnez le réseau dans le menu en haut de page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choisissez Injected lors de la connexion du portefeuille</p></figcaption></figure>

### 2. Choisir les dividendes « trou noir » et renseigner les informations de base

Dans « Choisir le type de token », cliquez sur **Dividendes « trou noir »**, puis renseignez le nom, le symbole, les décimales, l’offre totale et l’adresse du portefeuille marketing.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Choisissez les dividendes « trou noir » et renseignez les informations de base</p></figcaption></figure>

### 3. Renseigner la paire et les dividendes

Dans « Paire et dividendes », choisissez la plateforme d’échange/routeur, la devise du pool et la devise des dividendes, par exemple PancakeSwap V2 + BNB + BNB.

Les « Options de fonction » ci-dessous s’activent selon vos besoins ; chaque interrupteur ouvre ses propres réglages détaillés :

* **Ouverture du trading** : immédiate ou à l’heure programmée ; sans ouverture, le trading reste fermé après l’émission et peut être activé plus tard depuis la console.
* **Réglage des frais d’achat/vente** : taux d’achat et de vente distincts, répartis proportionnellement entre le portefeuille marketing, le trou noir, le pool de liquidité et les dividendes.
* **Anti-bots** : les adresses qui tradent dans les secondes suivant l’ouverture sont blacklistées.
* **Ajouter des adresses de détenteurs** : chaque transaction distribue l’unité minimale du token à plusieurs adresses aléatoires.
* **Limite d’achat** : plafonne le montant d’un achat ou d’une vente et la position maximale par adresse.
* **Frais de transfert** : les transferts entre portefeuilles sont aussi taxés (par défaut, seuls les achats et ventes sur DEX le sont).
* **Parrainage** : l’utilisateur transfère 1 token pour s’adosser à un parrain, avec des récompenses par niveau.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>Choisissez la paire et la devise des dividendes, activez les options de fonction selon vos besoins</p></figcaption></figure>

### 4. Vérifier les frais et déployer

Descendez jusqu’à la section « Déploiement » et vérifiez que les frais de déploiement de la plateforme sont bien de **0.01 BNB** ; les frais de réseau du portefeuille sont facturés en plus. Cliquez sur « Créer le token », contrôlez le réseau, les frais de plateforme et le gas dans votre portefeuille, puis confirmez la transaction et attendez qu’elle soit on-chain.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Vérifiez les frais de plateforme, puis cliquez sur « Créer le token »</p></figcaption></figure>

### 5. Une fois le déploiement terminé

La page affiche l’adresse du contrat ainsi qu’un accès à la « Gestion du token ». Après sa création, le token ne permet que des transferts : pour l’acheter et le vendre, ajoutez de la liquidité via l’outil de création de pool.

## Résultat et points importants

* La devise des dividendes est figée au déploiement et ne peut plus être modifiée.
* L’adresse trou noir n’a pas de clé privée (`0x000000000000000000000000000000000000dEaD`) : la destruction est irréversible.
* Par défaut, seuls les achats et ventes sur DEX sont taxés ; si vous activez les frais de transfert, les transferts entre portefeuilles le sont aussi.
* Les dividendes dépendent du volume réel de transactions et des destructions : avec un volume faible, ils sont très réduits.
* La logique est complexe et le gas de transaction plus élevé que pour un token standard ; l’usage sur une chaîne où le gas coûte cher est déconseillé.

## Questions fréquentes

### Q : Comment les dividendes sont-ils calculés ?

**R :** Ils sont distribués au prorata de la quantité détruite par chaque utilisateur rapportée à la quantité détruite sur l’ensemble du réseau : plus vous détruisez, plus votre part est élevée. La devise des dividendes et la répartition des taux sont fixées au déploiement.

### Q : Peut-on changer la devise des dividendes ?

**R :** Non. Elle est inscrite dans le contrat au déploiement et devient définitive.

### Q : Les transferts sont-ils taxés ?

**R :** Par défaut, seuls les achats et ventes sur DEX sont taxés ; les transferts entre portefeuilles ne le sont pas. Si vous activez les « frais de transfert », les transferts sont également taxés.

### Q : Le token est-il négociable dès son émission ?

**R :** Non. Il faut d’abord ajouter de la liquidité via l’outil de création de pool pour que le token puisse s’acheter et se vendre.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
