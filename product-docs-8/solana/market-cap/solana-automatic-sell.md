---
hidden: true
---

# 📤 Vente automatique Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/AutoSell)** <!-- tool-cta -->

## Prérequis

1. Un ordinateur ou un téléphone
2. Un portefeuille Solana ([installer Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))
3. La clé privée des portefeuilles qui exécuteront les transactions par lots
4. Les tokens nécessaires aux transactions par lots
5. Un peu de SOL pour payer le GAS des transactions

## Points importants

1. Le bot fonctionne en mode `route unique` : un pool en SOL implique des transactions en SOL uniquement.
2. Le bot prend en charge tous les types de pools.
3. Juste après l’ouverture d’un projet, le prix est instable : il faut souvent `augmenter le slippage` pour que la transaction passe.
4. Les échecs viennent le plus souvent de quelques causes : solde insuffisant (vérifiez les paramètres saisis), transaction expirée (nœud lent), procédure non respectée (par exemple trader sans avoir vérifié le pool), frais de réseau trop bas (vous pouvez les augmenter).
5. Votre clé privée n’est pas stockée sur la plateforme : toutes les opérations s’exécutent côté front-end, vous pouvez l’utiliser sereinement. Si vous préférez, utilisez un nouveau portefeuille.

## Déroulé de la vente automatique Solana

### 1. Connecter le portefeuille

Ouvrez la page de vente automatique Solana : [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell), cliquez sur connecter le portefeuille en haut à droite et choisissez le réseau Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Saisir le token des transactions par lots

Recherchez le token en saisissant son contrat, puis sélectionnez le token cible.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Choisissez ensuite le token de base correspondant.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. Consulter l’ID du pool de trading

Une fois le token choisi, faites défiler jusqu’au journal en bas de l’écran pour consulter l’ID du pool de trading et le prix actuel. Un clic sur `Vider le journal` efface les informations du journal ; après effacement, pour revérifier l’ID du pool, cliquez sur le bouton `Vérifier le pool`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. Régler les paramètres

**Mode de trading :** acheter puis vendre ; vendre uniquement sans acheter.

**Montant :** quatre méthodes au choix.

* Tout : achète tous les tokens en une fois, sans tenir compte du prix ni du slippage.
* Aléatoire : achète des tokens au hasard dans la fourchette de montant définie.
* Fixe : achète pour un montant fixe de SOL.
* Pourcentage aléatoire : achète des tokens au hasard dans la fourchette de pourcentage définie.

**Quantité de vente (%) :** pourcentage du montant vendu.

**Variation de prix (%) :** prix de vente visé. <mark style="color:purple;">Acheter puis vendre</mark> : si la variation est de 2 % et que l’achat se fait à un prix de 100, la vente se déclenche à 102. <mark style="color:purple;">Vendre uniquement</mark> : si la variation est de 2 % et que le prix actuel est de 100, le prix de vente est 102 et tous les portefeuilles vendent à 102. <mark style="color:purple;">Si ce prix n’est pas atteint dans le délai de vente défini, la vente se fait au prix atteint à l’expiration du délai.</mark>

**Délai de vente :** intervalle, en secondes, entre chaque achat et la vente qui suit.

**Intervalle d’exécution :** intervalle, en secondes, entre deux portefeuilles.

**Slippage :** perte maximale acceptée par transaction. Pour un token tout juste lancé, mieux vaut un slippage plus élevé.

**RPC :** le nœud par défaut est public et plus lent ; pour accélérer les transactions, vous pouvez saisir votre propre nœud RPC.

**PUMP : impossible de vérifier le pool** : activez cette option lorsque PUMP ne parvient pas à vérifier le pool.

**Sélection automatique du DEX** : si vous connaissez le DEX, vous pouvez le choisir à la main. Sinon, activez cette option. <mark style="color:purple;">Si la transaction échoue avec un DEX choisi manuellement, passez en sélection automatique du DEX et réessayez.</mark>

**Gas :** détermine en partie la vitesse de vos transactions ; plus les frais de réseau sont élevés, plus la transaction est en principe rapide.

* Par défaut : 500000 gas supplémentaires, soit environ 0.000175 SOL.
* Rapide : 1000000 gas supplémentaires, soit environ 0.00035 SOL.
* Autre : vous pouvez saisir votre propre montant de gas.

{% hint style="warning" %}
Si notre nœud ne répond pas aux exigences de votre nombre de threads, achetez un nœud dédié.

Si vous cliquez sur « Arrêter » sans que les threads s’arrêtent, cliquez plusieurs fois pour les stopper. Si vous choisissez de tout vendre, l’arrêt est automatique.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Importer les portefeuilles par lots et régler les paramètres

Importez les portefeuilles par lots et consultez leurs soldes ; cliquez sur `Actualiser les portefeuilles` pour actualiser les soldes, sur `Supprimer` pour supprimer un portefeuille et sur vendre pour faire vendre un portefeuille isolé. Renseignez `Variation de prix` et `Délai de vente`. <mark style="color:purple;">Si vous avez déjà défini ces valeurs plus haut, vous pouvez ne rien saisir : tous les portefeuilles reprennent alors les paramètres définis au-dessus, et vous pouvez aussi régler les paramètres portefeuille par portefeuille.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Lancer les transactions par lots

Le journal des transactions est consultable en temps réel.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | création de tokens, airdrops par lots et bots de market making : la boîte à outils Solana**_](https://sol.gtokentool.com)

**Sécurisé, open source : l’expérience tout-en-un la plus simple pour les utilisateurs de Solana.**



Communauté GTokenTool :

Telegram : [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter : [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook : [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github : [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube : [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">se réserve le droit de modifier, changer ou annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis. Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. Investissez avec prudence.</mark>_
