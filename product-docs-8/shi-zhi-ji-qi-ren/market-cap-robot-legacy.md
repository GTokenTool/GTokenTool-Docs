---
description: "Bot de capitalisation (ancienne version) : interface et parcours de la version précédente."
---

# Bot de capitalisation (ancienne version)

> Ceci est le guide de l’ancienne version du bot de capitalisation. La nouvelle version est en ligne : interface et fonctionnalités sont décrites dans [Bot de capitalisation](market-cap-robot.md).

## Tutoriel vidéo du bot de capitalisation

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## Chaînes et DEX (Swap) pris en charge

* ETH : Uniswap V2, Uniswap V3
* BSC : PancakeSwap V2, PancakeSwap V3, PancakeSwap V4(CLAMM), FOUR, Flap
* ARB : Uniswap V2, Uniswap V3
* BASE : Uniswap V2, Uniswap V3
* Polygon : QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer : PotatoSwap V2
* Robinhood : Uniswap V2, Uniswap V3, Flap

## Déroulé détaillé

### 1. Connectez le portefeuille

Bot de capitalisation : [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Rendez-vous sur la page du bot, cliquez en haut à droite pour connecter le portefeuille (choisissez MetaMask), puis sélectionnez la blockchain. La démonstration ci-dessous utilise le testnet BSC. Veillez à ce que le réseau du portefeuille connecté corresponde à la blockchain choisie, pour éviter des pertes inutiles.

<mark style="color:purple;">Frais hors abonnement : 0.0001 BNB par transaction ; le tarif varie selon la chaîne, voir l’indication affichée.</mark>Cliquez sur `Débloquer les avantages de l’abonnement` pour accéder à la page de souscription.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Connexion du portefeuille</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Choix de la blockchain</p></figcaption></figure>

### 2. Configuration de base

Choisissez l’exchange, saisissez l’adresse du token, puis sélectionnez ou saisissez le type de pool correspondant. Avec PancakeSwap V3, il faut aussi choisir le palier de frais du pool.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Configuration des informations du token</p></figcaption></figure>

Une fois la configuration terminée, cliquez sur `Chercher le pool` pour vérifier que les informations du pool sont correctes. Si la recherche échoue, contrôlez les informations du pool.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Recherche du pool</p></figcaption></figure>

### 3. Choisissez le mode de trading et réglez les paramètres

Quatre modes sont disponibles : pump, dump, génération de volume et achat bas / vente haut.

#### Mode pump :

* **Mode de calcul de l’achat :**montant, quantité (une même valeur des deux côtés donne un montant fixe)
* **Intervalle :**8~15 s par défaut, modifiable
* **Slippage :**obligatoire, à définir selon vos besoins
* **Réglages avancés :**facultatifs
* **Utilisation des portefeuilles :**séquentielle, aléatoire
* **Prix cible :**arrête le programme lorsque le prix cible est atteint (<mark style="color:purple;">en mode pump, le prix cible doit être supérieur au prix actuel</mark>)
* **gasLimit**_ **gasPrice**_ **Transactions simultanées :**plusieurs portefeuilles achètent et vendent en même temps (<mark style="color:purple;">le mode pump ne prend en charge que l’achat en un clic, et le mode de calcul de l’achat doit être le montant</mark>), avec un nombre d’exécutions réglable (1 par défaut)

Pour utiliser les transactions simultanées, cliquez d’abord sur `Approuver`, puis sur `Achat en un clic`.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Paramètres du mode pump</p></figcaption></figure>

#### Mode dump :

* **Mode de calcul de la vente :**pourcentage, montant, quantité (une même valeur des deux côtés donne un montant fixe)
* **Intervalle :**8~15 s par défaut, modifiable
* **Slippage :**obligatoire, à définir selon vos besoins
* **Réglages avancés :**facultatifs
* **Utilisation des portefeuilles :**séquentielle, aléatoire
* **Prix cible :**arrête le programme lorsque le prix cible est atteint (<mark style="color:purple;">en mode dump, le prix cible doit être inférieur au prix actuel</mark>)
* **gasLimit**_ **gasPrice**_ **Transactions simultanées :**plusieurs portefeuilles achètent et vendent en même temps (<mark style="color:purple;">le mode dump ne prend en charge que la vente en un clic, et le mode de calcul de la vente doit être la quantité ou le pourcentage</mark>), avec un nombre d’exécutions réglable (1 par défaut)

Pour utiliser les transactions simultanées, cliquez d’abord sur `Approuver`, puis sur `Vente en un clic`.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Paramètres du mode dump</p></figcaption></figure>

#### Mode génération de volume :

* **Probabilité d’achat :**la probabilité de vente est calculée automatiquement (40 % d’achat correspond à 60 % de vente)
* **Mode de calcul de l’achat :**montant, quantité (une même valeur des deux côtés donne un montant fixe)
* **Mode de calcul de la vente :**pourcentage, montant, quantité (une même valeur des deux côtés donne un montant fixe)
* **Intervalle :**8~15 s par défaut, modifiable
* **Prix plancher :**pendant l’exécution, si le prix courant passe sous ce plancher, l’exécution s’arrête ; 0 par défaut (facultatif)
* **Prix plafond :**pendant l’exécution, si le prix courant dépasse ce plafond, l’exécution s’arrête ; infini par défaut (facultatif)
* **Slippage :**obligatoire, à définir selon vos besoins
* **Réglages avancés :**facultatifs
* **Utilisation des portefeuilles :**séquentielle, aléatoire
* **gasLimit**_ **gasPrice**_ **Transactions simultanées :**plusieurs portefeuilles achètent et vendent en même temps (<mark style="color:purple;">non pris en charge en mode génération de volume</mark>), avec un nombre d’exécutions réglable (1 par défaut)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Paramètres du mode génération de volume</p></figcaption></figure>

#### Mode achat bas / vente haut :

* **Mode de calcul de l’achat :**montant, quantité (une même valeur des deux côtés donne un montant fixe)
* **Mode de calcul de la vente :**pourcentage, montant, quantité (une même valeur des deux côtés donne un montant fixe)
* **Intervalle :**8~15 s par défaut, modifiable
* **Prix plancher :**sous ce prix, le bot commence à acheter, ce qui sert de soutien au cours
* **Prix plafond :**au-dessus de ce prix, le bot commence à vendre, ce qui plafonne le cours
* **Slippage :**obligatoire, à définir selon vos besoins
* **Réglages avancés :**facultatifs
* **Utilisation des portefeuilles :**séquentielle, aléatoire
* **gasLimit**_ **gasPrice**_ **Transactions simultanées :**plusieurs portefeuilles achètent et vendent en même temps (<mark style="color:purple;">non pris en charge en mode achat bas / vente haut</mark>), avec un nombre d’exécutions réglable (1 par défaut)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Paramètres du mode achat bas / vente haut</p></figcaption></figure>

### 4. Importez des portefeuilles

Cliquez sur `Importer un portefeuille`, saisissez la clé privée, puis cliquez sur `Importer`.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Import d’un portefeuille</p></figcaption></figure>

Une fois l’import réussi, le solde du portefeuille, le solde de tokens du pool et le solde de tokens s’affichent en dessous. S’ils n’apparaissent pas, cliquez sur « Actualiser » pour recharger les soldes.<mark style="color:purple;">Actualisez avant chaque série de transactions pour éviter un échec par solde insuffisant.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Import du portefeuille réussi</p></figcaption></figure>

### 5. Lancez le trading

Cliquez sur `Démarrer` pour lancer les transactions. Si aucun prix cible n’est défini et que les transactions simultanées sont désactivées, il faut cliquer vous-même sur `Arrêter` pour stopper le bot. Une fois la transaction réussie, son hash s’affiche : cliquez dessus pour ouvrir l’explorateur de blocs correspondant et voir le détail.

#### Mode pump :

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Journal du mode pump</p></figcaption></figure>

Cliquez sur `Actualiser` pour vérifier que l’achat a réussi.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Résultat du mode pump</p></figcaption></figure>

#### Mode dump :

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Journal du mode dump</p></figcaption></figure>

Cliquez sur `Actualiser` pour vérifier que la vente a réussi.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Résultat du mode dump</p></figcaption></figure>

#### Mode génération de volume :

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Journal du mode génération de volume</p></figcaption></figure>

Cliquez sur `Actualiser` pour vérifier que la transaction a réussi.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Résultat du mode génération de volume</p></figcaption></figure>

#### Mode achat bas / vente haut :

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Journal du mode achat bas / vente haut</p></figcaption></figure>

Cliquez sur `Actualiser` pour vérifier que la transaction a réussi.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Résultat du mode achat bas / vente haut</p></figcaption></figure>

### 6. Autres fonctions

#### Générer des portefeuilles :

Cliquez sur `Générer des portefeuilles`, indiquez le nombre, puis cliquez sur `Confirmer`.<mark style="color:purple;">Attention : la génération écrase les portefeuilles existants, sans possibilité de récupération. Sauvegardez impérativement les clés privées déjà présentes.</mark><mark style="color:purple;background-color:purple;">Gratuit.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Génération de portefeuilles</p></figcaption></figure>

Une fois la génération réussie, cliquez sur `Exporter les clés privées`. <mark style="color:purple;">Vérifiez impérativement que les informations des portefeuilles ont été téléchargées en entier, pour éviter des pertes inutiles.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Export des clés privées</p></figcaption></figure>

#### Transfert :

Le bouton `Transférer` à côté du token concerné permet d’envoyer les tokens du portefeuille connecté vers chaque portefeuille.<mark style="color:purple;">Chaque transfert coûte 0.02 BNB, payés par le portefeuille connecté ; de moitié pour les abonnés.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Transfert par lots</p></figcaption></figure>

Une notification confirme la réussite du transfert ; vous pouvez aussi cliquer sur `Actualiser` pour voir l’état des transferts.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Transfert par lots réussi</p></figcaption></figure>

#### Vente depuis un portefeuille :

Le bouton `Vendre` derrière chaque portefeuille permet de vendre séparément tous les tokens qu’il contient.<mark style="color:purple;">Frais identiques au mode dump,</mark><mark style="color:purple;background-color:purple;">gratuit pour les abonnés.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Vente depuis un portefeuille</p></figcaption></figure>

#### Liquidation en un clic :

Cliquez sur `Liquider en un clic` pour vendre les tokens de tous les portefeuilles.<mark style="color:purple;">Frais identiques au mode dump,</mark><mark style="color:purple;background-color:purple;">gratuit pour les abonnés.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Liquidation en un clic</p></figcaption></figure>

#### Collecte :

Le bouton de collecte à côté du token concerné permet de rassembler les tokens de tous les portefeuilles vers un portefeuille désigné.<mark style="color:purple;background-color:purple;">Gratuit.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Collecte groupée</p></figcaption></figure>

## Questions fréquentes

### Q : Les portefeuilles qui achètent et vendent en lot peuvent-ils être identifiés comme sandwichs ou comme bots ?

**R :** Non. Les attaques sandwich et les bots reposent sur le front-running de blocs, ce qui se repère facilement. Toutes les transactions du système de gestion de capitalisation sont des échanges normaux et ne sont pas identifiées comme des bots.

### Q : La plateforme peut-elle obtenir votre clé privée ?

**R :** En aucun cas. Votre clé privée n’est jamais stockée sur la plateforme : toutes les opérations s’exécutent côté front-end.

### Q : Combien de portefeuilles peut-on importer au maximum ?

**R :** Pour garantir la stabilité et la fluidité, mieux vaut importer moins de 100 portefeuilles à la fois.

### Q : Frais de transfert par chaîne (de moitié pour les abonnés) ?

**R :** Les frais de transfert varient selon la blockchain ; voir l’indication affichée sur la page.

* Ethereum : 0.002 ETH
* BSC : 0.02 BNB
* Arbitrum : 0.002 ETH
* Base : 0.002 BSAE
* Polygon : 0 POL
* X Layer : 0.05 OKB
* Robinhood : 0.002 ETH

### Q : Frais hors abonnement par chaîne ?

**R :** Les frais hors abonnement varient selon la blockchain ; voir l’indication affichée sur la page.

* Ethereum : 0.00003 ETH
* BSC : 0.0001 BNB
* Arbitrum : 0.00003 ETH
* Base : 0.00003 BSAE
* Polygon : 0.2 POL
* X Layer : 0.001 OKB
* Robinhood : 0.00003 ETH

### Q : Quelles sont les erreurs les plus courantes ?

* Du gas, mais pas assez de tokens du pool

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Assez de tokens du pool, mais pas assez de gas

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Ni assez de gas, ni assez de tokens du pool

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

### Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
