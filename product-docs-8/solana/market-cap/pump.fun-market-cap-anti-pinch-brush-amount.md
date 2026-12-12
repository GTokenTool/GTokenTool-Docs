---
description: "Présentation du mode « volume anti-MEV » de la page de gestion de la capitalisation, notamment le token comme frais et le flash loan."
---

# Bot de volume anti-MEV

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/jupMarket)** <!-- tool-cta -->

Le « volume anti-MEV » est un mode d’exécution de la page « Gestion de la capitalisation », et non une adresse distincte. Le choix de la paire, l’import des portefeuilles, le réglage de l’intervalle d’exécution et la consultation du journal suivent les mêmes étapes que dans [Bot de gestion de la capitalisation](jup-volume-bot.md). Cet article ne détaille que les champs supplémentaires propres à ce mode.

Vous pouvez partir de l’entrée Jup [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) ou de [l’entrée Raydium](raydium-volume-bot.md), puis sélectionner « volume anti-MEV » dans « Mode ».

## Démonstration vidéo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Prérequis

1. Un ordinateur ou un téléphone avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Avoir d’abord choisi le token cible, le token de base et le DEX, et importé les portefeuilles, en suivant [Bot de gestion de la capitalisation](jup-volume-bot.md).
3. Les portefeuilles importés doivent contenir du SOL pour payer les frais de service, les frais de réseau et les frais de priorité gas ; pour les achats, il faut aussi assez de token de base.
4. Les frais sont identiques aux autres modes de la gestion de la capitalisation : 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; s’y ajoutent les frais de réseau, les frais de priorité gas, les frais de la plateforme de trading et le slippage.
5. Pendant l’exécution, la page doit rester ouverte.

## Étapes

### 1. Ouvrir la gestion de la capitalisation et choisir token, DEX et portefeuilles

Ouvrez [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) (DEX par défaut : PumpFun AMM) ou passez par [l’entrée Raydium](raydium-volume-bot.md). Cliquez sur **Connect** en haut à droite et vérifiez que le réseau est **Solana Mainnet**. Les captures de cet article montrent l’état vide, portefeuille non connecté.

Choisissez le token cible et le token de base dans « Paire », sélectionnez le bon pool dans « Choix du DEX », puis cliquez sur « Importer un portefeuille » dans la « Liste des portefeuilles ». Les captures et les explications complètes de ces étapes figurent dans le tutoriel principal.

### 2. Sélectionner « volume anti-MEV » et vérifier les champs

Dans « Mode », sélectionnez « volume anti-MEV ». Les options de montant sont identiques au mode pump : « fixe » à 0.01 SOL par défaut, avec aussi « tout », « aléatoire » et « pourcentage aléatoire ». L’intervalle d’exécution (s) va de 0 à 1 par défaut, le slippage (%) est à 10 et le GAS est sur « par défaut » avec la valeur 500000.

La page indique que l’on peut baisser le GAS en mode « volume anti-MEV » ; si vous avez déjà été victime d’un sandwich, vous pouvez le remonter entre 2 et 3 millions. Ajustez selon la situation réelle plutôt que de conserver les valeurs par défaut.

Les paramètres avancés sont désactivés par défaut : multi-thread, multi-tokens simultanés, token comme frais, flash loan, nombre de cycles. « Token comme frais » et « flash loan » sont les options propres au volume anti-MEV par rapport au mode pump. L’aide des paramètres avancés indique : « Toutes les options facultatives sont regroupées ici, repliées par défaut ; n’y touchez pas si vous n’en avez pas besoin. »

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Mode volume anti-MEV : montant, paramètres d’exécution, token comme frais et flash loan"><figcaption><p>Sélectionnez « volume anti-MEV ». Les paramètres avancés affichent « token comme frais » et « flash loan », désactivés par défaut</p></figcaption></figure>

### 3. Cliquer sur « Démarrer » et garder la page ouverte

Dans le « Journal d’exécution », cliquez sur « Démarrer » et, pour terminer, sur « Arrêter ». Sans token sélectionné, « Prix actuel » peut afficher $ NaN. À droite s’affiche « Frais : 0.001 SOL ». Gardez la page ouverte pendant l’exécution. Cet article ne contient aucune capture de résultat.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Journal d’exécution : Démarrer, Arrêter, frais 0.001 SOL"><figcaption><p>Cliquez sur « Démarrer ». Frais : 0.001 SOL</p></figcaption></figure>

## Résultat et points importants

* Le « volume anti-MEV » est un mode de la même page, pas un outil séparé, et il n’a pas d’adresse propre.
* Ne réglez pas un slippage d’achat trop élevé et n’achetez pas trop vite. Même avec « token comme frais » ou « flash loan », le risque réel dépend du slippage et du montant par transaction.
* 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; s’y ajoutent les frais de réseau, les frais de priorité gas, les frais de la plateforme de trading et le slippage.
* Pendant l’exécution, la page doit rester ouverte. Chaque transaction est une vraie transaction on-chain.
* Le formulaire et l’aide de la page actuelle ne mentionnent ni Token2022, ni Ultra, ni GMGN, ni RPC, ni slippage intelligent. Cet article ne reprend pas non plus les conclusions absentes de la page actuelle, comme « les échanges se font surtout sur le marché interne de PUMP ».

## Questions fréquentes

### Q: Quelle différence entre « volume anti-MEV » et « volume » ?

**A:** Le mode « volume » passe des ordres selon une probabilité d’achat et de vente, avec une fourchette de montant d’achat, un pourcentage du montant de vente et un « seuil minimal de tokens à vendre () ». Le « volume anti-MEV » reprend les options de montant du mode pump et ajoute « token comme frais » et « flash loan ». Les deux modes se trouvent sur la même page « Gestion de la capitalisation ».

### Q: Faut-il passer par l’entrée Jup pour utiliser le volume anti-MEV ?

**A:** Non. L’entrée Raydium permet aussi de sélectionner « volume anti-MEV ». L’aide intégrée indiquait autrefois que ce mode n’apparaissait qu’avec les agrégateurs, mais les deux entrées actuelles le proposent.

### Q: Quels sont les frais ? Que se passe-t-il si je ferme la page ?

**A:** 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres, plus les frais de réseau, de priorité, de la plateforme de trading et le slippage. Si vous quittez la page, la tâche s’arrête et aucun serveur ne continue à passer des ordres.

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
