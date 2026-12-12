---
description: "Aide pour créer et retirer de la liquidité sur l’interface officielle Raydium legacy (V2 / AMM) ; préférez CreatePool de GTokenTool."
---

# Raydium V2 : ajouter / retirer de la liquidité

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/Token/management)** <!-- tool-cta -->

Cette page décrit le déroulé général de l’ajout et du retrait de liquidité sur **l’interface officielle Raydium legacy** (souvent appelée V2 / AMM standard, qui repose sur un marché OpenBook). Si vous utilisez surtout GTokenTool, passez plutôt par la page de création de pool de la plateforme : les frais et les étapes de la version actuelle font foi.

## Prérequis

1. Un portefeuille Solana de type Phantom, sur le réseau mainnet.
2. Le token cible doit généralement avoir **renoncé à l’autorité de gel** (sinon la création de pool officielle peut renvoyer `freeze authority enabled`). L’opération se fait dans [Gestion des tokens](https://sol.gtokentool.com/zh-CN/Token/management).
3. Si vous passez par l’ancien parcours officiel V2, il faut en général disposer d’un **OpenBook Market ID**. Sur GTokenTool, privilégiez [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) avec **AMM V4** (le parcours crée le marché automatiquement, sans avoir à maintenir une page « créer / rechercher un Market ID »).
4. Prévoyez les frais de création de pool officiels, le rent du marché et les frais de réseau (les montants varient selon la configuration Raydium/OpenBook ; les pages concernées font foi).

## Étapes

### Solution recommandée : création de pool tout-en-un avec GTokenTool

Ouvrez [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), choisissez **AMM V4** (ou CPMM, etc.) et suivez le tutoriel correspondant dans [Gestion de la liquidité](../liquidity-management/). Les frais de service de la plateforme sont de **0.08 SOL par pool**.

### Ajout de liquidité sur l’interface officielle V2 (complément)

1. Une fois le Market ID en main, ouvrez la page de liquidité de Raydium (le domaine et les entrées officiels peuvent évoluer : fiez-vous à la navigation actuelle de [raydium.io](https://raydium.io) ; les anciens documents mentionnent souvent `v2.raydium.io/pools`). Si vous n’avez pas conservé le Market ID, vous pouvez aussi rechercher le hash de création dans un explorateur Solana et le retrouver dans le détail de la transaction :

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Connectez le portefeuille → créez le pool → saisissez l’OpenBook Market ID.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Définissez les quantités des deux côtés et l’heure de lancement → confirmez l’initialisation. Il faut généralement approuver **plusieurs** transactions dans le portefeuille ; une signature manquée fait échouer l’opération.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. Conservez l’ID AMM / du pool. Si l’heure de lancement n’est pas atteinte, la position peut rester invisible dans l’interface.

### Retrait de liquidité sur l’interface officielle

1. Dans « Liquidité / Portfolio » de Raydium, retrouvez votre position.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Choisissez le retrait, saisissez la quantité ou le pourcentage de LP (MAX pour tout) → confirmez dans le portefeuille.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

Vous pouvez aussi utiliser [Retirer la liquidité](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) de GTokenTool (frais de service **0.005 SOL**).

## Résultat et points importants

* Les ralentissements ponctuels de l’interface officielle sont fréquents ; en cas de non-réponse prolongée, actualisez la page, changez de nœud ou passez à GTokenTool.
* Sur Solana, le « verrouillage de pool » se fait généralement en [brûlant les LP](../liquidity-management/burn-liquidity.md) ou en [créant un verrou](../lock/create-lock.md), et non via une plateforme de verrouillage centralisée.

## Questions fréquentes

### Q: Le message « base token freeze authority enabled » apparaît ?

**A:** Renoncez d’abord à l’autorité de gel, puis créez le pool.

### Q: Le message « base lot size is zero » apparaît ?

**A:** Le solde du côté quote est insuffisant ou la quantité est trop faible : augmentez la quantité de tokens quote.

## Rejoindre GTokenTool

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
