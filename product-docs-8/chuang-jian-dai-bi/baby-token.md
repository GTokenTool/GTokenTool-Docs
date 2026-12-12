---
description: "Token à dividendes aux détenteurs : la taxe de transaction est convertie en devise de dividendes et versée selon la quantité détenue ; frais de déploiement de 0.05 BNB sur BSC."
---

# Token à dividendes aux détenteurs

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tokenfactory?chainId=56)** <!-- tool-cta -->

Le token à dividendes aux détenteurs convertit une partie des frais d’achat et de vente en une devise de dividendes définie, puis la distribue aux détenteurs qui atteignent la détention minimale, au prorata de leur position. Plus vous détenez et plus vous conservez longtemps, plus vous recevez.

## Tutoriel vidéo

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

Les dividendes proviennent des transactions réelles : leur montant dépend du volume. La logique du contrat est plus complexe que celle d’un token standard et le gas de transaction est plus élevé.

## Prérequis

1. Un portefeuille EVM : MetaMask ou tout portefeuille de navigateur compatible avec le réseau visé. Les étapes d’installation sont détaillées dans [Installer le portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Les frais : sur BSC, les frais de déploiement du token à dividendes aux détenteurs sont de **0.05 BNB** ; sur les autres réseaux, le montant affiché sur la page de création fait foi. Le gas on-chain est payé en plus.
3. Les informations du token : nom, symbole, décimales (18 par défaut) et offre totale. Les décimales et l’offre totale ne sont plus modifiables une fois on-chain.
4. Le portefeuille marketing : l’adresse qui perçoit les frais marketing ; le bouton « Utiliser le portefeuille actuel » la remplit rapidement.
5. Les paramètres de dividendes : plateforme d’échange/routeur, devise du pool et devise des dividendes. Utilisez des ERC-20 standard sans taxe pour la devise du pool et celle des dividendes.

## Étapes

### 1. Choisir le réseau et connecter le portefeuille

Ouvrez la page d’émission [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), sélectionnez le réseau dans le menu en haut de page, cliquez sur « Connecter le portefeuille » en haut à droite et choisissez **Injected** (portefeuille en extension de navigateur, comme MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Sélectionnez le réseau dans le menu en haut de page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choisissez Injected lors de la connexion du portefeuille</p></figcaption></figure>

### 2. Choisir les dividendes aux détenteurs et renseigner les informations de base

Dans « Choisir le type de token », cliquez sur **Dividendes aux détenteurs**, puis renseignez le nom, le symbole, les décimales, l’offre totale et l’adresse du portefeuille marketing.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Choisissez les dividendes aux détenteurs et renseignez les informations de base</p></figcaption></figure>

### 3. Renseigner la paire et les paramètres de dividendes

Dans « Paire et dividendes », choisissez la plateforme d’échange/routeur, la devise du pool et la devise des dividendes. La devise des dividendes est celle qui sera versée aux détenteurs, par exemple BNB ou un stablecoin.

Dans les « Options de fonction », activez le « Réglage des frais d’achat/vente » et définissez les taux d’achat et de vente ainsi que la part des dividendes ; le seuil de distribution et les autres détails se saisissent dans les réglages dépliés. Pour les tokens à dividendes, une fois les frais activés, les frais de dividendes à l’achat et à la vente ne peuvent pas être tous les deux à 0, sinon aucun dividende n’est généré.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Choisissez la devise des dividendes et réglez les frais</p></figcaption></figure>

### 4. Vérifier les frais et déployer

Vérifiez que les « frais de déploiement de la plateforme pour cette opération » sont bien de **0.05 BNB** ; les frais de réseau du portefeuille sont facturés en plus. Cliquez sur « Créer le token », contrôlez le réseau, les frais de plateforme et le gas dans votre portefeuille, puis confirmez la transaction et attendez qu’elle soit on-chain.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Vérifiez les frais de plateforme, puis cliquez sur « Créer le token »</p></figcaption></figure>

### 5. Une fois le déploiement terminé

La page affiche l’adresse du contrat ainsi qu’un accès à la « Gestion du token ». Pour que le token soit négociable, il faut encore ajouter de la liquidité via l’outil de création de pool ; les dividendes ne sont générés qu’à partir du moment où il y a du volume.

## Résultat et points importants

* Les dividendes sont répartis au prorata de la détention : les adresses qui n’atteignent pas la détention minimale n’en reçoivent pas.
* Les dividendes proviennent des frais d’achat et de vente ; avec un volume faible, ils sont très réduits.
* Les frais non distribués ou dont la conversion échoue retournent au portefeuille marketing.
* Par défaut, seuls les achats et ventes sur DEX sont taxés ; si vous activez les frais de transfert, les transferts entre portefeuilles le sont aussi.
* Les contrats à dividendes consomment plus de gas : ils ne conviennent pas au trading intensif sur une chaîne où le gas coûte cher.

## Questions fréquentes

### Q : Comment recevoir des dividendes ?

**R :** Détenez le token au-delà de la détention minimale définie sur la page : dès que des transactions génèrent des frais, les dividendes sont distribués automatiquement au prorata de votre position.

### Q : Peut-on changer la devise des dividendes ?

**R :** La devise des dividendes se choisit au déploiement ; ensuite, seuls les éléments modifiables affichés dans le contrat et la console peuvent être changés.

### Q : Pourquoi aucun dividende n’est-il versé ?

**R :** Vérifiez d’abord que le token a un volume de transactions réel, que les frais de dividendes ne sont pas réglés sur 0 et que votre détention atteint le seuil.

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

