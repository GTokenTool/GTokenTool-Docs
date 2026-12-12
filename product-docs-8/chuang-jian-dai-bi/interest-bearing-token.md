---
description: "Token à intérêts composés : le solde détenu croît chaque jour au taux quotidien ; frais de déploiement de 0.05 BNB sur BSC."
---

# Token à intérêts composés

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tokenfactory?chainId=56)** <!-- tool-cta -->

Le token à intérêts composés fait croître le solde détenu au taux quotidien pendant une durée définie : le solde augmente automatiquement avec le temps, puis cesse de croître à l’échéance en conservant sa valeur finale, sans revenir au capital initial.

## Tutoriel vidéo

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

Ce type convient aux projets qui offrent une incitation claire à la détention longue durée. Les paramètres des intérêts composés peuvent être définis dès le déploiement, ou rester désactivés puis être renseignés plus tard dans la console du token ; une fois les intérêts commencés, les paramètres sont verrouillés.

## Prérequis

1. Un portefeuille EVM : MetaMask ou tout portefeuille de navigateur compatible avec le réseau visé. Les étapes d’installation sont détaillées dans [Installer le portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Les frais : sur BSC, les frais de déploiement du token à intérêts composés sont de **0.05 BNB** ; sur les autres réseaux, le montant affiché sur la page de création fait foi. Le gas on-chain est payé en plus.
3. Les informations du token : nom, symbole, décimales (18 par défaut) et offre totale. Les décimales et l’offre totale ne sont plus modifiables une fois on-chain.
4. Le portefeuille marketing : l’adresse qui perçoit les frais marketing ; le bouton « Utiliser le portefeuille actuel » la remplit rapidement.
5. Les paramètres des intérêts composés : taux quotidien, date de début et nombre de jours de validité ; s’ils ne sont pas activés, aucun intérêt n’est produit après le déploiement.

## Étapes

### 1. Choisir le réseau et connecter le portefeuille

Ouvrez la page d’émission [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), sélectionnez le réseau dans le menu en haut de page, cliquez sur « Connecter le portefeuille » en haut à droite et choisissez **Injected** (portefeuille en extension de navigateur, comme MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Sélectionnez le réseau dans le menu en haut de page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choisissez Injected lors de la connexion du portefeuille</p></figcaption></figure>

### 2. Choisir les intérêts composés et renseigner les informations de base

Dans « Choisir le type de token », cliquez sur **Token à intérêts composés**, puis renseignez le nom, le symbole, les décimales, l’offre totale et l’adresse du portefeuille marketing.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Choisissez les intérêts composés et renseignez les informations de base</p></figcaption></figure>

### 3. Régler les intérêts composés et les frais

Dans les « Options de fonction », activez le « Réglage des intérêts composés » : saisissez le taux quotidien, la date de début et le nombre de jours de validité ; à l’échéance, le solde cesse de croître et conserve sa valeur finale.

Réglez ensuite, selon vos besoins, les taux d’achat et de vente et les paramètres de retour marketing. La logique de transaction des tokens à intérêts composés est plus complexe et le gas plus élevé que pour un token standard.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Réglez les paramètres des intérêts composés et les frais</p></figcaption></figure>

### 4. Vérifier les frais et déployer

Vérifiez que les « frais de déploiement de la plateforme pour cette opération » sont bien de **0.05 BNB** ; les frais de réseau du portefeuille sont facturés en plus. Cliquez sur « Créer le token », contrôlez le réseau, les frais de plateforme et le gas dans votre portefeuille, puis confirmez la transaction et attendez qu’elle soit on-chain.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Vérifiez les frais de plateforme, puis cliquez sur « Créer le token »</p></figcaption></figure>

### 5. Une fois le déploiement terminé

La page affiche l’adresse du contrat ainsi qu’un accès à la « Gestion du token ». Pour que le token soit négociable, il faut encore ajouter de la liquidité via l’outil de création de pool.

## Résultat et points importants

* Les paramètres restent modifiables avant le début des intérêts composés ; une fois commencés, ils sont verrouillés et ne peuvent plus être changés.
* Désactiver les intérêts composés arrête simplement la production d’intérêts ; ils peuvent être réactivés ensuite.
* À l’échéance, le solde cesse de croître et conserve sa valeur finale, sans revenir au capital initial.
* Si les intérêts composés ne sont pas activés au déploiement, ils peuvent être configurés plus tard dans la console du token.
* Les contrats à intérêts composés consomment plus de gas : ils ne conviennent pas au trading intensif sur une chaîne où le gas coûte cher.

## Questions fréquentes

### Q : Peut-on modifier le taux une fois les intérêts commencés ?

**R :** Non. Il est modifiable avant le début des intérêts composés, puis verrouillé.

### Q : Que se passe-t-il si je désactive les intérêts composés ?

**R :** La production d’intérêts s’arrête simplement, le solde conserve sa valeur actuelle et les intérêts peuvent être réactivés ensuite.

### Q : Que se passe-t-il à l’échéance ?

**R :** La croissance s’arrête, le solde conserve sa valeur finale et ne revient pas au capital initial.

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

