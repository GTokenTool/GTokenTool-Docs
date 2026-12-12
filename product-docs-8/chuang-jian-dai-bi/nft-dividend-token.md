---
description: "Token à dividendes NFT + LP : la taxe de transaction est répartie entre les détenteurs de NFT et les LP ; frais de déploiement de 0.05 BNB sur BSC."
---

# Token à dividendes NFT + LP

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tokenfactory?chainId=56)** <!-- tool-cta -->

Le token à dividendes NFT + LP répartit les frais d’achat et de vente entre deux catégories de bénéficiaires : les adresses qui détiennent la collection NFT désignée et les LP qui ont ajouté de la liquidité au pool. Ce type convient aux projets qui disposent déjà d’une communauté NFT et souhaitent lier NFT et token.

## Tutoriel vidéo

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

Le contrat NFT doit obligatoirement être une collection émise par la plateforme et non destructible ; avec un autre ERC-721, le scan des NFT peut être incomplet ou les dividendes ne pas être versés.

## Prérequis

1. Un portefeuille EVM : MetaMask ou tout portefeuille de navigateur compatible avec le réseau visé. Les étapes d’installation sont détaillées dans [Installer le portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Les frais : sur BSC, les frais de déploiement du token à dividendes NFT + LP sont de **0.05 BNB** ; sur les autres réseaux, le montant affiché sur la page de création fait foi. Le gas on-chain est payé en plus.
3. Les informations du token : nom, symbole, décimales (18 par défaut) et offre totale. Les décimales et l’offre totale ne sont plus modifiables une fois on-chain.
4. L’adresse du contrat NFT : seules les collections NFT non destructibles émises par la plateforme sont prises en charge.
5. Les paramètres de dividendes : dividende par NFT et par distribution (exprimé dans la devise des dividendes, 0.005 par défaut), montant minimum d’ajout au pool, plateforme d’échange/routeur, devise du pool et devise des dividendes.

## Étapes

### 1. Choisir le réseau et connecter le portefeuille

Ouvrez la page d’émission [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), sélectionnez le réseau dans le menu en haut de page, cliquez sur « Connecter le portefeuille » en haut à droite et choisissez **Injected** (portefeuille en extension de navigateur, comme MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Sélectionnez le réseau dans le menu en haut de page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choisissez Injected lors de la connexion du portefeuille</p></figcaption></figure>

### 2. Choisir les dividendes NFT + LP et renseigner les informations de base

Dans « Choisir le type de token », cliquez sur **Dividendes NFT + LP**, puis renseignez le nom, le symbole, les décimales, l’offre totale et l’adresse du portefeuille marketing.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>Choisissez les dividendes NFT + LP et renseignez les informations de base</p></figcaption></figure>

### 3. Renseigner les NFT, la paire et les paramètres de dividendes

Renseignez successivement :

* **Adresse du contrat NFT** : uniquement les collections NFT non destructibles émises par la plateforme.
* **Dividende par NFT et par distribution** : exprimé dans la devise des dividendes, 0.005 par défaut ; lors des achats, ventes ou transferts simples, le solde de la route de distribution est vérifié et les dividendes sont versés automatiquement.
* **Montant minimum d’ajout au pool** : à saisir en quantité réellement transférée au Pair dans la devise de la paire ; tout ajout inférieur à ce montant est annulé.
* **Plateforme d’échange/routeur, devise du pool, devise des dividendes**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>Renseignez le contrat NFT, le montant des dividendes et la paire</p></figcaption></figure>

### 4. Vérifier les frais et déployer

Vérifiez que les « frais de déploiement de la plateforme pour cette opération » sont bien de **0.05 BNB** ; les frais de réseau du portefeuille sont facturés en plus. Cliquez sur « Créer le token », contrôlez le réseau, les frais de plateforme et le gas dans votre portefeuille, puis confirmez la transaction et attendez qu’elle soit on-chain.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Vérifiez les frais de plateforme, puis cliquez sur « Créer le token »</p></figcaption></figure>

### 5. Une fois le déploiement terminé

La page affiche l’adresse du contrat ainsi qu’un accès à la « Gestion du token ». Pour que le token soit négociable, il faut encore ajouter de la liquidité via l’outil de création de pool ; les dividendes NFT et LP ne sont générés qu’à partir du moment où il y a du volume.

## Résultat et points importants

* Le contrat NFT doit être une collection émise par la plateforme et non destructible, sinon le scan peut être incomplet ou les dividendes ne pas être versés.
* Les dividendes NFT et LP sont distribués en même temps ; la répartition entre les deux se configure dans les réglages de frais.
* Les dividendes proviennent des frais d’achat et de vente ; avec un volume faible, ils sont très réduits.
* Par défaut, seuls les achats et ventes sur DEX sont taxés ; si vous activez les frais de transfert, les transferts entre portefeuilles le sont aussi.

## Questions fréquentes

### Q : Peut-on utiliser son propre contrat NFT ?

**R :** Ce n’est pas conseillé. Seules les collections NFT non destructibles émises par la plateforme sont prises en charge ; avec un autre ERC-721, le scan des NFT peut être incomplet ou les dividendes ne pas être versés correctement.

### Q : Comment les dividendes NFT sont-ils versés ?

**R :** Lors des achats, ventes ou transferts simples, le solde de la route de distribution est vérifié, puis le montant défini par NFT est versé automatiquement aux détenteurs de NFT.

### Q : Peut-on ajuster la répartition entre dividendes NFT et LP ?

**R :** Oui, les parts respectives des dividendes NFT et LP se configurent séparément dans le « Réglage des frais d’achat/vente ».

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

