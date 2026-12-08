---
description: >-
  Transfert en lot Solana : une seule signature pour envoyer des SOL ou des
  tokens SPL à plusieurs adresses.
icon: list
---

# Tutoriel de transfert en lot Solana

L’outil de transfert en lot de GTokenTool envoie des SOL ou des tokens SPL depuis **un portefeuille** vers plusieurs adresses : indiquez le token, collez ou importez destinataires et montants, confirmez, puis signez par lots. Utile pour airdrops, récompenses et financement multi-portefeuilles.

Frais plateforme : **0,004 SOL par transaction**. SOL : jusqu’à **19** adresses/tx ; SPL : jusqu’à **8**. Au-delà, découpage en plusieurs transactions et signatures.

## Tutoriel vidéo

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Les SOL ou tokens SPL à envoyer et la liste d’adresses destinataires.
3. Gardez assez de SOL : frais de service + frais réseau ; une nouvelle adresse qui reçoit des SOL nécessite aussi environ **0,001 SOL** de rent.
4. Choisissez le réseau **Mainnet (Main)**. Les captures de démo peuvent afficher 「Connect」 sans connexion réelle — connectez le portefeuille et utilisez le mainnet.

## Étapes

### 1. Ouvrir le transfert en lot et connecter le portefeuille

Ouvrez : [https://sol.gtokentool.com/fr/batchTool/batchTransfer](https://sol.gtokentool.com/fr/batchTool/batchTransfer)

En haut à droite, choisissez **Solana Mainnet**, puis cliquez sur 「Connect」. Une fois connecté, le panneau de confirmation affiche les soldes.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="Formulaire de transfert en lot (actif / destinataires / confirmation)"><figcaption><p>Formulaire de transfert en lot (actif / destinataires / confirmation)</p></figcaption></figure>

### 2. Choisir l’actif à envoyer

Dans 「Transférer l'actif」, collez l’adresse Mint du token ; **Laisser vide pour envoyer des SOL**. Le solde correspondant s’affiche. Tokens SPL Token-2022 avec frais pris en charge.

Une nouvelle adresse qui reçoit des SOL pour la première fois a besoin d’environ **0,001 SOL** de rent ; pour un envoi SOL vers une nouvelle adresse, visez plus de **0,002 SOL**.

### 3. Saisir adresses et montants

Dans l’éditeur 「Destinataire」, une ligne par destinataire :

```
adresse,montant
```

Vous pouvez aussi coller seulement les adresses, puis cliquer sur 「Remplir automatiquement le montant」.

* **Importer un fichier**: importer des adresses ou des listes `adresse,montant`
* **Effacer**: vider l’éditeur
* **+ Adresse aléatoire**: générer des adresses aléatoires d’exemple (remplacez-les avant l’envoi réel)

Déduplication avec affichage de 「Portefeuilles au total」. Le panneau 「Confirmer」 résume total, solde et nombre d’adresses.

### 4. Remplir les montants automatiquement (optionnel)

Cliquez sur 「Remplir automatiquement le montant」, puis choisissez :

* **Même montant pour tous**: le même montant pour toutes les adresses
* **Aléatoire dans la plage**: un montant aléatoire entre min et max pour chaque adresse

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="Remplissage auto : même montant"><figcaption><p>Remplissage auto : même montant</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="Remplissage auto : aléatoire dans la plage"><figcaption><p>Remplissage auto : aléatoire dans la plage</p></figcaption></figure>

### 5. Vérifier et envoyer

Vérifiez le résumé à droite, puis cliquez sur le bouton d’envoi à côté de 「Connect」. Approuvez chaque lot dans le portefeuille.

* SOL: jusqu’à 19 adresses par transaction
* SPL: jusqu’à 8 adresses par transaction

Au-delà de la limite, signez plusieurs fois. Le résultat s’affiche à la fin.

{% hint style="info" %}
Clés privées et signatures restent dans le navigateur ; la plateforme ne stocke pas votre clé privée. En cas de doute, utilisez un portefeuille neuf avec un petit solde.
{% endhint %}

## Résultats et notes

* Succès sur la page et vérification sur [Solscan](https://solscan.io) (hash ou destinataire) = lot on-chain.
* Frais et limites : ceux du bas de page (actuellement 0,004 SOL/tx ; SOL 19, SPL 8).
* Les nouveaux destinataires SOL paient du rent ; des montants trop faibles peuvent rendre l’adresse difficile à utiliser ensuite.

## FAQ

### Q : Chaque adresse peut-elle recevoir un montant différent ?

**A:** Oui. Saisissez `adresse,montant` par ligne, ou utilisez 「Aléatoire dans la plage」.

### Q : Comment importer les destinataires ?

**A:** Collez manuellement ou importez un fichier. Listes d’adresses seules ou `adresse,montant`.

### Q : Adresse et solde OK — pourquoi l’échec ?

**A:** Souvent le nœud ou le réseau. Changez de RPC, actualisez et réessayez ; vérifiez le SOL pour frais de service et réseau.

## Rejoindre GTokenTool

* **Telegram**: [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)**: [Suivre les actus](https://x.com/gtokentool)
* **Docs**: [Documentation GitBook](https://docs.gtokentool.com/)
* **GitHub**: [Dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [S’abonner sur YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou annuler cet avis à tout moment sans préavis.
>
> Informations fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion. Les prix sont très volatils et le risque est élevé. **Investissez avec prudence.**
