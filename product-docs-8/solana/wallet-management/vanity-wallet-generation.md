---
description: "Générer en local une adresse Solana vanity avec un préfixe ou un suffixe personnalisé, sans frais de service."
---

# Solana : générer un portefeuille vanity

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/walletManagement/LiangHao)** <!-- tool-cta -->

L’outil de **génération d’adresses vanity** de GTokenTool recherche en local une adresse Solana comportant un préfixe et/ou un suffixe donné. Vous pouvez choisir la sensibilité à la casse et le nombre de threads ; idéal pour une adresse de réception de marque ou une adresse facilement reconnaissable.

Les frais de service de la plateforme sont **nuls**. Le jeu de caractères est Base58 (58 caractères au total) et **exclut** `0`, `O`, `I` et `l`.

## Tutoriel vidéo

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Prérequis

1. Un ordinateur (navigateur de bureau recommandé ; plus le nombre de threads est élevé, plus la puissance de calcul utilisée augmente).
2. Facultatif : un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), pour importer ensuite la clé privée générée.
3. Cet outil **ne nécessite pas de connecter un portefeuille**. Choisissez simplement le réseau **Solana Mainnet**.
4. Gardez un préfixe / suffixe court : chaque caractère supplémentaire fait grimper le temps de calcul de façon exponentielle.

## Étapes

### 1. Ouvrir la page de génération d’adresses vanity

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

Vérifiez en haut à droite que la langue est le chinois et le réseau **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Page de génération d'adresses vanity"><figcaption><p>Génération d'adresses vanity (Base58, 58 caractères)</p></figcaption></figure>

### 2. Renseigner le préfixe, le suffixe et les options

* **Préfixe vanity** / **Suffixe vanity** : à remplir selon vos besoins ; vous pouvez n’en renseigner qu’un seul ou les deux (dans ce cas, l’adresse doit correspondre aux deux).
* **Sensible à la casse** : « Non » par défaut ; passez à « Oui » si la casse exacte est importante.
* **Nombre de threads** : 1 / 4 / 8 / 16, valeur par défaut 1. Augmentez-la si votre machine le permet pour accélérer la recherche.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Préfixe et suffixe"><figcaption><p>Saisir le préfixe et le suffixe vanity</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Activer la sensibilité à la casse"><figcaption><p>Passer « Sensible à la casse » sur « Oui »</p></figcaption></figure>

{% hint style="warning" %}
N’utilisez pas les caractères interdits en Base58 : `0`, `O`, `I`, `l`. Un motif trop long peut ne jamais aboutir.
{% endhint %}

### 3. Générer et sauvegarder la clé privée

Cliquez sur « Générer » : la page affiche le nombre déjà généré, la vitesse, la difficulté et le temps estimé. Dès qu’une correspondance est trouvée, **sauvegardez immédiatement la clé privée**, puis importez-la dans Phantom ou un autre portefeuille. Pour interrompre, cliquez sur « Arrêter ».

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Génération et arrêt"><figcaption><p>Nombre de threads et boutons « Générer / Arrêter »</p></figcaption></figure>

{% hint style="danger" %}
La clé privée donne le contrôle total des actifs. Sauvegardez-la hors ligne, n’envoyez pas de capture d’écran dans une messagerie : en cas de perte, elle est irrécupérable. Une adresse vanity attire davantage l’attention, protégez-la d’autant plus.
{% endhint %}

## Résultats et points importants

* L’adresse cible et sa clé privée apparaissent : la génération a réussi.
* Les frais de service sont nuls ; les opérations on-chain après l’import du portefeuille nécessitent tout de même des SOL.
* La sécurité sous-jacente est identique à celle d’un portefeuille classique, mais une adresse vanity devient plus facilement une cible d’hameçonnage ou d’ingénierie sociale.

## Questions fréquentes

### Q : Une adresse vanity est-elle aussi sûre qu’un portefeuille classique ?

**R :** L’algorithme cryptographique est le même. Une adresse vanity étant plus visible, protégez votre clé privée encore plus strictement.

### Q : Est-ce payant ?

**R :** La génération locale de GTokenTool est gratuite. Méfiez-vous des services frauduleux qui promettent une adresse vanity « en quelques secondes ».

### Q : Peut-on choisir n’importe quel caractère ?

**R :** Non. Le motif doit respecter Base58 et ne peut pas contenir `0`, `O`, `I` ni `l`.

### Q : Peut-on récupérer une clé privée perdue ?

**R :** Non. Aucun service centralisé ne conserve votre clé privée : une fois perdue, elle l’est définitivement.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion présent sur cette plateforme. Les prix des actifs virtuels sont très volatils et le trading d’actifs virtuels comporte un risque élevé. **Investissez avec prudence.**
