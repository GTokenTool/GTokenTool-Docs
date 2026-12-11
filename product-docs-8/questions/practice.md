---
description: "De l’ouverture de la page de création au déploiement réussi : connexion du portefeuille, saisie des paramètres et confirmation des frais"
---

# Émission en pratique

De l’ouverture de la page de création au déploiement réussi : connexion du portefeuille, saisie des paramètres et confirmation des frais. Les manipulations détaillées sont décrites dans les tutoriels de chaque fonctionnalité.

## Tutoriels associés

- [Token standard](../chuang-jian-dai-bi/standard-token.md)
- [Comparatif des types de tokens](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Frais de service](../fu-wu-fei-yong.md)

Cette section se concentre sur le processus technique de l’émission, du choix de la blockchain au déploiement du token, en expliquant chaque étape en langage clair. Les questions clés :

### 1. Paramètres de base

* **Nom complet :** le nom du token, par exemple Bitcoin, en français, en anglais ou les deux.
* **Symbole :** le ticker du token, par exemple BTC ou ETH.
* **Offre totale :** le nombre maximal de tokens ; nous conseillons de rester dans une fourchette de 1 à 10 milliards. (Les tokens sont crédités en une seule fois : pas de distribution par lots ni de minage.)
* **Décimales :** la plus petite unité de division du token ; laissez la valeur par défaut.
* **Avatar :** certaines blockchains acceptent un avatar (Solana), d’autres non (BSC). Même téléversé, il n’est pas forcément affiché.

### 2. Les fonctions avancées

* **Émission supplémentaire :** permet d’émettre des tokens à volonté, sans plafond d’offre.
* **Liste noire :** une adresse ajoutée à la liste noire ne peut plus transférer ni vendre ses tokens.
* **Liste blanche :** une adresse ajoutée à la liste blanche bénéficie d’exemptions, par exemple de taxe ou de limite de détention.
* **Taxe de burn :** une part des tokens échangés est envoyée à l’adresse de burn (trou noir), ce qui crée un mécanisme déflationniste.
* **Taxe marketing :** une part des tokens échangés est automatiquement versée au portefeuille marketing, pour financer les autres actions de communication du projet.
* **Taxe de retour en liquidité :** une part des tokens échangés est automatiquement ajoutée au pool, pour garantir de la liquidité en permanence.
* **Taxe de dividendes aux détenteurs :** une part des tokens échangés sert à acheter le token de dividende, puis à le distribuer aux détenteurs.
* **Taxe de dividendes LP :** une part des tokens échangés sert à acheter le token de dividende, puis à le distribuer aux détenteurs de LP.
* **Détention maximale :** nombre maximal de tokens qu’une adresse peut détenir, pour éviter qu’une « baleine » ne contrôle le marché.
* **Commission de parrainage :** les utilisateurs peuvent lier un parrain et un filleul via un airdrop ; quand le filleul trade, le parrain touche une commission. La commission de parrainage peut monter jusqu’à 3 niveaux ; elle est exprimée en %.
* **Activation manuelle des échanges :** après la création du pool, il faut activer cette option pour que le token puisse être échangé ; sinon, aucun échange n’est possible.
* **Augmenter les adresses détentrices :** à chaque transaction, la plus petite unité de token est envoyée à des adresses aléatoires pour multiplier les détenteurs, dans la limite de 10 adresses.
* **Anti-bot :** à l’activation des échanges, les adresses qui achètent en très peu de temps sont identifiées comme des « bots » et mises en liste noire, pour éviter les attaques de bots.
* **Token standard :** sans fonctionnalité, sans taxe et sans autorisation : un token pur, dont le contrôle de risque est entièrement au vert.
* **Dividendes aux détenteurs :** détenir le token donne droit à des dividendes versés dans un autre token (USDT, BNB, etc.).
* **Token marketing avec retour en liquidité :** ce mode permet de fixer une taxe qui alimente automatiquement la liquidité, pour un pool qui ne s’assèche jamais. Une taxe marketing est également paramétrable pour générer des revenus supplémentaires à l’équipe.
* **Token avec dividendes LP :** les adresses qui fournissent de la liquidité et deviennent LP perçoivent des récompenses en tokens (généralement en USDT ou en BNB).
* **Token à intérêts composés :** détenir le token déclenche une émission automatique qui augmente le solde en continu (les dividendes décrits plus haut proviennent des échanges ; les intérêts composés proviennent d’une émission supplémentaire).
* **Dividendes NFT + dividendes LP :** le token distribué doit disposer d’un pool correspondant à la paire choisie, ou d’un token identique à celui du pool de base (un pool en U distribue des U, un pool en BNB distribue des WBNB).
* **Dividendes par burn :** envoyer ses tokens à l’adresse de burn pour les détruire donne droit aux dividendes.
* **Protocole 314 :** un contrat de token qui permet l’échange sans passer par un Swap.
* **Runes :** envoyer des BNB ou des ETH à l’adresse de prévente pour Mint des tokens (une façon de lever des fonds avant le lancement du projet).
* **Burn du pool de base :** une partie des tokens du pool est brûlée à intervalles réguliers ; à quantité constante de l’autre actif (USDT ou BNB), le prix du token monte mécaniquement.
* **Minage LP :** fournir de la liquidité et devenir LP donne droit à des récompenses de minage.

### 3. Différences entre blockchains

* **Chaînes EVM (BSC, ETH, Base, X Layer, etc.)** — atouts : les fonctionnalités les plus complètes, adaptées aux logiques de contrats complexes ;
* Inconvénients : coût et complexité opérationnelle plus élevés ;
* Règle particulière : l’affichage d’un avatar n’est généralement pas pris en charge.
* **Solana** — atouts : très populaire, avatars possibles, création de tokens à prix stable ;
* Inconvénients : fonctionnalités simples, seulement trois mécanismes (token standard, token avec taxe (Token2022) et dividendes aux détenteurs) ;
* Règles particulières : liste noire, émission supplémentaire et mise à jour des informations du token.
* **Sui** — atouts : avatars possibles, création de tokens à prix stable ;
* Inconvénients : un seul type de token, aucune taxe paramétrable ;
* Règles particulières : liste noire, émission supplémentaire et mise à jour des informations du token.
* **TRON** — atouts : avatar et description modifiables ;
* Inconvénients : émission coûteuse ; fonctionnalités limitées, seulement le token standard et le token avec taxe ;
* Règles particulières : les noms en forme d’URL, les copies de tokens et les noms en chinois sont facilement bloqués.
* **TON** — atouts : avatar disponible ;
* Inconvénients : fonctionnalités limitées, un seul type de token ;
* Règles particulières : émission supplémentaire et mise à jour des informations possibles.
