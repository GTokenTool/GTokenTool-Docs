---
description: "Brûler les LP ou NFT de position des pools Raydium / PumpSwap / Meteora et renoncer définitivement au droit de retrait ; frais de service de 0.01 SOL."
---

# Solana : brûler la liquidité d’un pool

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/burnToken)** <!-- tool-cta -->

L’outil de **destruction de liquidité** de GTokenTool permet de brûler les LP ou NFT de position dans les pools pris en charge, ce qui supprime définitivement les droits sur la liquidité correspondante. Les réserves du pool restent en place pour le trading, mais la part brûlée ne peut plus être retirée.

Les frais de service de la plateforme sont de **0.01 SOL** (la page affiche `Frais 0.01 SOL`). Les frais de réseau Solana s’y ajoutent.

Types de pools pris en charge : **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) contenant les LP / positions à brûler.
2. Prévoir **0.01 SOL** de frais de service + les frais de réseau.
3. Connaître le **type de pool** et le **token de cotation** (SOL / USDT / USDC) utilisés lors de la création du pool.
4. Être certain de vouloir renoncer définitivement au retrait : l’opération est irréversible.

## Étapes

### 1. Ouvrir la page de destruction de liquidité et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

Vérifiez la langue chinoise et le réseau **Solana Mainnet**, puis cliquez sur « Connect ».

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Formulaire de destruction de liquidité à l'état vide"><figcaption><p>Brûler la liquidité (non connecté / frais 0.01 SOL)</p></figcaption></figure>

### 2. Renseigner le token et choisir le token de cotation et le type de pool

* Saisissez le **contrat du token** (vous pouvez aussi saisir l’adresse du LP ou du pool : la page les reconnaît automatiquement).
* Choisissez le token de cotation : **SOL / USDT / USDC**.
* Choisissez le type de pool : **V4 / CP / CL / PS / D2** (il doit correspondre à celui utilisé lors de la création du pool).

### 3. Vérifier le détail de la position

En cas de correspondance, la page affiche l’ID du pool, les informations du LP et votre solde. Si elle indique l’absence de position, vérifiez que le type et le token de cotation sont corrects.

### 4. Définir la quantité à brûler et confirmer

* AMM V4 / CPMM / PumpSwap : saisissez une quantité de LP inférieure ou égale au solde, ou utilisez les raccourcis **25 % / 50 % / 75 % / 100 %**.
* CLMM / DAMM V2 : la position est un NFT, elle se brûle **en totalité** ; aucun champ de quantité partielle n’est proposé.

Après avoir confirmé les frais de **0.01 SOL**, soumettez et signez dans le portefeuille.

{% hint style="danger" %}
La destruction est irréversible : une fois les LP détruits ou le NFT de position envoyé à une adresse de destruction, la liquidité correspondante ne peut plus être récupérée et ne génère plus de frais.
{% endhint %}

## Résultats et points importants

* Brûler n’est pas retirer : les réserves restent dans le pool et la courbe de prix du marché ne change pas ; ce sont vos droits sur le LP qui disparaissent.
* Si vous voulez simplement récupérer vos tokens, utilisez [Retirer de la liquidité](remove-liquidity.md) au lieu de brûler.

## Questions fréquentes

### Q : Quelle différence entre brûler et retirer ?

**R :** Le retrait reverse les SOL / tokens au portefeuille au prorata ; la destruction supprime les droits sur le LP sans rendre le principal — elle sert à prouver que la liquidité ne peut pas être retirée.

### Q : Peut-on brûler seulement une partie ?

**R :** Oui pour les pools de LP classiques ; CLMM / DAMM V2 ne se brûlent qu’en totalité.

### Q : Combien coûte l’opération ?

**R :** **0.01 SOL** de frais de service par opération + les frais de réseau.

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
