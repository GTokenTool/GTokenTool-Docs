---
description: "Qu’est-ce qu’émettre un token, quelle chaîne choisir, faut-il coder : les notions à clarifier avant sa première émission"
---

# Notions de base

Qu’est-ce qu’émettre un token, quelle chaîne choisir, faut-il savoir coder : les notions à clarifier avant une première émission. Les manipulations détaillées sont décrites dans les tutoriels de chaque fonctionnalité.

## Tutoriels associés

- [Aperçu des fonctionnalités](../functions.md)
- [Prise en charge multichaîne](../evm/start/duo-lian-zhi-chi.md)
- [Comparatif des types de tokens](../chuang-jian-dai-bi/dai-bi-lei-xing.md)

Cette section se concentre sur les concepts et la logique de fond de l’émission de tokens : elle aide les débutants à se faire une idée juste et à éviter les pièges liés aux confusions. Les questions clés :

### 1. Quand on parle d’« émettre un token », de quoi s’agit-il exactement ?

* **Émettre un token :** il s’agit de créer un Token sur une blockchain donnée. Le nom et la quantité de ce token sont définis par vous : vous êtes le fondateur de ce token.

### 2. Sur quelle chaîne un débutant a-t-il intérêt à émettre ?

* **Compatibilité technique pour débuter :** en termes de barrière technique et de coût, **BNB Smart Chain (BSC)** et **Solana** sont les plus adaptées à un premier essai, et GTokenTool prend en charge plusieurs chaînes majeures.

### 3. Comment émettre un token ?

* Normalement, il faut un développeur pour écrire le code, puis déployer ce code sur la blockchain. Si vous ne codez pas, vous pouvez passer par une plateforme d’émission en un clic comme GTokenTool : il suffit de régler des frais de service peu élevés pour créer votre token.

### 4. Les plateformes d’émission cachent-elles des portes dérobées ?

* Les plateformes d’émission gagnent de l’argent sur les frais de service, c’est-à-dire les frais de création. Chaque création de token donne lieu à des frais chez GTokenTool. Les contrats GTokenTool sont open source et vérifiables dans l’explorateur de blocs ; en cas de doute, vous pouvez auditer le code vous-même.

### 5. Combien de frais de service faut-il payer pour émettre un token ?

* Les frais diffèrent d’une blockchain à l’autre et sont généralement réglés dans la cryptomonnaie native de la chaîne. Sur BNB Chain, nous facturons des BNB ; sur Solana, des SOL. Le détail par chaîne figure dans la [page des frais](https://docs.gtokentool.com/fu-wu-fei-yong).

### 6. Une fois le token émis, peut-on l’échanger ?

* Dès qu’un pool de liquidité (Liquidity Pool) est créé pour le token, celui-ci peut être échangé.

### 7. Mon token peut-il être listé sur Binance ou OKX ?

* En théorie non : il faut l’accord de la plateforme d’échange.

### 8. Mon token peut-il afficher un prix ?

* Certaines plateformes l’affichent (Ave, GMGN, Dextool…), d’autres non. Renseignez-vous auprès du support de la plateforme concernée.

### 9. Mon token peut-il avoir un avatar, une description ?

* Les règles varient selon les plateformes et les portefeuilles : certains les affichent directement, d’autres contre paiement, d’autres pas du tout.

### 10. Mon token peut-il apparaître sur GMGN ou DexScreener ?

* Bien sûr. Dès que la liquidité est créée et que des transactions ont lieu, des plateformes comme GMGN, Ave, Dextool ou DexScreener affichent le token.

### 11. Mon token passera-t-il tous les contrôles de risque ?

* Les risques varient selon la blockchain et les fonctionnalités du token. Si le sujet vous préoccupe vraiment, n’utilisez pas de token à fonctionnalités : créez un token standard, dont le contrôle de risque est entièrement au vert. Dès qu’un token embarque des fonctions, un risque reste possible.

### 12. Qu’est-ce qu’un marché interne ? En quoi diffère-t-il de l’émission en un clic ?

<table><thead><tr><th width="101.99996948242188">Type</th><th>Pool de liquidité requis</th><th>Attribution des tokens</th><th>Mécanismes</th><th>Contrôle de l’équipe</th></tr></thead><tbody><tr><td>Marché interne</td><td>Aucun pool à créer</td><td>Achat obligatoire, aucun token initial</td><td>Aucune fonctionnalité</td><td>Contrôle quasi nul</td></tr><tr><td>Émission en un clic</td><td>Pool à créer manuellement</td><td>Tous les tokens arrivent dans votre portefeuille</td><td>Fonctionnalités multiples possibles</td><td>Contrôle plus étendu</td></tr></tbody></table>

* Marché interne : aucun pool à créer après l’émission, mais vous n’avez pas de tokens en main et devez en acheter. Aucun mécanisme n’est proposé et l’équipe n’a quasiment aucun contrôle.
* Émission en un clic : tous les tokens arrivent sur votre adresse, mais il faut créer le pool manuellement. L’équipe garde plus de contrôle et peut choisir différentes fonctionnalités.

Outre l’[émission en un clic](https://sol.gtokentool.com/zh-CN/Token/createToken), GTokenTool prend aussi en charge l’[émission sur le marché interne Pump](https://sol.gtokentool.com/zh-CN/pump/bundle) et l’[émission LetsBonk](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken), avec plusieurs outils d’achat groupé pour trader plus efficacement.

### 13. Qui détient les autorisations du token ? Comment modifier les fonctionnalités ?

* Certains tokens ont des autorisations, d’autres non (les tokens standard, par exemple). Si votre token en possède, elles reviennent par défaut à l’adresse du portefeuille qui a payé les frais d’émission. Notre console ou l’outil de gestion des autorisations permet de les utiliser, ou d’y renoncer.
* [Gestion de token Solana](https://sol.gtokentool.com/), [console multichaîne BSC](https://www.gtokentool.com/managetokens).

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-17-34.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-20-46.png" alt=""><figcaption></figcaption></figure>

### 14. Quel portefeuille faut-il pour émettre un token ?

* **Portefeuille (logiciel / extension) :** sur ordinateur, installez Chrome et une extension de portefeuille ; nous recommandons MetaMask et l’extension OKX Web3. Sur mobile, nous recommandons l’application OKX, l’application TP et MetaMask.
* **Actifs (tokens) :** le logiciel de portefeuille génère une adresse, qui doit contenir les actifs nécessaires au paiement des frais. Pour émettre sur BSC, prévoyez par exemple au moins 0.05 BNB.
