---
description: "Verrouiller la liquidité sur Sui : envoyer les tokens LP vers l’adresse black hole pour un verrouillage définitif."
---

# Guide : verrouiller la liquidité sur Sui

Verrouiller la liquidité consiste à envoyer les tokens LP du pool vers une adresse black hole, de sorte que personne ne puisse les récupérer ensuite : c’est la preuve, pour la communauté, que la liquidité ne sera pas retirée. Ce guide utilise l’envoi direct depuis le portefeuille ; avant de commencer, vérifiez le réseau et assurez-vous que le solde couvre le gas.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le portefeuille Sui Wallet (désormais Slush) et sauvegardez-le : [Guide d’installation et d’utilisation de Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Les tokens LP à verrouiller doivent être présents dans le portefeuille (ce sont les tokens reçus après l’ajout de liquidité).
3. Prévoyez assez de SUI dans le portefeuille pour payer le gas.
4. Vérifiez l’adresse black hole : `0x0000000000000000000000000000000000000000000000000000000000000000`

## Étapes

### 1. Ouvrez le portefeuille et choisissez l’envoi

Ouvrez le portefeuille, cliquez sur `send` et repérez les tokens LP reçus après l’ajout de liquidité.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Sélectionnez les tokens LP à envoyer

Sélectionnez les tokens LP à verrouiller, puis cliquez sur `Next Step`.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Saisissez l’adresse black hole

Dans le champ de l’adresse du destinataire, saisissez l’adresse black hole (voir les prérequis), puis cliquez sur `Next Step`.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Choisissez la quantité et confirmez

Sélectionnez la quantité à envoyer (soit la proportion de liquidité verrouillée), cliquez sur `confirm` et confirmez la transaction dans le portefeuille.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Attention : cette opération est irréversible.** Les tokens LP envoyés à l’adresse black hole ne pourront jamais être récupérés.
{% endhint %}

## Résultat et points importants

* Une fois la transaction confirmée, les tokens LP arrivent sur l’adresse black hole et la liquidité est verrouillée définitivement.
* Le verrouillage est **irréversible** : vérifiez le token et la quantité avant de signer.
* L’adresse black hole est une adresse composée uniquement de zéros, qu’aucune clé privée ne contrôle ; vérifiez-la soigneusement.
* Le verrouillage ne change que la propriété des tokens LP, pas le fonctionnement des échanges dans le pool.

## Questions fréquentes

### Q : Peut-on déverrouiller après le verrouillage ?

**R :** Non. L’adresse black hole n’a pas de clé privée correspondante : les tokens envoyés sont définitivement irrécupérables.

### Q : Comment contrôler la proportion verrouillée ?

**R :** Par la quantité envoyée : envoyer tous les tokens LP revient à un verrouillage à 100 %, en envoyer une partie verrouille la proportion correspondante.

### Q : Le pool reste-t-il utilisable après le verrouillage ?

**R :** Oui. Le verrouillage empêche seulement le retrait des tokens LP ; il n’affecte pas les échanges normaux dans le pool.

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
