---
description: "L’entrée Raydium mène au même outil de gestion de la capitalisation, avec Raydium AMM comme DEX par défaut."
---

# Bot de gestion de la capitalisation Raydium

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/jupMarket?dex=0)** <!-- tool-cta -->

L’entrée Raydium ouvre le même outil de « gestion de la capitalisation » ; seule la navigation de gauche est Raydium, la colonne de droite affiche « ce module · espace Raydium » et le DEX par défaut est Raydium AMM. Le titre de la page reste « Gestion de la capitalisation » et les quatre modes, la liste des portefeuilles et le journal d’exécution sont identiques à l’entrée Jup. Pour la description complète des paires, des modes et des frais, voir [Bot de gestion de la capitalisation](jup-volume-bot.md).



## Démonstration vidéo

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Prérequis

1. Un ordinateur ou un téléphone avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L’adresse du token cible et le portefeuille qui exécutera les transactions.
3. Les portefeuilles importés doivent contenir du SOL pour payer les frais de service, les frais de réseau et les frais de priorité gas ; pour les achats, il faut aussi assez de token de base.
4. Les frais sont identiques à l’entrée Jup : 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; s’y ajoutent les frais de réseau, les frais de priorité gas, les frais de la plateforme de trading et le slippage.
5. Pendant l’exécution, la page doit rester ouverte.

## Étapes

### 1. Entrer dans la gestion de la capitalisation par l’entrée Raydium

Ouvrez l’entrée Raydium : [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

Vérifiez que la navigation de gauche est Raydium, que la colonne de droite affiche « ce module · espace Raydium » et que « Choix du DEX » est sur Raydium AMM. Cliquez sur **Connect** en haut à droite, puis vérifiez que le réseau est **Solana Mainnet** et la langue, le chinois. Les captures de cet article montrent l’état vide, portefeuille non connecté.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Entrée Raydium de la gestion de la capitalisation, DEX par défaut Raydium AMM"><figcaption><p>Le titre de la page de l’entrée Raydium reste Gestion de la capitalisation, avec Raydium AMM comme DEX par défaut</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Paire de tokens, Choix du DEX sur Raydium AMM"><figcaption><p>La zone de paire est identique à l’entrée Jup, seul le DEX par défaut change : Raydium AMM</p></figcaption></figure>

La page ne propose ni RaydiumV2, ni RaydiumV3, ni un contrôle « type de pool » séparé. Pour changer de pool dans la famille Raydium, sélectionnez Raydium AMM, Raydium CPMM ou Raydium CLMM dans « Choix du DEX ». La liste complète des 11 entrées, ainsi que l’incohérence entre « Raydium Auto » de l’aide intégrée et le menu déroulant, sont décrites dans [Bot de gestion de la capitalisation](jup-volume-bot.md).

### 2. Choisir la paire, importer les portefeuilles et définir le mode

Comme dans le tutoriel principal : choisissez le token cible et le token de base dans « Paire », cliquez sur « Importer un portefeuille » dans la « Liste des portefeuilles », puis choisissez le pump, le dump, le volume ou le volume anti-MEV. L’avertissement « À lire avant usage » s’applique aussi : évitez un slippage trop élevé et des achats trop rapides ; s’il existe plusieurs pools, sélectionnez le DEX correspondant.

### 3. Cliquer sur « Démarrer » et garder la page ouverte

Dans le « Journal d’exécution », les boutons sont également « Démarrer », « Arrêter », « Vider le journal » et « Vérifier le pool de liquidité » ; à droite s’affiche « Frais : 0.001 SOL ». Après avoir cliqué sur « Démarrer », gardez la page ouverte et cliquez sur « Arrêter » pour terminer. Cet article ne contient aucune capture de résultat, et nous n’avons cliqué ni sur « Vérifier le pool de liquidité », ni sur « Tout vendre ».

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Journal d’exécution : Démarrer, Arrêter, frais 0.001 SOL"><figcaption><p>Le journal d’exécution de l’entrée Raydium est identique à celui de l’entrée Jup, avec 0.001 SOL de frais</p></figcaption></figure>

## Résultat et points importants

* Il s’agit de l’entrée Raydium du même outil de « gestion de la capitalisation », pas d’un autre produit. Le DEX par défaut est Raydium AMM, pas PumpFun AMM.
* La page ne propose ni RaydiumV2, ni RaydiumV3, ni un contrôle « type de pool » séparé.
* 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; s’y ajoutent les frais de réseau, les frais de priorité gas, les frais de la plateforme de trading et le slippage.
* Pendant l’exécution, la page doit rester ouverte. Chaque transaction est une vraie transaction on-chain.

## Questions fréquentes

### Q: Où mène désormais l’ancienne adresse marketManagement ?

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` redirige vers l’entrée Jup `https://sol.gtokentool.com/zh-CN/market/jupMarket`. Pour passer par l’entrée Raydium avec Raydium AMM sélectionné par défaut, utilisez `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`.

### Q: Peut-on encore choisir Raydium V2 ou V3 ?

**A:** La page actuelle ne propose ni RaydiumV2, ni RaydiumV3, ni un contrôle « type de pool » séparé. Choisissez directement Raydium AMM, Raydium CPMM ou Raydium CLMM dans « Choix du DEX ».

### Q: Les frais et les modes sont-ils identiques au tutoriel Jup ?

**A:** Oui. Les quatre modes, la liste des portefeuilles, le journal d’exécution et les frais se trouvent sur la même page. Les étapes complètes sont dans [Bot de gestion de la capitalisation](jup-volume-bot.md).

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
