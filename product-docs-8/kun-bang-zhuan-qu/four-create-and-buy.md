---
description: "Créer un token sur Four.meme et réaliser le premier achat depuis plusieurs portefeuilles dans le même bloc. Logo, taxe personnalisée et montant d’achat propre à chaque portefeuille."
---

# FOUR : créer un token et acheter en groupe

**[Ouvrir l'outil](https://www.gtokentool.com/fr/bundle)** <!-- tool-cta -->

L’**Espace Four de GTokenTool** regroupe en un seul lot la « création d’un token Four.meme » et le « premier achat depuis plusieurs portefeuilles » : la transaction de création et les achats de chaque portefeuille visent le même bloc, ce qui réduit la fenêtre de front-running entre la création et le premier achat.

Tout le processus **ne demande pas de connecter un portefeuille de navigateur** : le paiement et la création passent par les portefeuilles que vous importez ou générez dans la page, et les clés privées ne servent qu’à signer en local.

## Tutoriel vidéo

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Prérequis

1. Un ordinateur ou un téléphone.
2. Un portefeuille BSC ([tutoriel d’installation du portefeuille MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Plusieurs adresses de portefeuilles **entièrement neufs** : au minimum 1 (pour la création et le paiement) ; prévoyez-en plusieurs si vous voulez que plusieurs portefeuilles participent au premier achat.
4. Assez de BNB sur le premier portefeuille : frais de service + frais de création + gas ; les autres portefeuilles doivent conserver environ 0,001 BNB de gas chacun.
5. Le montant d’achat de chaque portefeuille (en BNB ou dans le token de base choisi).

{% hint style="info" %}
Les noms de tokens, adresses et soldes des captures de cette page sont donnés à titre d’exemple : remplacez-les par vos propres tokens et portefeuilles lors de l’opération.
{% endhint %}

## Étapes

### 1. Ouvrir l’Espace Four et vérifier le réseau

Rendez-vous sur `https://www.gtokentool.com/bundle` et vérifiez que le réseau affiché en haut à droite est **BNB Chain**.

L’Espace Four n’est disponible que sur le mainnet BNB Chain ; si un message « BNB Chain uniquement » apparaît en haut de la page, changez d’abord de réseau.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>Espace Four : créer un token Four.meme et réaliser le premier achat depuis plusieurs portefeuilles dans le même bloc</p></figcaption></figure>

### 2. Renseigner les informations du token et ajouter un logo

Dans « Informations du token », renseignez :

* **URL du logo** : collez le lien d’image `static.four.meme` obtenu après l’envoi sur Four.meme, voir [FOURMEME : ajouter un logo](fourmeme-upload-logo.md). Formats acceptés : JPG / PNG / GIF / SVG ; une image de moins de 1 MB est recommandée.
* **Nom du token** : par exemple `Token de démo Four`.
* **Symbole du token** : par exemple `FOURDEMO`.
* **Description** : une phrase pour présenter le token.
* **Site officiel / X / Telegram** : facultatif ; si vous les renseignez, ils sont intégrés aux paramètres de création.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Renseigner les informations du token, ajouter le logo, liens sociaux facultatifs</p></figcaption></figure>

### 3. Choisir le token de base

Le token de base est **BNB** par défaut, pour acheter directement en BNB ; vous pouvez aussi choisir USDT, USD1, BUSD, U, DOGE ou FIST dans la liste déroulante, ou coller directement l’adresse d’un contrat de token.

À droite s’affichent le montant total de la levée, le montant du premier palier et les paliers de prix de ce pool ; les paramètres varient d’un pool à l’autre, fiez-vous à l’affichage de la page.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Choisir le token de base ; à droite, le montant de la levée et les paliers de prix</p></figcaption></figure>

### 4. Configurer la taxe (facultatif)

Sans taxe, le token est standard : aucun prélèvement à l’achat ni à la vente. Pour un token avec taxe, cochez « Activer la taxe » et renseignez :

* **Taux à l’achat / taux à la vente** : de 1 % à 10 %.
* **Destination de la taxe** : portefeuille (marketing/don), burn, dividendes, retour à la liquidité. Le **total doit être égal à 100 %**.
* **Adresse de réception de la part portefeuille** : obligatoire si la part portefeuille est différente de 0.
* **Détention minimale pour les dividendes** : il faut détenir plus que ce montant pour percevoir des dividendes, avec un minimum de 10000 tokens.

La page affiche en temps réel le « total actuel x % » ; l’envoi n’est possible que si le total atteint 100 %.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>Une fois la taxe activée, la somme des quatre parts doit faire 100 %</p></figcaption></figure>

### 5. Importer ou générer les portefeuilles

Dans « Portefeuilles par lots », cliquez sur « Générer un portefeuille » ou « Importer un portefeuille » :

* **Générer un portefeuille** : indiquez le nombre et cliquez sur « Générer » ; les portefeuilles sont chiffrés et conservés dans le navigateur local. Exportez immédiatement les clés privées pour les sauvegarder.
* **Importer un portefeuille** : collez une clé privée par ligne.

Points importants :

* Utilisez des **adresses entièrement neuves** pour tous les portefeuilles ;
* Le premier portefeuille crée le token et paie l’ensemble des frais de service : son solde doit être suffisant ;
* Prévoyez environ 0,001 BNB de gas d’achat par portefeuille ;
* Les clés privées ne servent qu’à signer en local, elles ne sont ni envoyées ni enregistrées ; remplacez les portefeuilles après usage.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Gestion des portefeuilles : importer une clé privée ou générer directement un nouveau portefeuille</p></figcaption></figure>

### 6. Définir le montant d’achat de chaque portefeuille

Renseignez ligne par ligne la colonne « Montant d’achat (BNB) » du tableau. Pour un montant identique, utilisez « Montant d’achat uniforme » + « Appliquer à tous » ; pour acheter tout le solde disponible, cliquez sur « Max » sur la ligne concernée.

La page totalise le « Total des achats » et les frais de service. Avec 3 portefeuilles, **5 transactions** seront envoyées : création + frais de service + 3 achats.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>Générer 3 portefeuilles et saisir un montant d’achat ligne par ligne</p></figcaption></figure>

### 7. Cliquer sur « Créer et acheter en premier »

Après avoir vérifié les frais de service et le total des achats, cliquez sur « Créer et acheter en premier ». La page exécute alors dans l’ordre :

1. connexion signée à l’API Four ;
2. envoi du logo (si vous avez choisi une image locale) ;
3. préparation des paramètres de création ;
4. calcul de l’adresse du token qui sera créé ;
5. simulation du lot complet : si une transaction échoue, tout s’arrête sans frais ;
6. signature locale et envoi des transactions.

En cas de succès, l’**adresse du contrat du token** créé s’affiche en dessous : vous pouvez la copier, ou cliquer sur « Aller au bot de capitalisation » pour poursuivre avec cette adresse.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Vérifier les frais de service et le total des achats, puis créer et acheter en premier</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Création réussie : l’adresse du token et les étapes terminées s’affichent</p></figcaption></figure>

## Résultat et points importants

* La création, les frais de service et les premiers achats de chaque portefeuille visent le même bloc ; la confirmation prend généralement 1 à 2 minutes, sans garantie d’obtenir le prix le plus bas.
* Les frais de service sont facturés par palier d’adresses : 0,03 BNB par adresse jusqu’à 10, 0,005 BNB par adresse au-delà, payés en une fois par le premier portefeuille ; les frais de création, les montants d’achat et le gas de chaque portefeuille sont facturés en plus.
* La simulation du lot complet s’arrête sans frais dès qu’une transaction échoue ; en cas de succès, conservez l’adresse du contrat affichée sur la page.
* Pour un token avec taxe, la somme des quatre parts doit faire 100 % ; c’est très difficile à modifier après la création, vérifiez avant de valider.
* Les clés privées ne servent qu’à signer en local : utilisez des portefeuilles neufs et remplacez-les rapidement une fois la création terminée.

## Questions fréquentes

### Q : Combien coûte cette fonctionnalité ?

**R :** Les frais sont progressifs : **0,03 BNB par adresse** jusqu’à 10 adresses, puis **0,005 BNB par adresse** au-delà, payés en une fois par le premier portefeuille. Les frais de création, les montants d’achat et le gas de chaque portefeuille sont facturés en plus.

### Q : De combien de BNB faut-il disposer ?

**R :** Le premier portefeuille doit couvrir « l’ensemble des frais de service + les frais de création + son propre montant d’achat + le gas » ; chaque autre portefeuille doit disposer de « son montant d’achat + environ 0,001 BNB de gas ». Le « Total des frais de service » et le « Total des achats » affichés sur la page permettent de vérifier directement.

### Q : Pourquoi le message « simulation échouée » apparaît-il ?

**R :** Le plus souvent, un portefeuille manque de BNB, le solde du token de base est insuffisant ou la répartition de la taxe ne fait pas 100 %. La page indique quelle transaction a échoué ; complétez ce qui manque et réessayez, la phase de simulation ne coûte rien.

### Q : Où voir le token après la création ?

**R :** La page affiche l’adresse du contrat du token, que vous pouvez copier dans Four.meme ou dans un explorateur de blocs. Lorsque la courbe de bonding de Four.meme atteint 100 %, le token migre vers PancakeSwap ; les règles exactes sont celles de Four.meme.

### Q : Faut-il choisir un token standard ou un token avec taxe ?

**R :** Si vous n’avez pas besoin de taxe, laissez « Activer la taxe » décoché ; activez-la seulement si vous voulez du marketing, des dividendes, du burn ou un retour à la liquidité. La somme des quatre parts doit faire 100 %.

### Q : Les clés privées sont-elles en sécurité ?

**R :** Les clés privées ne sont signées que localement dans le navigateur et ne sont jamais envoyées à un serveur. Utilisez un portefeuille neuf dédié, remplacez-le rapidement après la création et n’opérez jamais depuis un portefeuille qui stocke vos actifs à long terme.

## Se connecter à GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Le prix des actifs virtuels est très volatil ; négocier des actifs virtuels comporte un risque important. **Investissez avec prudence.**
