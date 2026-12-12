---
description: "Ajouter ou retirer de la liquidité V2 d’un token sur GTokenTool ; si le pool n’existe pas, il est créé au prorata du dépôt."
---

# Ajouter / retirer de la liquidité V2

**[Ouvrir l'outil](https://www.gtokentool.com/fr/addliquidity?chainId=56)** <!-- tool-cta -->

L’outil d’ajout de liquidité V2 de GTokenTool réunit « création de pool » et « retrait de pool » sur une seule page : après avoir saisi l’adresse du token émis par la plateforme, le token de base et la route sont lus automatiquement, et il suffit de renseigner les quantités des deux côtés pour ajouter de la liquidité. Vous pouvez ensuite retirer vos LP sur la même page. Si le pool n’existe pas, l’ajout crée la paire au prorata de votre dépôt.

## Tutoriel vidéo

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Prérequis

1. Un portefeuille EVM ([tutoriel d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), avec le token natif nécessaire pour payer les frais de plateforme et le gas.
2. L’adresse du contrat du token déjà émis.
3. Le token de base : privilégiez un token standard sans taxe, comme USDT, USDC ou WBNB.
4. Les quantités des deux tokens. Un pool V2 est valorisé au ratio : lors du premier ajout, le ratio des deux tokens fixe le prix initial.
5. Les frais de plateforme (selon l’affichage de la page) : sur BSC, 0,01 BNB pour l’ajout ; le retrait ne coûte pas de frais de plateforme, seulement du gas.

{% hint style="warning" %}
Les tokens avec taxe de transfert, callback, dividendes ou limitation de détention par adresse peuvent faire échouer l’ajout de liquidité, le remboursement ou le traitement des dividendes. N’utilisez pas ce type de token comme token de base ; si le token de la plateforme a lui-même des mécanismes, testez d’abord avec un petit montant.
{% endhint %}

## Étapes

### 1. Ouvrir la page et connecter le portefeuille

Ouvrez : [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56)

Connectez le portefeuille en haut à droite et vérifiez que le réseau correspond à la chaîne sur laquelle vous ajoutez de la liquidité. Deux onglets figurent en haut de la page : « Ajouter de la liquidité » et « Retirer de la liquidité ».

### 2. Saisir l’adresse du token et lire le token de base / la route

Dans le champ « Adresse du token », collez l’adresse de votre token ERC-20, puis cliquez sur `Lire le token de base / la route`.

* Si un token standard créé par la plateforme a enregistré son token de base, celui-ci et la route sont remplis automatiquement.
* Si aucun token de base n’est enregistré, la page vous invite à choisir vous-même le token de base et la route.
* Si la paire existe déjà, son adresse s’affiche directement ; sinon, elle sera créée au prorata lors de l’ajout.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>Ajouter de la liquidité V2 : adresse du token, route, quantités des deux côtés et frais de plateforme</p></figcaption></figure>

### 3. Choisir le token de base, saisir les quantités et le slippage

* **Adresse du token de base** : choisissez un token courant dans la liste déroulante ou saisissez directement une adresse de contrat ERC-20.
* **Quantité de tokens / quantité de token de base** : saisissez les quantités des deux côtés. Si le pool existe déjà, modifier un côté recalcule automatiquement l’autre selon le ratio des réserves on-chain.
* **Slippage (%)** : laissez vide ou saisissez 0 pour ne pas fixer de quantité minimale ; en général, 1 suffit.

La page affiche le prix actuel et l’estimation des LP que vous recevrez.

### 4. Approuver et ajouter de la liquidité

Le premier ajout de liquidité pour un ERC-20 donné nécessite une approbation ; le côté token natif n’a pas besoin d’approbation, il est payé directement avec la transaction d’ajout. Une fois l’approbation terminée, cliquez sur `Ajouter de la liquidité` et confirmez la transaction dans le portefeuille. En cas de succès, les tokens LP arrivent dans votre portefeuille.

### 5. Retirer de la liquidité (facultatif)

Basculez sur l’onglet « Retirer de la liquidité » :

1. Saisissez l’adresse du LP (la paire) et cliquez sur `Lire le pool` : la page affiche les deux tokens, votre solde de LP et les quantités à récupérer au prorata.
2. Saisissez la quantité de LP à retirer ; cliquez sur `Tout` pour tout retirer.
3. Le premier retrait nécessite d’approuver les tokens LP ; cliquez ensuite sur `Retirer de la liquidité` et confirmez dans le portefeuille.

La part en token natif est reconvertie en BNB par la route et vous est rendue.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>Retirer de la liquidité V2 : après lecture du LP, récupération des deux actifs au prorata</p></figcaption></figure>

## Résultat et points importants

* Une fois le pool créé, vous recevez des tokens LP qui représentent votre part du pool ; au retrait, les LP sont détruits et vous récupérez les deux tokens selon le ratio du moment.
* Si le pool n’existe pas, l’ajout crée la paire : le ratio du premier dépôt fixe le prix initial, vérifiez-le une dernière fois avant de valider.
* Sur BSC, les frais de plateforme pour l’ajout sont de 0,01 BNB ; sur les autres chaînes, ils suivent l’affichage de la page. Le retrait ne coûte pas de frais de plateforme.
* Les quantités récupérées au retrait varient avec le prix et les frais du pool : la valeur reste globalement stable, avec un risque de perte impermanente.
* Chaque étape coûte du gas ; avec un token soumis à taxe ou à dividendes, vérifiez d’abord que le token de base est standard, pour éviter un échec d’ajout ou des dividendes anormaux.

## Questions fréquentes

### Q : De combien de chaque token faut-il disposer pour ajouter de la liquidité ?

**R :** Si le pool existe déjà, les deux côtés s’alignent sur le ratio des réserves on-chain ; pour un nouveau pool, ils suivent le ratio que vous saisissez. La page indique les quantités attendues : remplissez selon son calcul.

### Q : Peut-on retirer juste après avoir ajouté de la liquidité ?

**R :** Oui : le retrait n’entraîne aucun frais de plateforme, seulement du gas. Vous récupérez les deux tokens au ratio du moment, dans des quantités qui peuvent différer de celles déposées.

### Q : Pourquoi privilégier USDT, USDC ou WBNB comme token de base ?

**R :** Ce sont des tokens standards sans taxe : l’ajout de liquidité et les échanges ultérieurs sont les plus stables. Un token avec taxe de transfert, callback ou limitation par adresse peut faire échouer l’ajout, le remboursement ou le traitement des dividendes.

### Q : Le token a-t-il automatiquement un prix après l’ajout de liquidité ?

**R :** Oui. Un pool V2 est valorisé au ratio des réserves des deux tokens : le ratio du premier ajout devient le prix d’ouverture. Plus le pool est profond, plus le slippage des échanges est faible.

### Q : Les frais de plateforme et le gas, est-ce la même chose ?

**R :** Non. Les frais de plateforme sont les frais de service d’ajout de liquidité perçus par GTokenTool ; le gas est le coût de traitement de la transaction sur la chaîne. Prévoyez les deux.

## Se connecter à GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**

