---
description: "Copy trading : surveillez les pools V2/V3 d’un token et répliquez automatiquement les achats et ventes on-chain selon une liste blanche, une fourchette de montant, un ratio et un sens."
---

# Copy trading

**[Ouvrir l'outil](https://www.gtokentool.com/fr/bot/follow?chainId=56)** <!-- tool-cta -->

Le copy trading ne suit pas le compte d’un influenceur : il suit **tous les pools V2/V3** d’un token sur les différentes plateformes d’échange (PancakeSwap, Uniswap et leurs déploiements sur chaque chaîne). Dès qu’un achat ou une vente conforme aux règles apparaît dans un pool, une transaction équivalente est répliquée au prorata ; vous pouvez aussi inverser le sens : ils achètent, vous vendez ; ils vendent, vous achetez.

Quelques réglages clés : la liste blanche décide « qui suivre », la fourchette de montant décide « à partir de quel ordre suivre », le ratio décide « de combien suivre » et le sens décide « d’imiter les achats ou les ventes ». Une fois une règle déclenchée, la transaction part directement, sans seconde confirmation : les valeurs par défaut restent donc prudentes. Validez avec de petits montants avant d’augmenter.

Les portefeuilles d’exécution sont ceux déjà importés dans le [bot de capitalisation](market-cap-robot.md), sans gestion séparée. Le copy trading est une page autonome : changer de page sur le site ne l’arrête pas.

## Prérequis

1. Un portefeuille de navigateur, basculé sur une chaîne prise en charge par le copy trading. Actuellement : BNB Chain, testnet BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood et Arc ; les autres chaînes affichent directement « Le copy trading n’est pas encore disponible sur cette chaîne ». Les étapes d’installation sont dans [le guide d’installation de MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Les portefeuilles d’exécution : générés ou importés dans le panneau des portefeuilles du [bot de capitalisation](market-cap-robot.md) ou dans « Gérer les portefeuilles » de cette page. Chaque portefeuille doit disposer de trois enveloppes : le montant de la position à copier, les 5 % de frais de service et une réserve d’au moins 0.001 de monnaie native pour le gas.
3. Un pool déjà créé : le token doit avoir un pool sur un V2 ou V3 de type PancakeSwap / Uniswap. Une fois l’adresse du contrat saisie, la page cherche les pools automatiquement, sans avoir à les retrouver à la main.
4. Les frais : **5 %** du montant de chaque transaction, dans la devise de cotation (BNB pour un pool en monnaie native, USDT pour un pool en USDT). Ils sont prélevés sur le portefeuille pour un achat et sur le produit de la vente pour une vente. Pas de frais fixe par chaîne, et l’outil fonctionne sans abonnement.

## Étapes

### 1. Ouvrez la page et connectez le portefeuille

Ouvrez [Copy trading](https://www.gtokentool.com/bot/follow?chainId=56), vérifiez que le menu réseau du haut indique BNB Chain, cliquez sur « Connecter le portefeuille » en haut à droite et choisissez **Injected** (portefeuille d’extension de navigateur, comme MetaMask). Les portefeuilles d’exécution et l’envoi de transactions ne sont accessibles qu’après connexion.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Choix de Injected lors de la connexion du portefeuille</p></figcaption></figure>

### 2. Choisissez le DEX, saisissez l’adresse du token et le palier de frais

Dans « Réglages du copy trading », choisissez d’abord le DEX (sur BNB Chain : PancakeSwap V2/V3, Uniswap V2/V3), puis collez l’adresse du contrat du token à suivre. Une fois l’adresse saisie, le panneau cherche les pools et affiche dans la barre de résumé la paire, le prix de référence et les pools surveillés.

Si vous choisissez un DEX V3, sélectionnez aussi le niveau de frais : PancakeSwap V3 propose 0.01 % / 0.05 % / 0.25 % / 1 %, Uniswap V3 propose 0.01 % / 0.05 % / 0.3 % / 1 % ; les paliers sans pool sur ce DEX sont grisés. Les prix diffèrent d’un palier à l’autre : c’est à vous de choisir celui à suivre. Laissez « Devise de cotation (pool) » vide pour un pool en monnaie native (BNB), ou choisissez USDT ou une autre devise de cotation.

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>Choix du DEX et saisie de l’adresse : la paire et les pools surveillés sont détectés automatiquement</p></figcaption></figure>

### 3. Définissez la liste blanche, la fourchette de montant et le sens

**Liste blanche** : une adresse par ligne ; seules les transactions de ces adresses sont suivies. Laissez vide pour ne filtrer personne, mais alors toutes les transactions du pool comptent (la page le signale en rouge). **Adresses exclues** : celles à ne pas suivre ; les portefeuilles d’exécution y sont ajoutés automatiquement pour éviter de se suivre soi-même.

**Fourchette de montant surveillée** : exprimée dans la devise de cotation (BNB pour un pool en monnaie native) ; une transaction source sous la borne basse ou au-dessus de la borne haute n’est pas suivie. Une borne haute vide signifie aucune limite. **Ratio de copie** : un pourcentage de la quantité de la transaction source, de 1 à 500. Pour un achat, il s’applique aux BNB dépensés : une source qui achète 1 BNB est copiée à hauteur de 1 BNB avec un ratio de 100 %, de 0.1 BNB avec 10 %. Pour une vente, il s’applique à la quantité de tokens vendue. **Protection contre le slippage** sert à calculer le minimum reçu ; 10 % par défaut.

Cochez enfin le sens : pour les achats, « Suivre l’achat » ou « Vendre à l’inverse » ; pour les ventes, « Suivre la vente » ou « Acheter à l’inverse ». Les deux interrupteurs peuvent n’en activer qu’un. Notez le fait essentiel rappelé sous ce bloc : une fois la règle déclenchée, la transaction part directement, sans seconde confirmation, avec 5 % de frais de service sur chaque montant.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Liste blanche, fourchette de montant, ratio, slippage et sens des ordres</p></figcaption></figure>

### 4. Préparez les portefeuilles d’exécution

Dépliez la carte « Portefeuilles d’exécution » : elle liste le vivier partagé avec le bot de capitalisation, sous forme de tableau adresse / solde en monnaie native / solde de tokens / ordre de copie. Le copy trading les utilise en rotation ; chacun doit couvrir « le montant de la position + 5 % de frais », plus un peu de monnaie native pour le gas.

S’il en manque ou si vous voulez changer de série, cliquez sur « Gérer les portefeuilles » à droite de la carte pour ouvrir « Portefeuilles du bot » et y importer des clés privées ou générer de nouveaux portefeuilles. Le vivier n’est pas modifiable pendant une session : arrêtez d’abord le copy trading.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>Portefeuilles d’exécution : adresses, soldes et ordre de copie</p></figcaption></figure>

### 5. Lancez le copy trading

Cliquez sur « Lancer le copy trading » pour démarrer la surveillance. Pendant l’exécution, une barre rouge « Copy trading en cours » apparaît en haut du panneau, suivie de quatre compteurs : analysées / correspondances / exécutées / ignorées. Les réglages sont alors verrouillés : cliquez sur « Arrêter le copy trading » pour les modifier. Naviguer vers d’autres pages du site ne l’arrête pas ; fermer ou rafraîchir la page ou changer de blockchain l’arrête.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>Clic sur « Lancer le copy trading » pour surveiller les transactions du pool</p></figcaption></figure>

## Résultat et points importants

Une fois lancé, le journal écrit ligne par ligne : la paire et le nombre de pools surveillés, les réglages réellement appliqués, puis chaque copie ou chaque motif d’exclusion.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Journal d’exécution : pools surveillés, réglages appliqués et transactions filtrées</p></figcaption></figure>

* Dans le journal, le hash marqué « source » est la transaction d’un tiers qui a déclenché la copie, et celui marqué « transaction » est la vôtre ; chaque hash ouvre l’explorateur de blocs.
* Les exclusions apparaissent sous deux formes : les filtres (hors liste blanche, adresse exclue, sens non activé) sont regroupés sur une ligne « filtres sur la dernière minute » avec le nombre de transactions ; les motifs ponctuels (montant hors fourchette, solde insuffisant, réserve de gas trop faible) sont écrits immédiatement. « Masquer les ignorées » permet de les cacher.
* Les 5 % de frais de service ne sont qu’un coût parmi d’autres : ajoutez les frais du pool (environ 0.25 % à 0.3 % en V2, le palier choisi en V3), le slippage et le gas. Le copy trading reproduit les transactions d’autrui selon vos règles ; il ne garantit pas que la copie sera rentable.
* Avec une liste blanche vide, toute transaction du pool comprise dans la fourchette de montant déclenche une copie. Mieux vaut renseigner une ou deux adresses, régler le ratio autour de 10 % et valider une transaction avec un petit montant avant d’augmenter.
* Le copy trading inversé engage aussi de l’argent réel : acheter quand les autres vendent revient à vendre à découvert dans un marché qui monte. Testez d’abord avec de petits montants.
* Changer de blockchain dans la barre du haut arrête immédiatement le copy trading (il surveillait les pools de l’ancienne chaîne). Après un changement de token ou de palier de frais, vérifiez à nouveau les « pools surveillés » dans la barre de résumé.
* Les clés privées des portefeuilles d’exécution ne servent qu’à signer localement dans le navigateur ; le copy trading ne stocke ni ne transmet aucune clé. Le vivier de portefeuilles est le même que celui du bot de capitalisation.

## Questions fréquentes

### Q : Le copy trading utilise-t-il des clés privées ?

**R :** Les portefeuilles d’exécution sont générés ou importés dans le panneau du bot de capitalisation et la signature se fait localement dans le navigateur ; le copy trading ne stocke ni ne transmet aucune clé.

### Q : Quelles chaînes sont prises en charge ?

**R :** BNB Chain, testnet BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood et Arc. Sur les autres chaînes, la page affiche « Le copy trading n’est pas encore disponible sur cette chaîne : aucun DEX V2/V3 à suivre n’y est configuré ».

### Q : Peut-on laisser la liste blanche vide ?

**R :** Oui, mais cela revient à suivre toutes les transactions du pool : toute transaction d’achat dans la fourchette de montant déclenche une copie. Pour ne suivre que certaines personnes, ajoutez-les une par ligne.

### Q : Pourquoi certaines transactions ne sont-elles pas copiées ?

**R :** La fourchette de montant, la liste blanche, les adresses exclues et le sens filtrent déjà une partie des transactions ; même une règle satisfaite peut être ignorée pour solde insuffisant, réserve de gas trop faible ou latence du nœud. Le journal précise le motif, et les exclusions de filtrage sont regroupées.

### Q : Comment sont calculés les frais de service ?

**R :** 5 % du montant de chaque transaction, dans la devise de cotation. Par exemple, pour un pool en monnaie native et un achat de 1 BNB copié à 100 %, la transaction consomme 1 BNB plus 0.05 BNB de frais de service (gas en sus) ; une vente voit 5 % prélevés sur le produit.

### Q : Quel est le lien avec le bot de capitalisation ?

**R :** Les deux partagent le même vivier de portefeuilles d’exécution et la même liste de nœuds, mais le copy trading est une page indépendante (/bot/follow) qui suit les transactions réelles des pools, sans générer de volume à intervalles réguliers. Le copy trading s’arrête lorsque vous changez de blockchain.

### Q : Qu’est-ce que le copy trading inversé ?

**R :** C’est l’inversion du sens : la source achète, vous vendez ; la source vend, vous achetez. Utile pour se couvrir ou jouer un rebond, mais ce sont de vraies transactions, avec de vraies pertes possibles : commencez petit.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs/)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**
