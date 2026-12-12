---
description: "Tutoriel pour créer et retirer de la liquidité DLMM / DAMM sur l’interface officielle Meteora ou avec GTokenTool."
---

# Meteora Swap : ajouter / retirer un pool

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/liquidityManagement/CreatePool)** <!-- tool-cta -->

Meteora fournit une infrastructure de liquidité sur Solana (pools dynamiques, DLMM, etc.). Une fois le pool créé, le token peut être routé par des agrégateurs comme Jupiter (l’affichage dépend des règles de Jupiter et de la qualité du pool).

## Prérequis

1. Un portefeuille Solana, avec assez du token cible et du token de cotation (SOL/USDC, etc.).
2. Pour être plus facilement référencé par les agrégateurs, il faut satisfaire leurs exigences de volume de liquidité (voir la documentation Jupiter).
3. Vous pouvez aussi passer directement par CreatePool de GTokenTool et choisir **DLMM** ou **DAMM V2**.

## Étapes

### Recommandé : GTokenTool

Ouvrez [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), choisissez **DLMM** ou **DAMM V2** et remplissez le formulaire en suivant le tutoriel correspondant. Frais de plateforme : **0.08 SOL par pool**.

### Interface officielle (complément)

1. Ouvrez l’application Meteora : [https://app.meteora.ag](https://app.meteora.ag) (les entrées par type de pool suivent la navigation du site officiel). Repérez « Create Pool » (création de pool) :

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Choisissez « Create Pool » et sélectionnez le type de pool adapté au projet (pool volatile / pool stable, etc. ; certaines options meme peuvent verrouiller la liquidité définitivement, lisez bien les explications).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Choisissez le Base (votre token) et le Quote (SOL/USDC, etc.), puis saisissez les quantités initiales pour déterminer le prix.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. Après confirmation dans le portefeuille, vous arrivez sur la page du pool, où Deposit / Withdraw / Swap permettent de le gérer.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### Retrait de liquidité

Sur la page du pool officiel, choisissez **Withdraw**, ou utilisez [Retirer la liquidité](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) de GTokenTool (pour DAMM V2, etc., veillez à choisir le bon type de pool).

## Questions fréquentes

### Q: Faut-il vraiment 500 dollars de liquidité ?

**A:** C’était l’ordre de grandeur indicatif des anciens documents pour être « plus facilement repris par Jupiter », pas une condition on-chain obligatoire pour créer le pool ; référez-vous aux exigences actuelles de Jupiter en matière de listing et de routage.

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
