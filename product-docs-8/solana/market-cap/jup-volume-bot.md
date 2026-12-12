---
description: "Choisissez la paire et le DEX sur la page de gestion de la capitalisation, importez des portefeuilles et exécutez des transactions par lots en mode pump, dump, volume ou volume anti-MEV."
---

# Bot de gestion de la capitalisation

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/jupMarket)** <!-- tool-cta -->

La gestion de la capitalisation permet de prédéfinir et d’exécuter automatiquement des ordres groupés sur le DEX choisi. Le tutoriel volume anti-MEV, celui du dump multi-thread et l’entrée Raydium ouvrent tous la même page « Gestion de la capitalisation » ; seuls le DEX par défaut ou le mode détaillé changent.

Cet article part de l’entrée « Capitalisation », où le DEX par défaut est PumpFun AMM, et détaille le mode pump de bout en bout. Les modes volume anti-MEV, dump et multi-thread, ainsi que l’entrée Raydium, sont présentés dans les liens en fin de page.

## Démonstration vidéo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Prérequis

1. Un ordinateur ou un téléphone avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L’adresse du token cible. À l’ouverture de la page, le token de base (token de valeur) est le SOL par défaut.
3. Les portefeuilles qui exécuteront les transactions, ajoutés via « Importer un portefeuille » dans la « Liste des portefeuilles ». Ne transmettez votre clé privée à personne et ne l’exposez jamais dans une conversation ou une capture d’écran.
4. Les portefeuilles importés doivent contenir du SOL pour payer les frais de service, les frais de réseau et les frais de priorité gas ; pour les achats, il faut aussi assez de token de base.
5. Frais : 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; chaque transaction paie en plus les frais de réseau Solana, les frais de priorité gas, les frais de la plateforme de trading et le slippage. Le portefeuille connecté sert à vérifier l’abonnement et à afficher les soldes ; les transactions sont signées par les portefeuilles importés.
6. Pendant l’exécution, la page doit rester ouverte. Une fois l’onglet fermé, aucun serveur ne continue à passer des ordres.

## Étapes

### 1. Ouvrir la page de gestion de la capitalisation et vérifier le réseau

