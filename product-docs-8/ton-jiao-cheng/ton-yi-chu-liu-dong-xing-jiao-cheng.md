---
description: "Retirez de la liquidité d’un pool STON.fi et récupérez les deux actifs au prorata de votre part de LP."
---

# Retirer la liquidité sur TON

**[Ouvrir l'outil](https://ton.gtokentool.com/fluidity/remove)** <!-- tool-cta -->

L’outil de retrait de liquidité sert à sortir de la liquidité d’un pool STON.fi : sélectionnez la position LP détenue par votre portefeuille, définissez la part à retirer, et après confirmation le pool vous rend le token de base et le token de cotation au prorata de votre part de LP. L’outil fonctionne avec un seul portefeuille comme avec plusieurs portefeuilles importés pour retirer en lot.

Les frais de service sont de **2 TON par opération et par portefeuille**, gas on-chain en plus.

## Prérequis

1. Un portefeuille détenant des LP, ou la clé privée / phrase de récupération à importer.
2. Identifier le pool et la quantité de LP à retirer ; les LP sont visibles dans la liste des tokens ou sur STON.fi.
3. Frais de service 2 TON par opération et par portefeuille, gas on-chain en plus.
4. Le retrait rend les deux actifs selon l’état du pool au moment de l’exécution on-chain ; les montants réels peuvent différer légèrement de l’aperçu.

## Étapes

### 1. Ouvrir la page de retrait de liquidité

Ouvrez la page : [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

En haut de page, choisissez le mode d’opération :

* **Opération par portefeuille** : utilisez le portefeuille connecté, une signature par étape et par portefeuille ;
* **Opération par clé privée** : importez une clé privée ou une phrase de récupération et signez localement, pratique pour retirer depuis plusieurs portefeuilles.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="Retrait de liquidité"><figcaption><p>Page de retrait de liquidité</p></figcaption></figure>

### 2. Trouver et sélectionner la position LP

Après avoir connecté ou importé un portefeuille, cliquez sur « Actualiser » : la page liste dans « Ma liquidité » les pools détenus par l’adresse, le solde de LP, la part de LP et l’estimation. Vérifiez le pool, puis cliquez sur « Sélectionner ».

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="Position LP"><figcaption><p>Cadre rouge : sélectionnez la position LP à retirer</p></figcaption></figure>

### 3. Définir la part à retirer

Choisissez **25 %, 50 %, 75 % ou 100 %**, ou saisissez une quantité de LP personnalisée. La page affiche les quantités estimées de token de base et de token de cotation qui vous seront rendues.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Part à retirer"><figcaption><p>Cadre rouge : choisissez 100 % ou saisissez une part personnalisée</p></figcaption></figure>

### 4. Signer et vérifier

Cliquez sur « Retirer depuis N portefeuille(s) » et confirmez la transaction dans le portefeuille. Vérifiez ensuite les soldes des deux tokens dans le portefeuille et contrôlez le résultat de la transaction dans l’explorateur de blocs TON.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Bouton de retrait"><figcaption><p>Cadre rouge : après vérification, cliquez sur « Retirer depuis 1 portefeuille »</p></figcaption></figure>

## Résultat et points importants

* Après confirmation dans le portefeuille, les LP sont détruits et le pool rend les deux actifs selon ses réserves actuelles et votre part de LP : le retrait est terminé.
* Frais de service 2 TON par opération et par portefeuille, gas on-chain en plus ; avec plusieurs portefeuilles, chacun signe et est facturé séparément.
* Les montants réellement rendus dépendent de l’état du pool au moment de l’exécution on-chain et peuvent différer légèrement de l’aperçu, pertes impermanentes comprises.
* Le retrait est irréversible : vérifiez le pool, la quantité de LP et la part retirée avant de signer.

## Questions fréquentes

### Q : Le retrait rend-il les deux tokens ?

**R :** Oui. Après destruction des LP, le pool rend le token de base et le token de cotation selon ses réserves actuelles et votre part ; les montants réels dépendent du résultat on-chain.

### Q : Le retrait présente-t-il un risque de prix supplémentaire ?

**R :** Oui. Le ratio du pool évolue avec les échanges et le retrait se règle au ratio du moment, pertes impermanentes possibles ; l’aperçu n’est qu’une estimation.

### Q : Comment retirer depuis plusieurs portefeuilles ?

**R :** Passez en « Opération par clé privée », importez les clés privées ou phrases de récupération des portefeuilles, choisissez la part à retirer et signez l’un après l’autre ; chaque portefeuille est facturé séparément.

### Q : Quels sont les frais de retrait ?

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
