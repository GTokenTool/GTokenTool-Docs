---
description: "Envoyez les tokens LP à l’adresse de burn pour détruire définitivement cette part de liquidité."
---

# Brûler la liquidité sur TON

**[Ouvrir l'outil](https://ton.gtokentool.com/fluidity/burn)** <!-- tool-cta -->

L’outil de burn de liquidité envoie les tokens LP STON.fi détenus par votre portefeuille à l’adresse de burn, les retirant définitivement de la circulation. Une fois détruits, plus personne ne peut racheter ces LP et la liquidité correspondante reste verrouillée dans le pool pour toujours : c’est une opération **irréversible**.

Les frais de service sont de **2 TON par opération et par portefeuille**, gas on-chain en plus ; vous pouvez connecter un portefeuille ou importer une clé privée ou une phrase de récupération pour signer localement.

## Prérequis

1. Un portefeuille détenant des LP, ou la clé privée / phrase de récupération à importer.
2. Confirmer que cette part de LP n’aura plus besoin d’être retirée : le burn est irréversible.
3. Frais de service 2 TON par opération et par portefeuille, gas on-chain en plus.
4. Il est conseillé de commencer par une petite quantité de LP, pour valider l’opération et les messages affichés par la page.

## Étapes

### 1. Ouvrir la page de burn de liquidité

Ouvrez la page : [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

En haut de page, choisissez le mode d’opération :

* **Opération par portefeuille** : utilisez le portefeuille connecté, une signature par étape ;
* **Opération par clé privée** : importez une clé privée ou une phrase de récupération et signez localement.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="Burn de liquidité"><figcaption><p>Page de burn de liquidité</p></figcaption></figure>

### 2. Trouver et sélectionner la position LP

Après avoir connecté ou importé un portefeuille, cliquez sur « Actualiser » : la page liste dans « Ma liquidité » les pools détenus par l’adresse, le solde de LP et la part. Vérifiez le pool, puis cliquez sur « Sélectionner ».

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="Position LP"><figcaption><p>Cadre rouge : sélectionnez la position LP à brûler</p></figcaption></figure>

### 3. Saisir la quantité et confirmer le caractère irréversible

Choisissez 25 %, 50 %, 75 % ou 100 %, ou saisissez une quantité de LP personnalisée. La page affiche les LP concernés, la valeur définitivement verrouillée et le rappel « le burn envoie les LP à l’adresse de burn, personne ne pourra les récupérer ».

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Quantité à brûler"><figcaption><p>Cadre rouge : choisissez 100 % ou saisissez une quantité ; en dessous, le rappel d’irréversibilité</p></figcaption></figure>

### 4. Signer le burn

Après avoir vérifié le pool, la quantité de LP et le rappel sur les pertes impermanentes, cliquez sur « Brûler les LP depuis N portefeuille(s) » et confirmez la transaction dans le portefeuille. Vérifiez ensuite dans l’explorateur de blocs TON : le solde de LP a diminué.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Bouton de burn"><figcaption><p>Cadre rouge : après vérification, cliquez sur « Brûler les LP depuis 1 portefeuille »</p></figcaption></figure>

## Résultat et points importants

* Après une transaction réussie, les tokens LP sont envoyés à l’adresse de burn : cette part de liquidité reste définitivement dans le pool et ne peut plus être retirée.
* Frais de service 2 TON par opération et par portefeuille, gas on-chain en plus ; avec plusieurs portefeuilles, chacun signe et est facturé séparément.
* Le burn ne détruit pas les tokens du pool : il détruit le certificat LP correspondant. Les actifs du pool restent présents, mais cette part est abandonnée pour toujours.
* Le burn est irréversible : avant de signer, vérifiez le pool, la quantité de LP et l’impact sur le projet.

## Questions fréquentes

### Q : Le burn des LP détruit-il les tokens du pool ?

**R :** Non. Les tokens restent dans le pool, mais le certificat LP de cette part est détruit définitivement : cette liquidité ne peut donc plus être retirée.

### Q : Peut-on revenir en arrière après un burn ?

**R :** Non. Les LP sont envoyés à l’adresse de burn et personne ne peut les récupérer ; l’opération est irréversible.

### Q : Quelle différence entre brûler et retirer la liquidité ?

**R :** Retirer la liquidité détruit les LP et récupère les deux actifs ; brûler la liquidité détruit seulement les LP et verrouille définitivement la liquidité correspondante dans le pool.

### Q : Quels sont les frais de burn ?

**R :** 2 TON de frais de service par opération et par portefeuille, plus le gas on-chain, selon le montant affiché sur la page de confirmation du portefeuille.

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
