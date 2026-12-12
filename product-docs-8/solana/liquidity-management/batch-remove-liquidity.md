---
description: "Retirer par lots les positions de LP PumpSwap du portefeuille ; frais de service de 0.001 SOL par position sélectionnée."
---

# Solana : retirer de la liquidité par lots

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/batchRemove)** <!-- tool-cta -->

L’outil de **retrait de liquidité par lots** de GTokenTool scanne les positions de LP **PumpSwap** du portefeuille actuel et permet de les retirer en une fois par sélection multiple. Les portions verrouillées ne sont pas incluses dans le retrait par lots : il faut attendre l’échéance et passer par la gestion des locks.

Les frais de service de la plateforme sont de **0.001 SOL par position sélectionnée** (récapitulatif de la page : `Frais de service 0.001 SOL × N`). Les frais de réseau s’y ajoutent.

## Prérequis

1. Un portefeuille détenant des LP PumpSwap ([Guide d'installation de Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), sur **Solana Mainnet**.
2. Prévoir `0.001 SOL × nombre de positions` + les frais de réseau.
3. Pour retirer une seule position d’un pool autre que PumpSwap, utilisez [Retirer de la liquidité](remove-liquidity.md).

## Étapes

### 1. Ouvrir la page de retrait par lots et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="Retrait de liquidité par lots à l'état vide"><figcaption><p>Retrait de liquidité par lots (0 position / frais de service 0.001 SOL × 0)</p></figcaption></figure>

### 2. Consulter l’aperçu et la liste des positions

Une fois connecté, la page liste les positions PumpSwap dont le solde de LP est supérieur à 0 et les distingue en : retirables / partiellement verrouillées / entièrement verrouillées. Les LP verrouillés ne sont pas inclus dans le retrait par lots.

### 3. Cocher les positions à retirer

Chaque position se coche indépendamment. La page par lots retire **la totalité** des LP des positions sélectionnées, sans possibilité de retrait partiel ; pour un retrait partiel, utilisez la page de retrait par pool.

### 4. Vérifier le récapitulatif et signer

Après avoir vérifié « Sélectionné » et « Frais de service 0.001 SOL × N », lancez l’opération et confirmez dans le portefeuille. Chaque pool constitue généralement une transaction distincte : le portefeuille peut demander plusieurs signatures à la suite.

## Résultats et points importants

* Les SOL et tokens retirés reviennent dans le portefeuille actuel.
* Les LP verrouillés doivent être récupérés ou traités dans la [gestion des locks](https://sol.gtokentool.com/zh-CN/locks/managementLock) après l’échéance.

## Questions fréquentes

### Q : Peut-on ne sélectionner qu’une partie des positions ?

**R :** Oui, cochez-les dans la liste.

### Q : Pourquoi plusieurs transactions ?

**R :** Chaque pool est envoyé on-chain séparément ; la page les envoie une par une.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion présent sur cette plateforme. Les prix des actifs virtuels sont très volatils et le trading d’actifs virtuels comporte un risque élevé. **Investissez avec prudence.**
