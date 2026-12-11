---
description: "Logo, création de pool, verrouillage et animation de la capitalisation, ainsi que les questions fréquentes après le lancement"
---

# Lancement et circulation

Logo, création de pool, verrouillage et animation de la capitalisation, ainsi que les questions fréquentes après le lancement. Les manipulations détaillées sont décrites dans les tutoriels de chaque fonctionnalité.

## Tutoriels associés

- [Liquidité et création de pool](../evm/liquidity/README.md)
- [Verrouillage](../evm/lock/README.md)
- [Bot de capitalisation](../evm/market/README.md)

Un token n’a de valeur qu’une fois mis en circulation : « créé » ne signifie pas « terminé ». La gestion du token, le support des échanges et la résolution des problèmes qui suivent déterminent directement si le projet tourne correctement — c’est tout l’intérêt de cette partie.

### 1. Où se trouvent les tokens après l’émission ?

* Tous les tokens arrivent sur « l’adresse du portefeuille connecté au moment de la création du token ».

### 2. Pourquoi mes tokens n’apparaissent-ils pas dans le portefeuille ?

* Certains portefeuilles n’affichent pas les tokens par défaut : il faut les ajouter manuellement via l’import d’un token personnalisé.

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. Après l’émission, comment publier le contrat en open source et le vérifier ?

