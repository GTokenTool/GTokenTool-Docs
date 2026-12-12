---
description: "Transfert relais sur Sui : une chaîne de nouveaux portefeuilles pour masquer le parcours des fonds on-chain."
---

# Guide : transfert relais sur Sui

**[Ouvrir l'outil](https://sui.gtokentool.com/fr/batchTool/batchTransfer/relay)** <!-- tool-cta -->

Le mode « transfert relais » de la distribution par lots GTokenTool fait transiter le SUI par **une chaîne de nouveaux portefeuilles** entre le portefeuille source et l’adresse de réception finale, afin d’éviter un lien direct entre ces deux adresses. Le relais ne concerne que le SUI, avec un nombre de sauts réglable de 1 à 500.

Les frais sont calculés selon le nombre d’adresses relais et de sauts (exemple affiché sur la page : environ 10 SUI pour 100 adresses relais), et chaque saut exige du gas réseau réservé ; le montant reçu est donc inférieur au montant saisi. L’estimation affichée sur la page fait foi.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Le portefeuille source (connecté) ou sa clé privée.
3. Assez de SUI : montant + frais de service + gas pour chaque saut.
4. L’adresse de réception finale.

## Étapes

### 1. Ouvrez la page du transfert relais

Transfert relais : [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

En haut à droite, vérifiez que le réseau est « Mainnet » ; vous pouvez aussi passer par « Ce module » à droite. La page se déroule en trois étapes : « génération → vérification → relais ».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connexion du portefeuille en haut à droite"><figcaption><p>En haut à droite, vérifiez Mainnet et cliquez sur « Connecter le wallet »</p></figcaption></figure>

### 2. Choisissez la source et le token

* **Source** : choisissez « Portefeuille » (portefeuille connecté) ou « Clé privée » ;
* **Token** : le relais ne prend en charge que le SUI.

### 3. Saisissez le montant et le nombre de sauts

* **Montant** : quantité envoyée au premier portefeuille relais ;
* **Nombre de sauts** : 10 / 50 / 100 / 200 / 500, ou une valeur personnalisée (1–500). Plus le nombre est élevé, plus l’opération est longue et coûteuse en gas.

### 4. Renseignez l’adresse de réception finale et consultez l’estimation

Saisissez l’adresse de réception finale (celle qui recevra le SUI restant) ; la page affiche une estimation :

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Paramètres du relais et estimation"><figcaption><p>Paramètres : source, montant, nombre de sauts, adresse de réception et estimation</p></figcaption></figure>

* **Frais de service** : selon le nombre d’adresses relais et de sauts ;
* **Déduction du gas** : selon le gas réellement consommé on-chain ;
* **Montant maximum reçu** : montant obtenu après déduction du gas réel à chaque relais.

### 5. Générez les adresses relais et procédez saut par saut

Cliquez sur « Générer les adresses relais » : le navigateur génère localement les portefeuilles relais. Avant de lancer le transfert, exportez et conservez soigneusement leurs clés privées ; signez ensuite saut par saut en suivant les indications de la page.

## Résultat et points importants

* Chaque saut déduit le gas réel : le montant finalement reçu est inférieur au montant saisi, d’autant plus que le nombre de sauts est élevé.
* Les portefeuilles relais sont générés localement : exportez et sauvegardez impérativement leurs clés privées avant de commencer, sinon ils seront irrécupérables.
* Les frais sont calculés selon le nombre d’adresses relais et de sauts (exemple affiché sur la page : environ 10 SUI pour 100 adresses relais) ; l’estimation de la page fait foi.
* Seul le SUI est pris en charge ; si le portefeuille source manque de fonds, l’opération peut échouer en cours de route.

## Questions fréquentes

### Q : Comment le relais est-il facturé ?

**R :** Selon le nombre d’adresses relais et de sauts (environ 10 SUI pour 100 adresses relais), avec du gas réseau réservé à chaque saut ; le montant reçu est donc inférieur au montant saisi.

### Q : Faut-il sauvegarder les clés privées des portefeuilles relais ?

**R :** Oui. Ils sont générés localement dans le navigateur : exportez et conservez leurs clés privées avant de lancer l’opération.

### Q : Peut-on modifier le nombre de sauts ?

**R :** Oui, de 1 à 500 sauts ; plus le nombre est élevé, plus l’opération est longue et coûteuse en gas.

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
