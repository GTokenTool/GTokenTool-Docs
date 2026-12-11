---
description: "Installez le portefeuille MetaMask depuis le site officiel, créez ou importez un portefeuille, sauvegardez votre phrase de récupération et ajoutez le réseau BNB Chain."
---

# Installer le portefeuille MetaMask

MetaMask est un portefeuille sous forme d’extension de navigateur, compatible Chrome, Edge, Brave et Firefox ; il existe aussi en application mobile. Votre clé privée et votre phrase de récupération restent stockées uniquement sur vos appareils : GTokenTool ne les conserve pas et ne peut pas les conserver à votre place.

Ce guide décrit une installation complète sur navigateur de bureau, puis l’ajout du réseau **BNB Chain** ; les points spécifiques à l’application mobile sont regroupés en fin de page.

## Tutoriel vidéo

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## Prérequis

1. Un ordinateur avec Chrome, Edge, Brave ou Firefox installé.
2. Environ 10 minutes, et un endroit **hors ligne** pour noter votre phrase de récupération (un papier et un stylo suffisent).
3. Un peu de BNB pour payer le gas des opérations on-chain à venir (l’installation du portefeuille elle-même est gratuite).

{% hint style="warning" %}
Installez MetaMask uniquement depuis le site officiel `metamask.io` ou depuis la boutique officielle de votre navigateur. Des extensions frauduleuses portant le même nom circulent dans les résultats de recherche : avant d’installer, vérifiez que l’éditeur est bien **metamask.io**.
{% endhint %}

## Étapes

### 1. Installer l’extension de navigateur

