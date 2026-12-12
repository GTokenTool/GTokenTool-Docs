---
description: "Token à retour marketing : la taxe de transaction alimente automatiquement le portefeuille marketing et renforce la liquidité ; frais de déploiement de 0.05 BNB sur BSC."
---

# Token à retour marketing

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tokenfactory?chainId=56)** <!-- tool-cta -->

Le token à retour marketing prélève des frais sur les achats et les ventes : ils alimentent automatiquement le portefeuille marketing, reviennent au pool de liquidité et peuvent aussi être détruits. Les fonds marketing s’accumulent au fil des transactions réelles, sans encaissement manuel à chaque fois : ce type convient aux projets qui ont besoin d’un budget de promotion sur la durée.

## Tutoriel vidéo

{% embed url="https://youtu.be/St1s7sSG4ug" %}

Les taux d’achat et de vente se règlent séparément ; la part réinvestie vient épaissir le pool pour que la liquidité augmente avec le volume.

## Prérequis

1. Un portefeuille EVM : MetaMask ou tout portefeuille de navigateur compatible avec le réseau visé. Les étapes d’installation sont détaillées dans [Installer le portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Les frais : sur BSC, les frais de déploiement du token à retour marketing sont de **0.05 BNB** ; sur les autres réseaux, le montant affiché sur la page de création fait foi. Le gas on-chain est payé en plus.
3. Les informations du token : nom, symbole, décimales (18 par défaut) et offre totale. Les décimales et l’offre totale ne sont plus modifiables une fois on-chain.
4. Le portefeuille marketing : l’adresse qui perçoit les frais marketing ; le bouton « Utiliser le portefeuille actuel » la remplit rapidement.
5. La paire : plateforme d’échange/routeur et devise du pool ; privilégiez un ERC-20 standard sans taxe.

## Étapes

### 1. Choisir le réseau et connecter le portefeuille

Ouvrez la page d’émission [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), sélectionnez le réseau dans le menu en haut de page, cliquez sur « Connecter le portefeuille » en haut à droite et choisissez **Injected** (portefeuille en extension de navigateur, comme MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Sélectionnez le réseau dans le menu en haut de page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choisissez Injected lors de la connexion du portefeuille</p></figcaption></figure>

### 2. Choisir le token à retour marketing et renseigner les informations de base

Dans « Choisir le type de token », cliquez sur **Token à retour marketing**, puis renseignez le nom, le symbole, les décimales, l’offre totale et l’adresse du portefeuille marketing.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Choisissez le token à retour marketing et renseignez les informations de base</p></figcaption></figure>

### 3. Renseigner la paire et les options de fonction

Dans « Paire et dividendes », choisissez la plateforme d’échange/routeur et la devise du pool, par exemple PancakeSwap V2 + BNB. Les frais réinvestis sont automatiquement rajoutés à ce pool.

Activez les « Options de fonction » selon vos besoins : ouverture du trading, réglage des frais d’achat/vente (parts marketing / réinvestissement / destruction), anti-bots, ajout d’adresses de détenteurs, limite d’achat, frais de transfert, parrainage. Sans le « Réglage des frais d’achat/vente », aucune taxe d’achat ou de vente n’est prélevée et les options citées (limite d’achat, etc.) restent sans effet.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>Choisissez la paire, configurez les frais et les options selon vos besoins</p></figcaption></figure>

### 4. Vérifier les frais et déployer

Vérifiez que les « frais de déploiement de la plateforme pour cette opération » sont bien de **0.05 BNB** ; les frais de réseau du portefeuille sont facturés en plus. Cliquez sur « Créer le token », contrôlez le réseau, les frais de plateforme et le gas dans votre portefeuille, puis confirmez la transaction et attendez qu’elle soit on-chain.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Vérifiez les frais de plateforme, puis cliquez sur « Créer le token »</p></figcaption></figure>

### 5. Une fois le déploiement terminé

La page affiche l’adresse du contrat ainsi qu’un accès à la « Gestion du token ». Pour que le token soit négociable, il faut encore ajouter de la liquidité via l’outil de création de pool.

## Résultat et points importants

* Les frais de vente alimentent le portefeuille marketing, la part réinvestie renforce automatiquement la liquidité et la part détruite est définie dans les réglages de frais.
* Les taux d’achat et de vente peuvent différer ; ils se saisissent séparément dans le réglage des frais d’achat/vente.
* Par défaut, seuls les achats et ventes sur DEX sont taxés ; si vous activez les frais de transfert, les transferts entre portefeuilles le sont aussi.
* Les paramètres modifiables après le déploiement sont ceux affichés dans la console du token.

## Questions fréquentes

### Q : Comment les frais marketing sont-ils répartis ?

**R :** Dans le « Réglage des frais d’achat/vente », définissez séparément les parts marketing, réinvestissement et destruction : la part marketing va au portefeuille marketing, la part réinvestie retourne dans le pool et la part détruite est envoyée à l’adresse trou noir.

### Q : Que se passe-t-il si je n’active pas les frais d’achat/vente ?

**R :** Aucune taxe d’achat ou de vente n’est prélevée et aucun retour marketing n’est généré ; les réglages comme la limite par transaction restent également sans effet.

### Q : Les transferts sont-ils taxés ?

**R :** Par défaut, seuls les achats et ventes sur DEX sont taxés ; si vous activez les « frais de transfert », les transferts entre portefeuilles le sont aussi.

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