Ouvrez la page de gestion de la capitalisation : [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

La navigation de gauche est « Capitalisation » et la colonne de droite affiche « ce module · gestion de la capitalisation ». Le titre de la page est « Gestion de la capitalisation » et le DEX par défaut est PumpFun AMM. L’ancienne adresse `https://sol.gtokentool.com/zh-CN/market/marketManagement` redirige vers cette page.

Cliquez sur **Connect** en haut à droite pour connecter le portefeuille, puis vérifiez que le réseau est **Solana Mainnet** et la langue, le chinois. Les captures de cet article montrent l’état vide, portefeuille non connecté.

En haut de la page se trouvent deux onglets, « Gestion de la capitalisation » et « Historique d’exécution », ainsi que « Plein écran ». En dessous : « Rapports de données » (avec la mention « les données actuelles sont actualisées automatiquement toutes les 40 secondes ») et « Vérifier le solde ».

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Page de gestion de la capitalisation, Capitalisation à gauche, DEX par défaut PumpFun AMM"><figcaption><p>Entrez dans la gestion de la capitalisation par l’entrée « Capitalisation », connectez le portefeuille et vérifiez le réseau Solana Mainnet</p></figcaption></figure>

### 2. Choisir la paire et le DEX

Dans « Paire » (01), cliquez sur « Choisir le token cible » pour renseigner le token cible. Le « Token de base (token de valeur) » est le SOL par défaut (l’adresse affichée sur la capture est So11...1112). Un clic ouvre la fenêtre « Choisir le token de base », avec la liste suivante : SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Paire : choix du token cible, token de base SOL, DEX PumpFun AMM"><figcaption><p>Choisissez le token cible et le token de base. L’entrée « Capitalisation » utilise PumpFun AMM par défaut</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Fenêtre Choisir le token de base"><figcaption><p>Choix du token de base : SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

Dans l’entrée « Capitalisation », « Choix du DEX » est sur PumpFun AMM par défaut. Le menu déroulant compte 11 entrées, dans cet ordre : Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe. Le menu ne contient ni Letsbonk ni LetsBonk, ni aucune option nommée Raydium Auto, RaydiumV2 ou RaydiumV3, et la page n’offre pas de contrôle « type de pool » séparé.

L’aide intégrée indique que Raydium Auto choisit automatiquement entre AMM v4 / CPMM / CLMM ; c’est ce que dit le texte, mais le menu déroulant ne propose pas d’entrée « Raydium Auto ». La FAQ précise que, lorsqu’on traite plusieurs tokens en une exécution, ils doivent tous utiliser le même type de pool.

Sous la paire, l’avertissement « À lire avant usage » rappelle qu’il ne faut pas régler un slippage d’achat trop élevé ni acheter trop vite, sous peine d’être attaqué par un bot sandwich ; s’il existe plusieurs pools, choisissez le DEX correspondant. La plateforme décline toute responsabilité pour les pertes dues à un mauvais réglage ou à un mauvais choix de pool. La page fait foi.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Première partie du menu Choix du DEX"><figcaption><p>Première partie du choix du DEX : Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="Seconde partie du menu Choix du DEX"><figcaption><p>Seconde partie du choix du DEX : PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Importer les portefeuilles

Dans la « Liste des portefeuilles » (06), les boutons sont « Importer un portefeuille », « Actualiser les portefeuilles », « Tout supprimer », « Tout vendre », ainsi que « Transférer » et « Collecter ». Les colonnes du tableau sont : #, adresse, solde SOL, actions, achat, vente. L’état vide indique : aucun portefeuille importé, cliquez sur « Importer un portefeuille » pour en ajouter. En bas s’affichent le nombre de portefeuilles importés et le nombre de portefeuilles cochés.

« Tout vendre » sert à vendre le token cible détenu par les portefeuilles sélectionnés. Cet article décrit uniquement l’usage du bouton, sans exécuter « Tout vendre ». Cliquez sur « Actualiser les portefeuilles » avant chaque utilisation pour voir les soldes à jour. Ne collez jamais de clé privée dans un tutoriel ou une conversation.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Liste des portefeuilles, état vide"><figcaption><p>Cliquez sur « Importer un portefeuille » pour en ajouter. La liste reste vide tant que rien n’est importé</p></figcaption></figure>

### 4. Passer en revue les quatre modes, puis régler les paramètres en mode pump

Le bloc « Mode » (02) propose quatre options : pump, dump, volume et volume anti-MEV. L’entrée Raydium utilise les mêmes quatre modes.

* **Pump :** le montant par défaut est « fixe » à 0.01 SOL ; vous pouvez aussi choisir « tout », « aléatoire » ou « pourcentage aléatoire ». L’intervalle d’exécution (s) va de 0 à 1 par défaut, le slippage (%) est à 10 et le GAS est sur « par défaut » avec la valeur 500000 (pas « rapide »). Les paramètres avancés sont désactivés par défaut : multi-thread, multi-tokens simultanés, plafond d’achat maximum, nombre de cycles, achat-vente immédiat. Il n’y a pas de champ « prix cible ».
* **Dump :** le montant par défaut est « fixe » à 1000 (la capture n’affiche pas de suffixe SOL). Intervalle d’exécution, slippage et GAS sont identiques au mode pump. Les paramètres avancés sont désactivés par défaut : multi-thread, multi-tokens simultanés, nombre de cycles. Les étapes détaillées sont dans [Dump rapide multi-thread](market-cap-multi-threaded-rapid-market-dumping.md).
* **Volume :** probabilité d’achat (%) à 50 par défaut, probabilité de vente (%) à 50, montant d’achat (SOL) de 0.01 à 0.02, pourcentage du montant de vente (%) de 40 à 60, seuil minimal de tokens à vendre () à 1. Les paramètres d’exécution sont les mêmes que ci-dessus. Les paramètres avancés sont désactivés par défaut : multi-thread, multi-tokens simultanés, nombre de cycles.
* **Volume anti-MEV :** les options de montant sont identiques au mode pump, avec « fixe » à 0.01 SOL par défaut. Les paramètres avancés sont désactivés par défaut : multi-thread, multi-tokens simultanés, token comme frais, flash loan, nombre de cycles. Voir [Bot de volume anti-MEV](pump.fun-market-cap-anti-pinch-brush-amount.md).

L’aide des paramètres avancés indique : « Toutes les options facultatives sont regroupées ici, repliées par défaut ; n’y touchez pas si vous n’en avez pas besoin. »

Cet article détaille le mode pump : vérifiez que le mode est bien « pump », contrôlez le montant, l’intervalle d’exécution, le slippage et le GAS, puis ouvrez les paramètres avancés si nécessaire.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Mode pump : montant par défaut, paramètres d’exécution et paramètres avancés"><figcaption><p>Exemple en mode pump : 0.01 SOL fixe par défaut, intervalle d’exécution de 0 à 1 seconde, slippage 10 %, GAS 500000 par défaut</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Paramètres par défaut du mode dump"><figcaption><p>Aperçu du mode dump. Les étapes complètes sont dans le guide du dump rapide multi-thread</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="Paramètres par défaut du mode volume"><figcaption><p>Aperçu du mode volume : probabilités d’achat et de vente, fourchette de montant d’achat, pourcentage du montant de vente</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Paramètres par défaut du mode volume anti-MEV"><figcaption><p>Aperçu du mode volume anti-MEV. Les étapes complètes sont dans le guide du bot de volume anti-MEV</p></figcaption></figure>

### 5. Cliquer sur « Démarrer » et consulter le journal d’exécution

Dans le « Journal d’exécution » (07), les boutons sont « Démarrer » et « Arrêter ». Sans token sélectionné, « Prix actuel » peut afficher $ NaN. Vous pouvez aussi utiliser « Vider le journal » et « Vérifier le pool de liquidité » (cet article ne décrit que le nom du bouton, sans cliquer sur « Vérifier le pool de liquidité »). À droite s’affiche « Frais : 0.001 SOL ».

Après avoir cliqué sur « Démarrer », gardez la page ouverte et cliquez sur « Arrêter » pour terminer. Les résultats s’affichent dans le journal. Cet article ne contient aucune capture de résultat.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Journal d’exécution : Démarrer, Arrêter, frais 0.001 SOL"><figcaption><p>Cliquez sur « Démarrer ». Frais : 0.001 SOL. Sans token sélectionné, le prix actuel peut afficher $ NaN</p></figcaption></figure>

## Résultat et points importants

* L’entrée « Capitalisation », l’entrée Raydium et les guides volume anti-MEV et dump utilisent la même page « Gestion de la capitalisation ».
* 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres ; s’y ajoutent les frais de réseau, les frais de priorité gas, les frais de la plateforme de trading et le slippage.
* Ne réglez pas un slippage d’achat trop élevé et n’achetez pas trop vite, sous peine d’être attaqué par un bot sandwich. Si le token a plusieurs pools, choisissez le DEX correspondant.
* Pendant l’exécution, la page doit rester ouverte. Une fois l’onglet fermé, aucun serveur ne continue à passer des ordres.
* Chaque transaction part réellement de vos portefeuilles importés et laisse une trace publique on-chain.
* Le formulaire et l’aide de la page actuelle ne mentionnent ni Token2022, ni Ultra, ni GMGN, ni RPC, ni slippage intelligent ; cet article n’en reprend donc pas les formulations des anciens tutoriels.

## Questions fréquentes

### Q: Faut-il connecter un portefeuille ? Importer seulement la clé privée suffit-il ?

**A:** Le portefeuille connecté sert à vérifier l’abonnement et à afficher les soldes ; les transactions sont signées par les portefeuilles importés. Ces derniers doivent contenir du SOL pour les frais de réseau et de priorité, et le token de base pour les achats. Ne transmettez votre clé privée à personne.

### Q: Combien coûte un cycle ?

**A:** 0.001 SOL de frais de service par transaction de portefeuille, 0.0001 SOL pour les membres, plus les frais de réseau, de priorité, de la plateforme de trading et le slippage. La ligne « Frais : 0.001 SOL » et l’aide « Coûts et soumission » de la page font foi.

### Q: Pourquoi le menu déroulant n’a-t-il pas de Raydium Auto ?

**A:** L’aide intégrée indique que Raydium Auto sélectionne automatiquement entre AMM v4 / CPMM / CLMM, mais « Choix du DEX » ne propose pas d’entrée « Raydium Auto ». Sélectionnez selon les libellés du menu, par exemple Raydium AMM, Raydium CPMM ou Raydium CLMM.

### Q: Que se passe-t-il si j’actualise ou ferme la page ?

**A:** La boucle s’exécute dans la page courante. Quitter la page l’arrête. Les paramètres et l’historique d’exécution peuvent rester en local, mais une fois l’onglet fermé, aucun serveur ne continue à passer des ordres. Gardez l’onglet ouvert pendant toute la tâche.

### Q: Ces transactions sont-elles publiques on-chain ?

**A:** Oui. Chaque transaction est un échange réel on-chain, avec de vrais frais et une trace publique.

### Q: Comment utiliser le volume anti-MEV, le dump, Bonk et l’entrée Raydium ?

**A:** Tout se passe sur la même page « Gestion de la capitalisation ». Voir [Bot de volume anti-MEV](pump.fun-market-cap-anti-pinch-brush-amount.md), [Dump rapide multi-thread](market-cap-multi-threaded-rapid-market-dumping.md) et [Bot de gestion de la capitalisation Raydium](raydium-volume-bot.md). Bonk est une simple option du « Choix du DEX », il n’existe pas de page Bonk dédiée.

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