Ouvrez la [page de téléchargement du site officiel MetaMask](https://metamask.io/download/) et choisissez votre navigateur ; vous pouvez aussi rechercher directement **MetaMask** dans le Chrome Web Store.

Repérez le logo du renard et l’éditeur `metamask.io`, puis cliquez sur « Add to Chrome » → « Ajouter l’extension ». Une fois l’installation terminée, épinglez l’icône dans la barre d’outils du navigateur pour l’ouvrir plus facilement la prochaine fois.

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Recherchez MetaMask dans le Chrome Web Store et vérifiez l’éditeur metamask.io</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>Cliquez sur « Add to Chrome » pour installer l’extension</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>Dans la fenêtre du navigateur, cliquez sur « Ajouter l’extension »</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>Une fois l’installation terminée, épinglez l’icône MetaMask dans la barre d’outils</p></figcaption></figure>

### 2. Créer un nouveau portefeuille ou en importer un

À la première ouverture de MetaMask, choisissez :

* **Créer un nouveau portefeuille** : génère un portefeuille entièrement neuf, idéal pour une première utilisation.
* **Importer un portefeuille** : à choisir si vous avez déjà une phrase de récupération ou une clé privée ; saisissez les 12 mots demandés pour retrouver votre portefeuille existant.

Lors de la création d’un nouveau portefeuille, vous devez définir un **mot de passe de connexion**. Ce mot de passe sert uniquement à déverrouiller MetaMask sur cet appareil : ce n’est ni votre phrase de récupération, ni un mot de passe on-chain. En cas d’oubli, vous pouvez réimporter le portefeuille avec votre phrase de récupération.

### 3. Sauvegarder la phrase de récupération

Après la création, MetaMask affiche 12 mots en anglais : c’est votre **phrase de récupération (Secret Recovery Phrase)**. Elle constitue l’unique preuve de propriété de votre portefeuille :

* notez-la dans l’ordre sur papier et conservez-la dans un endroit accessible à vous seul ;
* ne faites pas de capture d’écran, ne l’enregistrez pas dans un cloud et ne l’envoyez pas dans une messagerie ;
* toute personne qui obtient ces 12 mots peut transférer l’intégralité des actifs du portefeuille ;
* cliquez sur les mots dans l’ordre demandé pour valider, puis accédez à l’accueil du portefeuille.

{% hint style="danger" %}
Si vous perdez votre phrase de récupération, le portefeuille et ses actifs sont définitivement inaccessibles ; si elle fuite, c’est comme si vous confiiez votre portefeuille à quelqu’un d’autre. Le support GTokenTool ne vous demandera jamais votre phrase de récupération ni votre clé privée.
{% endhint %}

### 4. Ajouter le réseau BNB Chain

Par défaut, MetaMask affiche le réseau Ethereum. Cliquez sur le sélecteur de réseau en haut du portefeuille et cherchez **Binance Smart Chain / BNB Chain** dans la liste :

* si « Ajouter » s’affiche, cliquez dessus, puis sur « Approuver » dans la fenêtre du portefeuille ;
* si le réseau est déjà activé, sélectionnez-le directement.

Une fois le réseau ajouté, basculez sur BNB Chain : votre adresse ne change pas, mais le solde s’affiche désormais en BNB.

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>Cliquez sur le sélecteur de réseau en haut du portefeuille</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>Cherchez Binance Smart Chain dans la liste et cliquez sur « Ajouter »</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>Vérifiez les informations du réseau dans la fenêtre du portefeuille et cliquez sur « Approuver »</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Basculez sur Binance Smart Chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>Après le changement, l’adresse reste identique et le solde s’affiche en BNB</p></figcaption></figure>

{% hint style="info" %}
Si BNB Chain n’apparaît pas dans la liste des réseaux, cliquez sur « Ajouter un réseau personnalisé » et renseignez :

* Nom du réseau : BNB Chain
* URL RPC : `https://bsc-dataseed.binance.org/`
* ID de chaîne : `56`
* Symbole de la devise : `BNB`
* Explorateur de blocs : `https://bscscan.com`

Enregistrez, puis basculez sur ce réseau.
{% endhint %}

### 5. Application mobile (facultatif)

Sur mobile, recherchez **MetaMask** dans l’App Store ou sur Google Play et vérifiez l’éditeur ; vous pouvez aussi scanner le QR code depuis la page de téléchargement du site officiel.

Téléphone et ordinateur peuvent partager le même portefeuille : sur mobile, choisissez « Importer un portefeuille » et saisissez la même série de 12 mots pour retrouver l’adresse et les actifs. N’importez jamais votre phrase de récupération sur le téléphone de quelqu’un d’autre ni sur un appareil auquel vous ne faites pas confiance.

## Résultat et points importants

* L’icône du renard apparaît dans la barre d’outils du navigateur, le réseau est passé sur **BNB Chain** et votre adresse commence par `0x`.
* Si vous retirez du BNB depuis une plateforme d’échange vers cette adresse, choisissez le réseau **BNB Chain (BEP-20)** : avec un autre réseau, les fonds risquent de ne jamais arriver.
* Conservez la phrase de récupération uniquement hors ligne ; en cas de doute sur une fuite, créez immédiatement un nouveau portefeuille et transférez-y vos actifs.
* L’installation du portefeuille est gratuite ; seules les opérations on-chain nécessitent du BNB pour le gas.

## Questions fréquentes

### Q : Je ne trouve pas l’icône du renard après l’installation ?

**R :** Cliquez sur l’icône des extensions en haut à droite du navigateur, repérez MetaMask dans la liste et cliquez sur le bouton d’épinglage à côté. Vous pouvez aussi ouvrir `chrome://extensions` pour vérifier que l’extension est activée.

### Q : J’ai oublié mon mot de passe de connexion, que faire ?

**R :** Ce mot de passe sert uniquement à déverrouiller le portefeuille sur cet appareil. Sur la page de connexion MetaMask, choisissez « Mot de passe oublié », réimportez le portefeuille avec votre phrase de récupération et définissez un nouveau mot de passe.

### Q : Peut-on récupérer un portefeuille après avoir perdu la phrase de récupération ?

**R :** Non. La phrase de récupération est l’unique preuve de propriété du portefeuille : ni MetaMask ni GTokenTool ne peuvent la retrouver. Sauvegardez-la impérativement hors ligne dès la création.

### Q : Pourquoi le portefeuille affiche-t-il 0 BNB ?

**R :** Un portefeuille neuf sans solde, c’est normal. Le solde apparaît après un transfert de BNB depuis une plateforme d’échange ou un autre portefeuille ; lors du transfert, choisissez bien le réseau BNB Chain.

### Q : Est-il obligatoire d’ajouter BNB Chain ?

**R :** C’est nécessaire pour utiliser les outils BSC de GTokenTool. Les versions récentes de MetaMask proposent parfois déjà BNB Chain dans la liste des réseaux : il suffit alors de le sélectionner ou de cliquer sur « Ajouter ».

### Q : Le portefeuille sur ordinateur et celui sur mobile sont-ils identiques ?

**R :** Importés avec la même phrase de récupération, il s’agit du même portefeuille et de la même adresse ; sans importation, ce sont deux portefeuilles distincts.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
