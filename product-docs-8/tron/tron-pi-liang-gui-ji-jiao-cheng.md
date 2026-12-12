# Collecte groupée sur Tron

**[Ouvrir l'outil](https://tron.gtokentool.com/collect)** <!-- tool-cta -->

L’outil de collecte groupée de GTokenTool rassemble les TRX ou tokens TRC-20 détenus sur plusieurs portefeuilles vers une seule adresse : collez les clés privées des portefeuilles sources, définissez la destination et le montant, puis l’outil signe et envoie chaque transaction.

Les frais de service sont de **2 TRX par adresse collectée** ; l’énergie réseau est facturée en plus. Si une adresse source n’a pas d’énergie, l’outil en loue d’abord **65,000** avant l’envoi. Les clés privées ne servent qu’à la signature locale, dans la mémoire de cette page.

## Tutoriel vidéo

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Prérequis

1. Une adresse de destination pour recevoir les actifs.
2. La liste des clés privées des portefeuilles sources, une par ligne ; n’utilisez que des portefeuilles temporaires dédiés à la collecte, jamais la clé privée de votre portefeuille principal.
3. Chaque portefeuille source paie lui-même les frais de réseau ; les adresses dont le solde ne couvre pas les frais de service sont signalées comme anomalies.
4. Pour collecter un TRC-20, préparez l’adresse du contrat du token ; pour collecter du TRX, laissez le champ vide.

## Étapes

### 1. Ouvrir la page de collecte

Ouvrez la page : [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect)

La collecte groupée ne demande pas de connecter votre portefeuille principal : les actifs viennent des clés privées collées plus bas, et l’adresse de destination se saisit à part.

### 2. Définir la destination

* **Adresse du contrat du token** : laissée vide, vous collectez du TRX ; renseignée avec une adresse de contrat TRC-20, vous collectez ce token. La collecte d’un TRC-20 ne vide pas le TRX du portefeuille au passage.
* **Collecter vers** : l’adresse qui recevra les actifs, vers laquelle tous les portefeuilles sources seront transférés.
* **Montant par portefeuille** : laissé vide, l’outil collecte **la totalité du solde** de l’actif ; vous pouvez aussi saisir un montant fixe.

Pour une collecte de TRX, les frais de service et les frais de bande passante sont prélevés sur le portefeuille source.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Définir la destination"><figcaption><p>Renseignez l’adresse de collecte et le montant par portefeuille</p></figcaption></figure>

### 3. Importer les portefeuilles sources

Collez les clés privées dans le champ prévu, une par ligne ; la virgule et l’espace sont aussi acceptés comme séparateurs.

Les clés privées ne servent qu’à signer localement, dans la mémoire de cette page : elles ne sont ni envoyées, ni écrites dans le stockage du navigateur, ni transmises à un serveur. N’indiquez que des portefeuilles temporaires dédiés à la collecte, jamais la clé privée de votre portefeuille principal.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Importer les portefeuilles sources"><figcaption><p>Une clé privée par ligne ; la signature reste locale</p></figcaption></figure>

### 4. Vérifier les frais et les adresses en anomalie

* **Frais de service** : 2 TRX par adresse collectée, totalisés au préalable sur la page.
* **Énergie réseau** : facturée en plus. Si une adresse source n’a pas d’énergie, l’outil loue d’abord 65,000 d’énergie avant l’envoi ; pour une collecte de TRX, ce coût est prélevé sur le portefeuille source.

Les adresses dont le solde ne couvre pas les frais de service sont d’abord signalées comme anomalies : aucune signature n’est envoyée pour elles.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Vérifier les frais"><figcaption><p>Vérifiez les 2 TRX de frais par adresse, puis cliquez sur « Lancer la collecte »</p></figcaption></figure>

### 5. Lancer la collecte

Cliquez sur « Lancer la collecte » et confirmez comme indiqué. Les transactions partent par paquets de 5 ; la lecture des soldes traite 4 adresses en parallèle.

Si « Montant par portefeuille » reste vide, tout le solde est transféré ; avec un montant fixe, chaque portefeuille source ne transfère que ce montant et garde le reste.

{% hint style="warning" %}
Sans montant indiqué, l’outil vide entièrement les portefeuilles. À la première utilisation, faites un essai avec un petit portefeuille pour vérifier que l’adresse de destination et les montants sont corrects, puis traitez la liste complète.
{% endhint %}

## Résultat et points importants

* Les frais de service sont de 2 TRX par adresse collectée, l’énergie réseau étant facturée en plus.
* Collecter un TRC-20 ne vide pas le TRX du portefeuille ; collecter du TRX prélève les frais de service et les frais de bande passante.
* Un champ « Montant par portefeuille » vide signifie tout le solde ; avec un montant fixe, le reste demeure sur le portefeuille d’origine.
* Si une adresse source n’a pas d’énergie, 65,000 d’énergie sont loués d’abord ; pour une collecte de TRX, ce coût est déduit du portefeuille source.
* Les clés privées ne servent qu’à la signature, dans la mémoire de cette page : elles ne sont jamais envoyées à un serveur ni écrites dans le stockage du navigateur.

## Questions fréquentes

### Q : Les clés privées sont-elles envoyées à un serveur ?

**R :** Non. Elles n’existent que dans la mémoire de la page ; les transactions sont construites et signées dans le navigateur, et seule la transaction signée est diffusée.

### Q : Pourquoi commencer par une petite adresse ?

**R :** La collecte transfère de vrais actifs à partir des clés privées que vous collez. Un essai avec une petite adresse permet de vérifier l’adresse de destination et les montants avant de traiter toute la liste.

### Q : À quoi correspondent les 2 TRX ?

**R :** Ce sont les frais de service pour la collecte d’une adresse. L’énergie réseau nécessaire au transfert est facturée séparément et louée à la volée si l’adresse source n’en a pas.

### Q : Peut-on laisser un peu de solde sur les portefeuilles ?

**R :** Oui. Indiquez un montant fixe dans « Montant par portefeuille » : le reste demeure sur le portefeuille d’origine.

### Q : La collecte d’un TRC-20 emporte-t-elle aussi les TRX ?

**R :** Non. Collecter un TRC-20 ne transfère que ce token ; seuls les TRX sont prélevés lors d’une collecte de TRX.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
