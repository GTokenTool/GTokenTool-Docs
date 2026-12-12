---
description: "Consulter les informations d’un token, transférer, émettre des tokens supplémentaires, brûler, mettre à jour les métadonnées et renoncer à la propriété."
---

# Gestion des tokens TON (consulter, transférer, émettre, brûler, renoncer à la propriété)

**[Ouvrir l'outil](https://ton.gtokentool.com/management)** <!-- tool-cta -->

La page de gestion des tokens liste les Jetton détenus ou gérés par votre portefeuille ; la fiche du token affiche le solde, l’offre totale, l’administrateur et les métadonnées. Elle propose aussi le transfert, l’émission supplémentaire, le burn, la mise à jour des métadonnées et la renonciation à la propriété ; l’émission supplémentaire et la renonciation à la propriété sont facturées 2 TON de frais de service, gas en plus.

## Prérequis

1. Un portefeuille Tonkeeper ([tutoriel d’installation du portefeuille Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Un portefeuille détenant ou gérant le token visé ; la simple consultation des informations ne nécessite pas de connexion.
3. Le nom, le symbole ou l’adresse du contrat principal Jetton du token visé.
4. L’émission supplémentaire et la renonciation à la propriété coûtent 2 TON chacune ; le transfert, le burn et la mise à jour des métadonnées ne coûtent que le gas on-chain, selon la page de confirmation du portefeuille.

## Étapes

### 1. Ouvrir la gestion des tokens et connecter le portefeuille

Ouvrez la page : [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

Cliquez sur « Connecter le portefeuille » en haut à droite, choisissez Tonkeeper et confirmez. Une fois connecté, la page liste les Jetton détenus ou gérés par le portefeuille.

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="Gestion des tokens"><figcaption><p>Gestion des tokens : liste, recherche et ouverture d’un token</p></figcaption></figure>

### 2. Trouver le token

* **Depuis la liste :** après connexion, trouvez le token dans la « Liste des tokens » par nom, symbole ou solde, puis cliquez pour ouvrir sa fiche.
* **Par adresse :** collez l’adresse du contrat principal Jetton dans le champ de recherche et cliquez sur « Ouvrir » ; la consultation ne nécessite pas de connexion.

### 3. Consulter les informations du token

La fiche affiche le nom, le symbole, l’offre totale, le nombre d’adresses détentrices, les décimales, l’adresse de l’administrateur et l’état des métadonnées. L’administrateur voit également les entrées « Émettre », « Modifier le token » et « Renoncer à la propriété » ; la carte « Mon portefeuille » à droite permet de transférer directement.

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="Fiche du token"><figcaption><p>Cadre rouge : émettre, modifier le token, renoncer à la propriété</p></figcaption></figure>

### 4. Transférer

Dans la carte « Mon portefeuille » à droite, renseignez :

* **Adresse du portefeuille destinataire** : une adresse TON existe en plusieurs versions, vérifiez l’adresse complète ;
* **Montant** : dans l’unité de précision du token ; la page affiche le solde disponible.

Cliquez sur « Transférer » et confirmez la transaction dans Tonkeeper. Le transfert ne coûte que le gas on-chain, sans frais supplémentaires de la plateforme.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Transfert de token"><figcaption><p>Cadre rouge : adresse du destinataire et montant, puis « Transférer »</p></figcaption></figure>

### 5. Opérations réservées à l’administrateur

La fiche affiche les actions selon les droits du portefeuille connecté. Si vous n’êtes pas administrateur, l’émission, la modification du token et la renonciation à la propriété n’apparaissent pas.

#### Émettre des tokens supplémentaires

Cliquez sur « Émettre » en haut et saisissez la quantité à ajouter : la page indique 2 TON de frais de service, gas en plus. Après « Soumettre » et confirmation dans le portefeuille, l’offre totale augmente.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Émission de tokens"><figcaption><p>Émission : saisissez la quantité, 2 TON de frais de service</p></figcaption></figure>

#### Mettre à jour les métadonnées

Cliquez sur « Modifier le token » pour remplacer le logo et modifier le nom complet, le symbole et la description. Après vérification, cliquez sur « Enregistrer » et confirmez la transaction dans le portefeuille.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Modifier le token"><figcaption><p>Modifier le token : remplacer le logo, changer le nom / symbole / description</p></figcaption></figure>

#### Renoncer à la propriété

Cliquez sur « Renoncer à la propriété » à côté de l’adresse de l’administrateur : la fenêtre liste les actions impossibles après renonciation — modifier le logo, émettre de nouveaux tokens, changer le nom et la description. Confirmez avec « Renoncer » : 2 TON de frais de service, gas en plus, opération irréversible.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Renonciation à la propriété"><figcaption><p>Renoncer à la propriété : aucune annulation possible après confirmation</p></figcaption></figure>

#### Brûler des tokens

Le burn réduit l’offre de tokens et ne coûte que le gas on-chain ; vérifiez la quantité et le contrat du token avant de signer.

## Résultat et points importants

* Après un transfert ou une opération réussie, le solde, l’offre totale et le statut de l’administrateur se mettent à jour sur la fiche du token ; vous pouvez aussi vérifier la transaction dans l’explorateur de blocs TON.
* L’émission supplémentaire et la renonciation à la propriété coûtent 2 TON chacune ; les autres opérations ne coûtent que le gas on-chain, selon la page de confirmation du portefeuille.
* Après renonciation, l’administrateur affiche « Propriété abandonnée » : plus aucune émission, modification ou récupération des droits n’est possible.
* Le transfert, le burn et la renonciation sont irréversibles : vérifiez l’adresse, la quantité et le contrat du token avant de signer.

## Questions fréquentes

### Q : Mon token n’apparaît pas sur la page de gestion ?

**R :** Vérifiez que le portefeuille connecté est bien celui qui a créé ou détient ce token ; vous pouvez aussi coller l’adresse du contrat principal Jetton et cliquer sur « Ouvrir » pour accéder à la fiche.

### Q : Combien coûtent l’émission supplémentaire et la renonciation à la propriété ?

**R :** 2 TON de frais de service chacune, plus le gas on-chain, selon le montant affiché sur la page de confirmation du portefeuille.

### Q : Peut-on encore modifier le token après avoir renoncé à la propriété ?

**R :** Non. La renonciation est irréversible : plus aucune émission ni modification du nom, du symbole, de la description et du logo n’est possible.

### Q : Le transfert est-il facturé ?

**R :** Non, la plateforme ne facture rien : seul le gas on-chain est à payer. Vérifiez l’adresse du destinataire et la quantité, puis confirmez dans le portefeuille.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoignez le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [Abonnez-vous à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et investir ou trader ces actifs comporte un risque majeur. **Investissez avec prudence.**
