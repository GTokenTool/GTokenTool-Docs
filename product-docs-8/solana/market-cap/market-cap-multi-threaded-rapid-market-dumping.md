---
description: "Le mode « dump » de la page de gestion de la capitalisation, et le multi-thread dans ses paramètres avancés."
---

# Dump rapide multi-thread

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/jupMarket)** <!-- tool-cta -->

Le « dump » est un mode d’exécution de la page « Gestion de la capitalisation » ; le « multi-thread » est une option des « Paramètres avancés » de ce mode. Ce ne sont pas des outils séparés. Le choix de la paire, l’import des portefeuilles et la consultation du journal sont décrits dans [Bot de gestion de la capitalisation](jup-volume-bot.md). Vous pouvez aussi passer par [l’entrée Raydium](raydium-volume-bot.md) puis sélectionner « dump ».

## Prérequis

1. Un ordinateur ou un téléphone avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Avoir d’abord choisi le token cible, le token de base et le DEX, et importé les portefeuilles, en suivant le tutoriel principal. Le dump est une vente : les portefeuilles doivent contenir assez du token cible et le SOL nécessaire aux frais.
3. Les frais sont identiques aux autres modes de la gestion de la capitalisation : 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; s’y ajoutent les frais de réseau, les frais de priorité gas, les frais de la plateforme de trading et le slippage.
4. Pendant l’exécution, la page doit rester ouverte.
5. Le bouton « Tout vendre » de la « Liste des portefeuilles » est distinct : il vend le token cible détenu par les portefeuilles sélectionnés. Cet article traite du mode « dump » et n’exécute pas « Tout vendre ».

## Étapes

### 1. Ouvrir la gestion de la capitalisation et choisir token et portefeuilles

Ouvrez [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) ou passez par [l’entrée Raydium](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0). Cliquez sur **Connect** en haut à droite et vérifiez que le réseau est **Solana Mainnet**. Les captures de cet article montrent l’état vide, portefeuille non connecté.

Choisissez le token cible et le token de base dans « Paire », sélectionnez le bon pool dans « Choix du DEX », puis cliquez sur « Importer un portefeuille » dans la « Liste des portefeuilles ». Les étapes complètes sont dans [Bot de gestion de la capitalisation](jup-volume-bot.md).

### 2. Sélectionner « dump » et définir le montant

Dans « Mode », sélectionnez « dump ». Le montant par défaut est « fixe » à 1000, sans suffixe SOL sur la capture ; vous pouvez aussi choisir « tout », « aléatoire » ou « pourcentage aléatoire ». Saisissez la quantité que vous voulez vendre : ne considérez pas 1000 comme une quantité de vente par défaut valable pour tous les tokens.

Il n’y a ici ni champ « prix cible », ni RaydiumV2, ni RaydiumV3, ni un contrôle « type de pool » séparé.

L’intervalle d’exécution (s) va de 0 à 1 par défaut, le slippage (%) est à 10 et le GAS est sur « par défaut » avec la valeur 500000. Les paramètres avancés sont désactivés par défaut : multi-thread, multi-tokens simultanés, nombre de cycles. L’aide des paramètres avancés indique : « Toutes les options facultatives sont regroupées ici, repliées par défaut ; n’y touchez pas si vous n’en avez pas besoin. »

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Paramètres par défaut du mode dump, multi-thread désactivé"><figcaption><p>Sélectionnez « dump ». Le montant fixe par défaut est 1000 et le multi-thread est désactivé par défaut</p></figcaption></figure>

### 3. Activer « multi-thread » pour envoyer plusieurs transactions en parallèle

Une fois « multi-thread » activé, les paramètres avancés affichent « 1 option activée ». Apparaissent alors « multi-thread (plusieurs transactions simultanées) », avec 4 par défaut, et « intervalle d’exécution des tâches (s) », avec 3 à 4 par défaut. L’aide intégrée précise qu’avec le multi-thread, plusieurs workers prennent chacun des portefeuilles au hasard et exécutent à des intervalles aléatoires.

Si vous n’avez pas besoin d’envoyer plusieurs transactions en parallèle, laissez « multi-thread » désactivé.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Multi-thread activé en mode dump, 4 par défaut, intervalle de 3 à 4 secondes"><figcaption><p>Une fois « multi-thread » activé, 1 option est signalée, 4 transactions simultanées par défaut, avec un intervalle de 3 à 4 secondes</p></figcaption></figure>

### 4. Cliquer sur « Démarrer » et garder la page ouverte

Dans le « Journal d’exécution », cliquez sur « Démarrer » et, pour terminer, sur « Arrêter ». Sans token sélectionné, « Prix actuel » peut afficher $ NaN. À droite s’affiche « Frais : 0.001 SOL ». Gardez la page ouverte pendant l’exécution. Cet article ne contient aucune capture de résultat.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Journal d’exécution : Démarrer, Arrêter, frais 0.001 SOL"><figcaption><p>Cliquez sur « Démarrer ». Frais : 0.001 SOL</p></figcaption></figure>

## Résultat et points importants

* « dump » et « multi-thread » se trouvent sur la même page « Gestion de la capitalisation », ce ne sont pas des outils séparés.
* Le mode dump actuel n’a pas de champ « prix cible », ni de RaydiumV2, RaydiumV3 ou contrôle « type de pool » séparé.
* 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; s’y ajoutent les frais de réseau, les frais de priorité gas, les frais de la plateforme de trading et le slippage.
* Pendant l’exécution, la page doit rester ouverte. Une fois l’onglet fermé, aucun serveur ne continue à passer des ordres.
* Chaque transaction est réelle et on-chain. Vérifiez avant de démarrer la quantité à vendre, le slippage et les soldes des portefeuilles.

## Questions fréquentes

### Q: Quelle est l’unité du montant 1000 par défaut du mode dump ?

**A:** Sur la page actuelle, la valeur par défaut est « fixe » à 1000 et la capture ne montre pas de suffixe SOL sur ce champ. Saisissez vous-même la quantité à vendre et ne considérez pas 1000 comme une valeur par défaut valable pour tous les tokens. Vous pouvez aussi choisir « tout », « aléatoire » ou « pourcentage aléatoire ».

### Q: Quelle est la valeur par défaut du multi-thread ?

**A:** Une fois « multi-thread » activé, « multi-thread (plusieurs transactions simultanées) » est à 4 et « intervalle d’exécution des tâches (s) » à 3–4. Si vous n’avez pas besoin de transactions parallèles, laissez-le désactivé.

### Q: « Tout vendre » et « dump » sont-ils la même chose ?

**A:** Non. « Tout vendre » est un bouton de la « Liste des portefeuilles » qui vend le token cible détenu par les portefeuilles sélectionnés. « dump » est un mode d’exécution du bloc « Mode », avec un montant et un intervalle réglables, et un multi-thread optionnel.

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
