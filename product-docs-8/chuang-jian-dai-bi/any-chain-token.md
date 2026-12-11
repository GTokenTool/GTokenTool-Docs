---
description: "Créer un token sur n’importe quelle chaîne EVM : le bytecode est déployé directement par votre portefeuille, idéal pour les chaînes récentes ou peu courantes non prises en charge par le site principal."
---

# Créer un token sur n’importe quelle chaîne

La page de création du site principal ne couvre que les réseaux les plus courants. Si votre chaîne cible n’y figure pas, utilisez [token.gtokentool.com](https://token.gtokentool.com/) : aucun contrat de la plateforme n’intervient, le bytecode est remis directement à votre portefeuille pour le déploiement, et toutes les chaînes EVM que le portefeuille sait afficher sont utilisables.

## Différences avec la page de création du site principal

| | Création sur n’importe quelle chaîne | Page de création du site principal |
| --- | --- | --- |
| Réseaux pris en charge | Toute chaîne EVM que le portefeuille peut afficher | Chaînes courantes déjà intégrées au site principal |
| Modèles de token | Token standard, token à taxe uniquement | 7 types de tokens |
| Mode de déploiement | Bytecode déployé directement par le portefeuille | Déploiement via la page de la plateforme |
| Pour qui | Chaînes récentes, chaînes peu courantes, testnets | Projets classiques sur les chaînes courantes |

## Prérequis

1. Un portefeuille EVM, avec le RPC et le chainId du réseau visé déjà ajoutés dans le portefeuille.
2. La devise native du réseau visé, pour payer les frais de déploiement et le gas on-chain. Les FEE affichés en haut de page indiquent le coût du déploiement, une fois le portefeuille connecté.
3. Les informations du token : nom, symbole, décimales (18 par défaut), offre totale et adresse de l’administrateur.

## Étapes

### 1. Ouvrir la page et connecter le portefeuille

Ouvrez [token.gtokentool.com](https://token.gtokentool.com/), cliquez sur « Connecter le portefeuille » en haut à droite et basculez sur le réseau de déploiement dans le portefeuille. Le « Réseau actuel » en haut de page indique le réseau du portefeuille.
<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>Une fois le portefeuille connecté, l’adresse s’affiche en haut ; les FEE et le réseau actuel sont au-dessus de la zone de création</p></figcaption></figure>


### 2. Choisir le modèle de token

- **Token standard** : uniquement nom, symbole, décimales, offre totale et propriétaire, contrat épuré.
- **Token à taxe uniquement** : ajoute au token standard une taxe marketing, une taxe de burn et un portefeuille marketing.
<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>Le choix « Token à taxe uniquement » fait apparaître la taxe marketing, la taxe de burn et le portefeuille marketing</p></figcaption></figure>


### 3. Renseigner les informations du token

Renseignez successivement le nom, le symbole, les décimales, l’offre totale et l’adresse de l’administrateur. Si vous choisissez le token à taxe uniquement, indiquez aussi la taxe marketing, la taxe de burn et le portefeuille marketing qui perçoit les taxes.

Les « Paramètres open source » sont repliés par défaut ; dépliez-les si vous devez également les configurer.
<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Renseignez le nom, le symbole, les décimales, l’offre totale et l’adresse de l’administrateur</p></figcaption></figure>


### 4. Vérifier les frais et déployer

La page affiche le coût du déploiement dans la zone FEE ; le gas on-chain est payé en plus. Après vérification, cliquez sur « Créer le token », contrôlez le réseau et le montant dans la fenêtre du portefeuille, puis confirmez la transaction.
<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>Après le déploiement, vous pouvez renoncer à la propriété du contrat dans « Outils du token »</p></figcaption></figure>


## Une fois le déploiement terminé

1. Copiez l’adresse du contrat et vérifiez le nom et l’offre totale du token dans l’explorateur de blocs du réseau visé.
2. Dans le portefeuille, utilisez « Importer un token » et collez l’adresse du contrat pour afficher le solde.
3. Pour que les sites de cotation affichent l’icône, soumettez les informations en suivant [Comment ajouter un logo au token](../dai-bi-zen-me-shang-tou-xiang-logo.md).
4. Dans « Outils du token », en bas de page, saisissez l’adresse du token pour pouvoir renoncer à la propriété de ce contrat.
5. Pour rendre le token négociable, créez d’abord la liquidité : voir [Liquidité et création de pool](../evm/liquidity/README.md).

## Résultat et points importants

* Une fois la transaction envoyée par la page, le déploiement est terminé dès que l’adresse du contrat apparaît dans l’explorateur de blocs du réseau visé.
* Les FEE correspondent aux frais de déploiement de la plateforme ; le gas on-chain est facturé séparément par le réseau. Les FEE varient selon la chaîne et le montant affiché sur la page fait foi.
* Nom, symbole, décimales et offre totale ne sont plus modifiables une fois inscrits dans le contrat.
* L’abandon de propriété est irréversible : assurez-vous de ne plus vouloir modifier le contrat avant de l’exécuter.
* Émettre le token n’est que la première étape : avant toute transaction, il faut créer un pool et ajouter de la liquidité.

## Questions fréquentes

### Q : Quelles chaînes sont utilisables ?

Tous les réseaux EVM que le portefeuille peut ajouter et afficher, y compris les chaînes récentes et peu courantes absentes du site principal. Les chaînes non EVM (Solana, TON, Sui, Tron) ne passent pas par cette page : utilisez leurs sites dédiés.

### Q : Quelle différence avec la page de création du site principal ?

Le site principal s’organise autour des réseaux déjà intégrés et des 7 types de tokens, le déploiement étant effectué par la page de la plateforme ; la page « n’importe quelle chaîne » ne propose que le token standard et le token à taxe uniquement, avec un bytecode déployé directement par le portefeuille, ce qui convient mieux aux chaînes récentes.

### Q : Combien cela coûte-t-il ?

La zone FEE de la page indique le coût du déploiement ; la référence est le montant affiché une fois le portefeuille connecté. Le gas on-chain est perçu par le réseau et facturé en plus.

### Q : Peut-on encore changer le nom ou l’offre totale après le déploiement ?

Non. Nom, symbole, décimales et offre totale sont définitifs une fois inscrits dans le contrat : vérifiez-les avant de valider.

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
