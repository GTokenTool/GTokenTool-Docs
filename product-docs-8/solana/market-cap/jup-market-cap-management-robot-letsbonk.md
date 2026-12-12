---
description: "Choisir Bonk dans le sélecteur de DEX de la gestion de la capitalisation. Il n’existe pas d’interface Letsbonk dédiée."
hidden: true
---

# Bot de volume Jup pour les tokens Letsbonk

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/jupMarket)** <!-- tool-cta -->

Si le token que vous voulez trader se négocie sur Bonk, vous utilisez toujours la même page « Gestion de la capitalisation ». Sélectionnez « Bonk » dans « Choix du DEX ». Le menu actuel ne contient ni Letsbonk ni LetsBonk, et il n’existe pas d’interface Letsbonk dédiée.

Les étapes complètes (choix de la paire, import des portefeuilles, quatre modes, frais et journal d’exécution) sont dans [Bot de gestion de la capitalisation](jup-volume-bot.md). Cet article explique seulement comment sélectionner Bonk.

## Démonstration vidéo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Prérequis

1. Un ordinateur ou un téléphone avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L’adresse du token cible et le portefeuille qui exécutera les transactions. Vérifiez que le pool de ce token se trouve bien sur Bonk.
3. Les frais sont identiques aux autres options de la gestion de la capitalisation : 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; s’y ajoutent les frais de réseau, les frais de priorité gas, les frais de la plateforme de trading et le slippage.
4. Pendant l’exécution, la page doit rester ouverte.

## Étapes

### 1. Ouvrir la page de gestion de la capitalisation

Ouvrez [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket). La navigation de gauche est « Capitalisation » et le DEX par défaut est PumpFun AMM. Vous pouvez aussi passer par [l’entrée Raydium](raydium-volume-bot.md). Cliquez sur **Connect** en haut à droite et vérifiez que le réseau est **Solana Mainnet**. Les captures de cet article montrent l’état vide, portefeuille non connecté.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Page de gestion de la capitalisation, DEX par défaut PumpFun AMM"><figcaption><p>Ouvrez la page de gestion de la capitalisation. Ce n’est pas une interface Letsbonk dédiée</p></figcaption></figure>

### 2. Sélectionner « Bonk » dans « Choix du DEX »

Dans « Paire », ouvrez « Choix du DEX ». Le menu compte 11 entrées, dont « Bonk », mais ni Letsbonk ni LetsBonk. La liste complète est : Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

Après avoir sélectionné « Bonk », choisissez le token cible et le token de base, cliquez sur « Importer un portefeuille » dans la « Liste des portefeuilles », puis réglez le mode pump, dump, volume ou volume anti-MEV. Ces étapes sont identiques au tutoriel principal et ne sont pas répétées ici.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Bonk visible dans le menu Choix du DEX"><figcaption><p>Sélectionnez « Bonk » dans le choix du DEX. Le menu ne contient pas le nom Letsbonk</p></figcaption></figure>

### 3. Démarrer selon le parcours habituel de la gestion de la capitalisation

Après avoir vérifié les paramètres, cliquez sur « Démarrer » dans le « Journal d’exécution » et gardez la page ouverte. Pour un exemple en mode pump, voir [Bot de gestion de la capitalisation](jup-volume-bot.md) ; pour le volume anti-MEV, voir [Bot de volume anti-MEV](pump.fun-market-cap-anti-pinch-brush-amount.md) ; pour le dump et le multi-thread, voir [Dump rapide multi-thread](market-cap-multi-threaded-rapid-market-dumping.md).

## Résultat et points importants

* Bonk n’est qu’une option du « Choix du DEX » sur la même page : ce n’est ni un produit Letsbonk séparé, ni une autre interface.
* 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; s’y ajoutent les frais de réseau, les frais de priorité gas, les frais de la plateforme de trading et le slippage.
* Si le token a plusieurs pools, choisissez le DEX correspondant. Un mauvais choix de plateforme peut faire échouer la transaction ou provoquer des pertes.
* Pendant l’exécution, la page doit rester ouverte. Chaque transaction est une vraie transaction on-chain.

## Questions fréquentes

### Q: Existe-t-il encore un DEX nommé Letsbonk ?

**A:** Dans le menu « Choix du DEX », le nom affiché est « Bonk » ; il n’y a ni Letsbonk ni LetsBonk. Sélectionnez selon les libellés du menu.

### Q: Les modes et les frais changent-ils après avoir choisi Bonk ?

**A:** Il n’y a pas de jeu de paramètres spécifique. Les quatre modes, la liste des portefeuilles, le journal d’exécution et les frais sont identiques aux autres options de DEX, voir [Bot de gestion de la capitalisation](jup-volume-bot.md).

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
