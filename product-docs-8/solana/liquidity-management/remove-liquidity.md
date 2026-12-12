---
description: "Retirer de la liquidité des pools directs Raydium / PumpSwap / Meteora, frais de service de 0.005 SOL par opération."
---

# Solana : retirer de la liquidité

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/remove)** <!-- tool-cta -->

L’outil de **retrait de liquidité** de GTokenTool recherche vos positions directs à partir du « contrat du token + token de cotation + type de pool » et, après signature, reverse les SOL et tokens correspondants dans votre portefeuille.

Les frais de service de la plateforme sont de **0.005 SOL / opération** (la page affiche `Frais 0.005 SOL`). Les frais de réseau s’y ajoutent.

Pris en charge : **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Prérequis

1. Un portefeuille Solana détenant la position ([Guide d'installation de Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), sur le réseau **Solana Mainnet**.
2. Prévoir **0.005 SOL** + les frais de réseau.
3. Le type de pool et le token de cotation (SOL / USDT / USDC) utilisés lors de la création du pool.

## Étapes

### 1. Ouvrir la page de retrait de liquidité et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Formulaire de retrait de liquidité à l'état vide"><figcaption><p>Retirer de la liquidité sur Solana (non connecté / frais 0.005 SOL)</p></figcaption></figure>

### 2. Renseigner le token, le token de cotation et le type de pool

Choisissez le même **V4 / CP / CL / PS / D2** que lors de la création du pool, puis saisissez le contrat du token et le token de cotation. L’outil ne reconnaît que les pools directs du même type.

### 3. Consulter la position et définir la quantité à retirer

Une fois l’ID du pool, le total des LP et votre solde de LP affichés :

* AMM / CPMM / PumpSwap : retirez selon la **quantité de LP**, avec les raccourcis 25/50/75/100 %.
* CLMM / DAMM V2 : retirez selon un pourcentage de **0 à 100 %** ; à 100 %, le NFT de position est fermé.

### 4. Signer et confirmer

Après avoir confirmé les frais de **0.005 SOL**, signez. Les actifs retirés reviennent dans le portefeuille actuellement connecté. La page ne fournit pas d’estimation précise du montant reçu : le règlement on-chain fait foi.

## Résultats et points importants

* Position introuvable : le plus souvent, le token de cotation ou le type de pool est incorrect, ou la position se trouve sur un autre DEX.
* Pour renoncer définitivement au retrait, utilisez plutôt [Brûler la liquidité](burn-liquidity.md).
* Pour plusieurs positions PumpSwap, utilisez le [retrait par lots](batch-remove-liquidity.md).

## Questions fréquentes

### Q : Peut-on voir le montant récupéré avant de retirer ?

**R :** La page affiche les informations du pool et du LP ; le montant réel est calculé au prorata du pool au moment de l’exécution.

### Q : Que faut-il payer en plus des 0.005 SOL ?

**R :** Les frais de réseau et de priorité Solana, réglés par le portefeuille connecté.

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
