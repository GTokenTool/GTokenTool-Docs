---
description: "Créer un token standard : choisir le réseau, connecter le portefeuille, renseigner le nom et l’offre totale, déployer, sans taxe de transaction."
---

# Token standard

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tokenfactory?chainId=56)** <!-- tool-cta -->

Le token standard est le type le plus courant : contrat épuré, sans taxe de transaction ni mécanisme additionnel, utilisable immédiatement dans les portefeuilles, les DEX et les explorateurs de blocs après le déploiement. Il est disponible sur 14 réseaux EVM ; formulaires et étapes sont identiques d’un réseau à l’autre, seuls le standard de token et les frais de déploiement changent.

## Tutoriel vidéo

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

Si vous avez besoin d’une taxe de transaction ou d’un mécanisme de dividendes, consultez d’abord le [Comparatif des types de tokens](dai-bi-lei-xing.md) ; la liste des réseaux et les frais figurent dans [Émission multichaîne](../evm/start/duo-lian-zhi-chi.md).

## Prérequis

1. Un portefeuille EVM : MetaMask ou tout portefeuille de navigateur compatible avec le réseau visé. Les étapes d’installation sont détaillées dans [Installer le portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. La devise native du réseau visé : elle sert à payer les frais de déploiement de la plateforme et le gas on-chain. BNB sur BSC, ETH sur Ethereum / Base / Arbitrum, la devise native sur les autres réseaux.
3. Les informations du token : nom, symbole, décimales (0–18, 18 par défaut) et offre totale. Les décimales et l’offre totale ne sont plus modifiables une fois on-chain.
4. L’adresse du propriétaire : par défaut celle du portefeuille connecté, modifiable par une autre adresse, qui deviendra propriétaire du token.
5. L’adresse du contrat : la page affiche une adresse de contrat par défaut avant le déploiement ; pour une adresse plus facile à retenir, vous pouvez la remplacer par une adresse vanity avant de déployer.

## Étapes

### 1. Choisir le réseau et connecter le portefeuille

Ouvrez la [page de création de token](https://www.gtokentool.com/tokenfactory?chainId=56) et sélectionnez le réseau de déploiement dans le menu en haut de page ; vous pouvez aussi ajouter `?chainId=` à l’URL pour ouvrir directement le réseau voulu.

Cliquez sur « Connecter le portefeuille » en haut à droite, choisissez **Injected** dans la fenêtre (portefeuille en extension de navigateur, comme MetaMask) et vérifiez que le réseau du portefeuille correspond à celui de la page.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Sélectionnez le réseau dans le menu en haut de page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choisissez Injected lors de la connexion du portefeuille</p></figcaption></figure>

### 2. Choisir le token standard et renseigner les informations

Dans « Choisir le type de token », cliquez sur **Token standard**, puis renseignez les informations de base :

* **Nom du token** : le nom complet, celui affiché dans les portefeuilles et sur les sites de cotation, par exemple `GToken Exemple`.
* **Symbole du token** : l’abréviation, par exemple `GTD`, généralement 3 à 5 lettres majuscules.
* **Décimales** : nombre de chiffres après la virgule, 18 par défaut ; 18 offre la meilleure compatibilité.
* **Offre totale** : la quantité frappée en une fois au profit de l’adresse du propriétaire lors du déploiement.
* **Adresse du propriétaire** : par défaut celle du portefeuille connecté, une autre adresse reste possible.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Renseignez les informations du token</p></figcaption></figure>

### 3. Vérifier les frais et déployer

Descendez jusqu’à la section « Déploiement » :

* L’**adresse du contrat** est déjà générée et utilisable telle quelle ; pour une adresse plus facile à retenir, cliquez sur « Envie d’une adresse vanity ? » et remplacez-la.
* Vérifiez que les « frais de déploiement de la plateforme pour cette opération » correspondent au réseau choisi ; les frais de réseau du portefeuille sont facturés en plus et confirmés au moment de la signature.

Cliquez sur « Créer le token », vérifiez le réseau, les frais de plateforme et le gas dans votre portefeuille, puis confirmez la transaction et attendez qu’elle soit on-chain. Tant que le portefeuille n’est pas connecté, le bouton vous invite à le faire.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Vérifiez les frais de plateforme, puis cliquez sur « Créer le token »</p></figcaption></figure>

### 4. Une fois le déploiement terminé

Après confirmation de la transaction, la page affiche l’adresse du contrat du nouveau token ainsi qu’un accès à la « Gestion du token » : c’est là que se font ensuite le changement de nom, l’émission supplémentaire et les autres opérations de gestion.

Copiez l’adresse du contrat et recherchez-la dans l’explorateur de blocs du réseau concerné pour voir le token et la transaction de déploiement. Le nouveau token n’apparaît pas automatiquement dans la liste des actifs du portefeuille : ajoutez-le manuellement via « Ajouter un token / Importer un token » en collant l’adresse du contrat.

## Résultat et points importants

* La page affiche l’adresse du contrat et celle-ci est visible dans l’explorateur de blocs du réseau : le déploiement est terminé.
* Les frais de déploiement de la plateforme dépendent du réseau et du type de token ; le gas on-chain est payé en plus. Le montant exact figure sur l’écran de confirmation du portefeuille.
* Nom, symbole, décimales, offre totale et adresse du contrat ne sont plus modifiables une fois on-chain : vérifiez-les avant de valider.
* Un déploiement qui échoue ne donne lieu à aucun frais de plateforme : un paramètre incorrect est signalé avant la signature dans le portefeuille et aucune transaction n’est envoyée.
* Émettre le token n’est que la première étape : pour qu’il puisse s’acheter et se vendre, il faut encore créer un pool et ajouter de la liquidité.

## Questions fréquentes

### Q : Combien coûte l’émission d’un token standard sur BSC ?

**R :** 0.05 BNB de frais de déploiement de la plateforme, plus le gas on-chain ; le total figure sur l’écran de confirmation du portefeuille. Pour les autres réseaux, voir [Émission multichaîne](../evm/start/duo-lian-zhi-chi.md).

### Q : Comment renseigner les décimales et l’offre totale ?

**R :** Pour la quasi-totalité des tokens, indiquez 18 décimales afin de rester compatible avec les portefeuilles, les DEX et les plateformes d’échange ; saisissez l’offre totale prévue. Les deux valeurs sont définitives après le déploiement.

### Q : Un déploiement échoué entraîne-t-il des frais de plateforme ?

**R :** Non. Un paramètre incorrect est signalé avant la signature dans le portefeuille et aucune transaction n’est envoyée.

### Q : Le token est-il négociable dès sa création ?

**R :** Non. Le token standard est seulement déployé : pour qu’il soit négociable, il faut créer un pool de liquidité sur un DEX.

### Q : Comment ajouter un logo ou publier le code source ?

**R :** Pour le logo, voir [Comment ajouter un logo au token](../dai-bi-zen-me-shang-tou-xiang-logo.md) ; pour la vérification du code source, voir [Publier le code source du contrat](open-source.md).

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

