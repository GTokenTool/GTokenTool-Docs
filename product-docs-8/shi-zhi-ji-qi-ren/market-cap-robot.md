---
description: "Bot de capitalisation : générez du volume, achetez, vendez et jouez les oscillations avec vos propres portefeuilles, sur plusieurs chaînes EVM."
---

# Bot de capitalisation

**[Ouvrir l'outil](https://www.gtokentool.com/fr/bot/robot?chainId=56)** <!-- tool-cta -->

Le bot de capitalisation achète et vend votre propre token depuis une série de portefeuilles que vous avez générés ou importés : le volume et l’activité de détention proviennent de portefeuilles que vous contrôlez, pas de portefeuilles loués. Les stratégies disponibles sont l’achat, la vente, la génération de volume et l’achat bas / vente haut (avec une variante anti-sandwich), avec des fourchettes de montant, des intervalles et un slippage réglables. Chaque transaction est consignée dans le journal d’exécution.

## Tutoriel vidéo

{% embed url="https://youtu.be/wogKatGN3Ls" %}

Le bot tourne dans votre propre onglet de navigateur et n’envoie rien à un serveur ; le réseau suit le menu en haut de page, et toutes les chaînes EVM prises en charge par le site principal sont disponibles.

## Prérequis

1. Un portefeuille de navigateur : MetaMask ou n’importe quel portefeuille EVM, pour connecter le portefeuille principal de la page. Les étapes d’installation sont dans [le guide d’installation de MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Les portefeuilles de travail : générez-en une série dans « Portefeuilles du bot » ou importez des clés privées existantes. Les clés restent dans votre navigateur et un mode de déverrouillage peut être défini. Chaque portefeuille doit être approvisionné séparément : le montant d’un achat plus un peu de gas.
3. Les frais : les frais de service par transaction varient selon la chaîne (0.0001 BNB par transaction sur BSC, 0.00003 ETH par transaction sur Ethereum, voir ce qu’affiche la page). Avec l’abonnement capitalisation, l’usage des nœuds publics de la plateforme n’est plus facturé à la transaction. **L’abonnement capitalisation ne peut être souscrit que sur BNB Chain**, puis il s’applique aux autres chaînes.
4. Un pool déjà créé pour le token : une fois l’adresse du contrat saisie, le panneau liste automatiquement les pools exploitables (type de pool, devise de cotation, palier de frais).

## Étapes

### 1. Choisissez le réseau et connectez le portefeuille

Ouvrez [Bot de capitalisation](https://www.gtokentool.com/bot/robot?chainId=56), sélectionnez la chaîne dans le menu réseau en haut, cliquez sur « Connecter le portefeuille » en haut à droite et choisissez **Injected** (portefeuille d’extension de navigateur, comme MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choix de Injected lors de la connexion du portefeuille</p></figcaption></figure>

### 2. Saisissez l’adresse du token et choisissez le pool

Collez l’adresse du contrat du token dans « 1 · Actif négocié » : le panneau lit automatiquement les pools disponibles. Le nœud par défaut est celui de la plateforme (gratuit avec l’abonnement, via les nœuds publics). Pour le pool, choisissez « Automatique selon la liquidité » ou « Sélection manuelle ».

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Saisie de l’adresse du token, choix du nœud et du pool</p></figcaption></figure>

### 3. Choisissez une stratégie et réglez les paramètres

Dans « 2 · Stratégie », sélectionnez une stratégie : achat, vente, génération de volume, achat bas / vente haut ou volume anti-sandwich. Réglez ensuite la fourchette de montant par transaction, l’intervalle entre deux séries et le slippage ; « Réglages avancés » permet de configurer le prix cible et la répartition entre portefeuilles.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Choix de la stratégie et réglage du montant, de l’intervalle et du slippage</p></figcaption></figure>

### 4. Préparez les portefeuilles et lancez l’exécution

Dans « 3 · Exécution », cliquez sur « Gérer les portefeuilles » pour générer ou importer les portefeuilles de travail ; lancez d’abord « Préparation des portefeuilles » (ajout de gas et du montant d’achat sur chaque portefeuille), puis cliquez sur « Approbation préalable ».

Choisissez le mode d’exécution, « Prudent » ou « Rapide », et le nombre de portefeuilles par tour. Pour un premier lancement, partez sur 1 portefeuille par tour avec de petits montants, et n’augmentez qu’une fois les exécutions et les motifs d’échec du journal conformes à vos attentes.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Portefeuilles du bot : génération ou import de portefeuilles par lots</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Réglage du mode d’exécution et du nombre de portefeuilles par tour, puis lancement</p></figcaption></figure>

### 5. Suivez le journal et arrêtez le bot

Le journal d’exécution détaille chaque tour et chaque transaction ; le hash ouvre directement l’explorateur de blocs. Changer de page n’arrête pas le bot : seuls la fermeture ou le rafraîchissement de la page l’arrêtent. Après l’arrêt, rassemblez sur cette même page les tokens et la monnaie native vers une seule adresse.

## Résultat et points importants

* La perte sèche d’un cycle « achat + vente » se compose ainsi : taxe d’achat + taxe de vente + frais du pool × 2 + impact sur le prix × 2 + gas × 2. Sur un pool sans taxe, comptez environ 0.6 % à 1 % ; avec un token taxé à 5 %/5 %, un aller-retour dépasse déjà 10 %.
* Un rythme trop rapide expose aux attaques sandwich : commencez avec 1 portefeuille par tour et allongez l’intervalle.
* Les clés privées restent dans votre navigateur ; conservez soigneusement les exports, car quiconque les obtient peut vider les portefeuilles.
* Le bot vit avec l’onglet : fermer ou rafraîchir la page interrompt la tâche en cours.
* L’abonnement capitalisation ne peut être souscrit que sur BNB Chain ; une fois actif, les bots des autres chaînes accèdent aussi aux nœuds publics sans facturation à la transaction.

## Questions fréquentes

### Q : Faut-il un abonnement pour utiliser le bot ?

**R :** Non, il fonctionne sans, mais avec des quotas plus faibles et des frais de service plus élevés par transaction. Avec l’abonnement, l’usage des nœuds publics n’est plus facturé à la transaction. L’abonnement ne se souscrit que sur BNB Chain et s’applique ensuite à toutes les chaînes.

### Q : Où sont stockées les clés privées des portefeuilles ?

**R :** Les portefeuilles générés sont conservés dans votre navigateur : un rafraîchissement ne les efface pas et vous pouvez les exporter à tout moment. Un mode de déverrouillage permet de les chiffrer.

### Q : Quelles chaînes sont prises en charge ?

**R :** Le menu réseau en haut fait foi : toutes les chaînes EVM prises en charge par le site principal fonctionnent (BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, Robinhood, etc.).

### Q : Pourquoi se faire sandwich ?

**R :** Une attaque sandwich consiste, pour un tiers, à repérer votre ordre d’achat et à insérer une transaction avant et une après pour capter l’écart. Choisissez la stratégie « Volume anti-sandwich », allongez l’intervalle ou réduisez le nombre de portefeuilles par tour.

### Q : Combien coûte la génération de volume ?

**R :** La perte sèche par cycle d’achat-vente est détaillée dans « Résultat et points importants ». L’objectif de la génération de volume est de réduire au minimum cette perte structurelle, pas de gagner de l’argent.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**

