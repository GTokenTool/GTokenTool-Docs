---
description: "Générer des portefeuilles Sui par lots : adresses et clés privées créées en local, export Excel pour la sauvegarde."
---

# Guide : créer des portefeuilles Sui par lots

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/walletManagement/batchCreateWallet)** <!-- tool-cta -->

Créer plusieurs portefeuilles Sui à la main prend beaucoup de temps, en particulier la sauvegarde des phrases de récupération. L’outil de création de portefeuilles par lots de GTokenTool se contente d’un nombre : il génère les adresses et les clés privées directement dans le navigateur et les exporte dans un tableau Excel, prêt à être importé dans les outils d’envoi par lots ou de market making.

La génération se fait entièrement dans le navigateur, sans passer par un serveur, et elle est gratuite.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Un ordinateur de confiance ; idéalement, coupez la connexion réseau avant la génération.
2. Accédez à [https://sui.gtokentool.com](https://sui.gtokentool.com/) avec un navigateur courant comme Chrome ou Edge.
3. L’outil ne demande aucune connexion de portefeuille et ne consomme pas de SUI.
4. Après la génération, exportez immédiatement le fichier Excel et sauvegardez les clés privées hors ligne : les portefeuilles non exportés sont perdus dès que la page est actualisée.

## Étapes

### 1. Ouvrez la page de création de portefeuilles par lots

Ouvrez : [https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-form.png" alt="Page de création de portefeuilles par lots"><figcaption><p>Création par lots : saisissez le nombre de portefeuilles</p></figcaption></figure>

### 2. Saisissez le nombre et générez les portefeuilles

Indiquez le nombre de portefeuilles à créer et cliquez sur « Générer les portefeuilles ». Le navigateur génère les adresses et les clés privées localement et les affiche dans le tableau ci-dessous.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-generated.png" alt="Résultat de la génération"><figcaption><p>Génération : liste des adresses et des clés privées</p></figcaption></figure>

### 3. Exportez le fichier Excel et sauvegardez-le

Cliquez sur « Exporter en Excel » pour enregistrer les adresses et les clés privées en local. Sauvegardez le fichier hors ligne et ne le déposez pas sur un cloud ni dans une messagerie.

## Résultat et points importants

* La génération de portefeuilles par lots est un service gratuit : **aucuns frais** ne sont facturés.
* Les clés privées ne servent qu’à la génération et aux imports ultérieurs ; l’opération se déroule dans le navigateur et la plateforme ne les conserve pas.
* Utilisez ces portefeuilles comme portefeuilles temporaires et n’y stockez pas vos actifs principaux.
* Après actualisation ou fermeture de la page, les portefeuilles non exportés sont irrécupérables : exportez-les en priorité.
* Après import dans l’envoi par lots ou le bot de capitalisation, commencez par un petit test.

## Questions fréquentes

### Q : Les portefeuilles sont-ils générés en local ?

**R :** Oui. Les adresses et les clés privées sont générées par le navigateur, sans passer par un serveur. Travaillez si possible hors ligne et sur un appareil de confiance.

### Q : Dans quel format les clés privées sont-elles exportées ?

**R :** Le tableau contient deux colonnes, l’adresse du portefeuille et la clé privée en Base64, directement importables dans les outils par lots de la plateforme.

### Q : La génération de portefeuilles par lots est-elle sûre ?

**R :** La génération se fait localement et la plateforme ne conserve pas les clés privées ; le risque tient surtout à l’environnement de l’appareil et à la garde des clés. Utilisez un appareil dédié, exportez rapidement le fichier et conservez-le hors ligne, sans capture d’écran ni transfert des clés.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les dernières annonces](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou opération promotionnelle présenté sur sa plateforme. Le prix des actifs virtuels est extrêmement volatil ; investir et négocier des actifs virtuels comporte des risques majeurs. **Investissez avec prudence.**
