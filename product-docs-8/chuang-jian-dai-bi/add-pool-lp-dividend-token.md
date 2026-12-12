---
description: "Ajout de pool (token à dividendes LP) : la taxe de transaction est répartie entre les fournisseurs de liquidité selon leur poids LP ; frais de déploiement de 0.05 BNB sur BSC."
---

# Ajout de pool (token à dividendes LP)

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tokenfactory?chainId=56)** <!-- tool-cta -->

Le token à ajout de pool (dividendes LP) reverse une partie des frais d’achat et de vente aux véritables fournisseurs de liquidité, au prorata de leur poids LP : les adresses qui ont ajouté de la liquidité au pool et détiennent des LP reçoivent des dividendes proportionnels à leur part. Ce type convient aux projets qui veulent approfondir le pool, réduire le slippage et encourager le market making sur la durée.

## Tutoriel vidéo

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

Les dividendes étant réservés aux LP, il faut d’abord de la liquidité ; le « montant minimum d’ajout au pool » de la page sert à bloquer les ajouts inférieurs au seuil.

## Prérequis

1. Un portefeuille EVM : MetaMask ou tout portefeuille de navigateur compatible avec le réseau visé. Les étapes d’installation sont détaillées dans [Installer le portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Les frais : sur BSC, les frais de déploiement du token à ajout de pool (dividendes LP) sont de **0.05 BNB** ; sur les autres réseaux, le montant affiché sur la page de création fait foi. Le gas on-chain est payé en plus.
3. Les informations du token : nom, symbole, décimales (18 par défaut) et offre totale. Les décimales et l’offre totale ne sont plus modifiables une fois on-chain.
4. Le portefeuille marketing : l’adresse qui perçoit les frais marketing ; le bouton « Utiliser le portefeuille actuel » la remplit rapidement.
5. Les paramètres de dividendes : montant minimum d’ajout au pool, plateforme d’échange/routeur, devise du pool et devise des dividendes.

## Étapes

### 1. Choisir le réseau et connecter le portefeuille

Ouvrez la page d’émission [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), sélectionnez le réseau dans le menu en haut de page, cliquez sur « Connecter le portefeuille » en haut à droite et choisissez **Injected** (portefeuille en extension de navigateur, comme MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Sélectionnez le réseau dans le menu en haut de page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choisissez Injected lors de la connexion du portefeuille</p></figcaption></figure>

### 2. Choisir l’ajout de pool (dividendes LP) et renseigner les informations de base

Dans « Choisir le type de token », cliquez sur **Ajout de pool (token à dividendes LP)**, puis renseignez le nom, le symbole, les décimales, l’offre totale et l’adresse du portefeuille marketing.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Choisissez l’ajout de pool (dividendes LP) et renseignez les informations de base</p></figcaption></figure>

### 3. Renseigner la paire et les paramètres de dividendes

Le « montant minimum d’ajout au pool » se saisit en quantité réellement transférée au Pair dans la devise de la paire : par exemple 5 pour USDT, ou l’équivalent en BNB ; toute transaction d’ajout inférieure à ce montant est annulée.

Choisissez ensuite la plateforme d’échange/routeur, la devise du pool et la devise des dividendes. Après avoir activé le « Réglage des frais d’achat/vente », définissez les taux d’achat et de vente ainsi que la part des dividendes LP.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Saisissez le montant minimum d’ajout au pool et choisissez la paire</p></figcaption></figure>

### 4. Vérifier les frais et déployer

Vérifiez que les « frais de déploiement de la plateforme pour cette opération » sont bien de **0.05 BNB** ; les frais de réseau du portefeuille sont facturés en plus. Cliquez sur « Créer le token », contrôlez le réseau, les frais de plateforme et le gas dans votre portefeuille, puis confirmez la transaction et attendez qu’elle soit on-chain.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Vérifiez les frais de plateforme, puis cliquez sur « Créer le token »</p></figcaption></figure>

### 5. Une fois le déploiement terminé

La page affiche l’adresse du contrat ainsi qu’un accès à la « Gestion du token ». Pour que le token soit négociable, il faut créer le pool et y ajouter de la liquidité ; les dividendes ne sont générés qu’une fois qu’il existe des LP et du volume.

## Résultat et points importants

* Les dividendes ne sont versés qu’aux détenteurs de LP : une adresse qui n’a pas ajouté de liquidité n’en reçoit pas.
* Les ajouts de liquidité inférieurs au montant minimum sont annulés : vérifiez la quantité réelle dans la devise de la paire avant de saisir la valeur.
* Les dividendes proviennent des frais d’achat et de vente ; avec un volume faible, ils sont très réduits.
* Par défaut, seuls les achats et ventes sur DEX sont taxés ; si vous activez les frais de transfert, les transferts entre portefeuilles le sont aussi.

## Questions fréquentes

### Q : Que signifie le montant minimum d’ajout au pool ?

**R :** Il se calcule sur la quantité réellement transférée au Pair dans la devise de la paire : toute transaction d’ajout inférieure à ce montant échoue et est annulée.

### Q : Qui reçoit les dividendes LP ?

**R :** Les adresses qui ont ajouté de la liquidité dans le pool concerné et détiennent des LP, à hauteur de leur part de LP.

### Q : Reçoit-on des dividendes sans avoir ajouté de liquidité ?

**R :** Non. Les dividendes LP sont réservés aux fournisseurs de liquidité.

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