* Les exigences de vérification varient selon la blockchain :
* Chaînes EVM (BSC, ETH, Base, etc.) : open source par défaut, aucune action à effectuer ;
* X Layer : la publication doit être faite manuellement ([tutoriel de vérification](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng)) ;
* Solana, Sui et TON : aucune publication nécessaire pour l’instant ;
* TRON : la publication doit être faite manuellement ([tutoriel de publication](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. Comment rendre le token échangeable après l’émission ?

* Il faut créer un pool de liquidité pour le token. La méthode varie selon la blockchain et la plateforme d’échange ; voir les tutoriels ci-dessous :
* [Créer de la liquidité (ajouter un pool) sur Raydium AMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Créer de la liquidité (ajouter un pool) sur Raydium CPMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Ajouter de la liquidité stable (CLMM) sur Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Créer de la liquidité et acheter sur PumpSwap (Solana)](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Créer de la liquidité sur Meteora DLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Créer de la liquidité et acheter 100 % à l’avance sur BNB Chain (BSC)](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Créer un pool stable Cetus sur Sui](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. Peut-on transférer des tokens sans pool ?

* Oui. Le transfert de tokens ne dépend pas de l’existence d’un pool : vous pouvez transférer à tout moment.

### 6. Pourquoi mon token est-il signalé à haut risque ?

* Un token standard ne présente aucun risque. Beaucoup de plateformes de gestion des risques ou de garde se fondent sur les autorisations du contrat, la taille du pool, la répartition des détenteurs et bien d’autres critères : chaque plateforme a sa propre logique, et les fonctionnalités complexes (émission supplémentaire, liste noire) sont plus facilement signalées. Un même token peut être jugé sain par OKX et risqué par Binance. Si le risque vous préoccupe, créez directement un **token standard**.

### 7. Pourquoi le logo du token ne s’affiche-t-il pas ?

* L’affichage dépend du portefeuille, de la blockchain et de la plateforme :
* **Affichage payant :** certaines plateformes (Ave, portefeuille TP) ne l’affichent qu’après paiement ;
* **Affichage automatique :** certaines (portefeuille OKX) affichent par défaut l’avatar des tokens Solana ;
* **Téléversement manuel :** certaines blockchains (BSC, ETH) exigent l’envoi manuel de l’avatar, avec un site officiel, des réseaux sociaux et une validation du dossier ;
* **Données tierces :** certaines plateformes (PancakeSwap, portefeuille Trust) reprennent les données de CMC et de CG.
* Pour faire apparaître un avatar, contactez l’administrateur du groupe [@xuxugege](https://t.me/xuxugege)

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. Pourquoi mon token n’a-t-il pas de prix ?

* L’affichage du prix dépend de la plateforme :
* Affichage pris en charge : après la création du pool et les premiers échanges, Ave, Dextool, GMGN et d’autres affichent le prix ; le portefeuille OKX peut aussi l’afficher ;
* Affichage non pris en charge : des plateformes comme le portefeuille TP exigent un « volume élevé, beaucoup de détenteurs et un gros pool », sans critère unifié.

### 9. Faut-il créer un site officiel et un livre blanc pour le token ?

* C’est conseillé (si vos moyens financiers et techniques le permettent). Un projet de token mature comprend : un site officiel, un livre blanc, un groupe Telegram, un compte X, un blog Medium et un Discord.
* Pour aller plus loin :
* contacter un cabinet d’audit pour obtenir un rapport d’audit du token ;
* demander le référencement sur CMC (CoinMarketCap) ;
* demander le référencement sur CG (CoinGecko).

### 10. Mon token peut-il être relié à une activité physique, une entreprise ou une application ?

* Cela dépend de la complexité de l’intégration ; dans l’ensemble, c’est peu probable. Il faut une équipe technique dédiée à l’intégration, et le token lui-même doit être conforme.

### 11. Mon token peut-il être utilisé sur d’autres blockchains ?

* Techniquement, oui, mais il faut construire un pont (bridge) pour faire passer le token d’une chaîne vers plusieurs autres. Sans pont, ce n’est pas possible.

### 12. Après l’émission, je n’ai pas les moyens d’ajouter un pool ni un avatar : puis-je faire une prévente ?

* Oui. La prévente sert justement à rassembler des fonds à l’avance avec vos tokens, puis à utiliser ces fonds pour la communication du token.
* [Prévente par runes](https://www.gtokentool.com/createInscription), [prévente IDO / placement privé](https://www.gtokentool.com/idov2?chainId=56).

### 13. Qui peut créer un pool ?

* En théorie, toute adresse détenant le token, mais en pratique c’est l’équipe du projet. Si vous activez « activation manuelle des échanges », personne d’autre que l’équipe ne peut créer le pool.

### 14. Une fois le pool créé, où les utilisateurs échangent-ils ?

* En général là où vous avez créé le pool : sur BSC, les utilisateurs passent par PancakeSwap ; sur Ethereum, par Uniswap ; sur Solana, par Raydium, etc.

### 15. Peut-on échanger le token directement dans le swap du portefeuille OKX Web3 ou du portefeuille TP ?

* Pas forcément : ces portefeuilles utilisent des agrégateurs de DEX et ne prennent en charge que les tokens qui respectent leurs critères (le swap TP ou le Swap intégré de Phantom ont des exigences précises). Si votre token n’est pas échangeable dans certains portefeuilles, contactez leur support.

### 16. Combien faut-il investir pour créer un pool ? Existe-t-il un minimum ?

* Il n’existe pas de « seuil minimal » universel pour la première création de liquidité : en théorie, vous pouvez déposer très peu. Le montant à placer (USDT, BNB, ETH…) dépend entièrement de votre budget et de vos objectifs, sans norme imposée.

### 17. Le montant investi change-t-il quelque chose ?

* En règle générale, plus vous investissez, plus les utilisateurs peuvent acheter de tokens.

* Avec 100 USDT investis, un utilisateur peut acheter 100 à 200 USDT de tokens par opération ;
* Avec 10 USDT investis, il ne peut acheter que 10 USDT de tokens.

### 18. Existe-t-il un moyen d’investir peu tout en permettant de gros achats ?

* Normalement, le pool doit contenir un montant équivalent en USDT pour que les utilisateurs puissent acheter. Le pool stable permet justement ce schéma.
* Sur Solana, créez un [pool stable CLMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity) : l’ajout de liquidité « mono-token » permet de déposer uniquement votre token, sans actif de valeur comme l’USDT, tout en rendant l’achat possible — c’est le principe du « petit pool, gros montants ».

### 19. Faut-il déposer la totalité des tokens dans le pool ? Peut-on en garder ?

* Bien sûr. Lors de la première création de liquidité, vous pouvez déposer n’importe quelle quantité (sans dépasser l’offre totale) : inutile de tout mettre dans le pool. Vous conservez ce que vous voulez.

### 20. Les tokens du pool peuvent-ils être entièrement achetés ? Que se passe-t-il alors ?

* D’après la logique du contrat du pool, un pool « vidé » ne se produit pas. La réserve de tokens diminue à mesure des achats, mais le prix monte progressivement : la quantité tend vers zéro et le prix vers l’infini. La réserve ne tombe donc jamais à zéro, elle diminue lentement ; et plus le prix monte, moins on peut acheter de tokens. Pour augmenter la réserve, il suffit d’ajouter de la liquidité.

* <mark style="color:blue;">Rappel important :</mark> n’envoyez jamais de tokens directement à l’adresse du pool, sous peine de vider les USDT du pool.

### 21. Peut-on récupérer l’argent investi dans le pool ?

* Lors de la création de la liquidité, vous recevez un token LP (certificat de liquidité) qui représente votre part du pool. Tant que vous ne détruisez pas ce token LP, vous pouvez retirer les actifs du pool à tout moment. Le montant récupérable dépend toutefois de ce que contient le pool à ce moment-là.

### 22. Quand quelqu’un achète mon token, où va l’argent ? Directement sur mon adresse ?

* Non. L’acheteur dépose son argent dans le pool, qui lui remet des tokens ; à la vente, il dépose des tokens et le pool lui rend de l’argent. Tout le mécanisme repose donc sur le pool. Pour récupérer l’argent des achats, il faut retirer la liquidité.

* Achat : l’utilisateur verse de l’argent au pool, qui lui distribue des tokens ;
* Vente : l’utilisateur verse des tokens au pool, qui lui distribue de l’argent ;
* Encaissement : l’équipe doit retirer la liquidité pour récupérer les fonds des achats.

### 23. Puis-je geler un acheteur pour l’empêcher de vendre ?

* Oui, si votre token dispose d’une liste noire. Mais cette fonction est dangereuse : un token qui l’embarque peut être signalé comme à haut risque.

### 24. Comment le prix du token est-il fixé ?

* Le prix initial dépend du ratio du premier ajout de liquidité. Avec 100 U et 100 tokens, le prix de lancement est de 1 U ; avec 100 U et 10 000 tokens, il est de 0.01 U, et ainsi de suite.

* 100 USDT + 100 tokens : prix initial = 1 USDT / token ;
* 100 USDT + 10 000 tokens : prix initial = 0.01 USDT / token.
* Seuls les achats et les ventes font varier le prix : quand les achats dépassent les ventes, il monte ; sinon, il baisse. Autrement dit, plus on achète, plus il monte ; plus on vend, plus il baisse.

### 25. Peut-on figer le prix du token ?

* En créant un pool stable, le prix du token ne fluctue que dans une plage étroite, ce qui le rend relativement stable.

* [Créer un pool stable CLMM sur Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Créer de la liquidité sur Meteora DLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Créer un pool stable Cetus sur Sui](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. Il paraît que créer un pool sur Solana nécessite un ID de marché, c’est vrai ?

* Pas tout à fait. Sur Solana, la plateforme propose six types de pools : AMM, AMM V4, CPMM, CLMM, PumpSwap et pool stable DLMM. Seul l’AMM exige un ID de marché (à créer avant, avec un coût à la clé). Pour éviter ces frais, choisissez un autre type ; voir les tutoriels ci-dessous :

* [Créer de la liquidité (ajouter un pool) sur Raydium AMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Créer de la liquidité (ajouter un pool) sur Raydium CPMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Ajouter de la liquidité stable (CLMM) sur Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Créer de la liquidité et acheter sur PumpSwap (Solana)](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Créer de la liquidité sur Meteora DLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. Qu’est-ce qu’un ID de marché, au juste ?

* L’Openbook Market ID est un identifiant unique qui permet à votre token d’être échangé sur les plateformes DeFi. Grâce à lui, les plateformes identifient votre liquidité : un ID correspond donc à une seule paire (par exemple USDT/SOL). C’est un produit historique, l’opération n’est pas obligatoire.

* [Outil de création d’ID de marché](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [tutoriel de création d’ID de marché](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. J’ai créé un pool, mais l’échange indique un manque de liquidité : pourquoi ?

* Deux causes fréquentes :

* le DEX ne prend pas en charge cette liquidité (par exemple, l’agrégateur de DEX du portefeuille OKX ignore certains pools) ;
* le montant échangé dépasse les tokens disponibles dans le pool : ajoutez de la liquidité ou réduisez le montant.

### 29. Ma liquidité est en paire BNB : peut-on acheter avec de l’USDT ?

* Sans problème. Le pool convertit automatiquement les USDT en BNB pour les stocker en réserve, vous pouvez donc échanger librement.
