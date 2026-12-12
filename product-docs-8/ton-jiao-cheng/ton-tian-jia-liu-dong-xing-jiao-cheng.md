---
description: "Ajoutez de la liquidité à un pool STON.fi existant ; l’autre côté est ajusté automatiquement au ratio du pool."
---

# Ajouter de la liquidité sur TON

**[Ouvrir l'outil](https://ton.gtokentool.com/fluidity/add)** <!-- tool-cta -->

L’outil d’ajout de liquidité sert à alimenter un pool STON.fi **déjà existant** : choisissez la paire, saisissez la quantité d’un côté, la page ajuste automatiquement l’autre côté selon le ratio actuel du pool, et vous recevez des LP après confirmation. Parfait pour renforcer une position après la création du pool.

Les frais de service sont de **2 TON par opération et par portefeuille**, gas on-chain en plus ; vous pouvez connecter un portefeuille ou importer une clé privée ou une phrase de récupération pour signer localement.

## Prérequis

1. Un portefeuille Tonkeeper ([tutoriel d’installation du portefeuille Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), ou la clé privée / phrase de récupération à importer.
2. Le pool visé existe déjà et vous connaissez la paire à alimenter (par exemple TON / USD₮).
3. Le portefeuille contient du TON et le Jetton correspondant, avec des montants préparés selon le ratio du pool.
4. Frais de service 2 TON par opération et par portefeuille, gas on-chain en plus.

## Étapes

### 1. Ouvrir la page d’ajout de liquidité

Ouvrez la page : [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="Ajout de liquidité"><figcaption><p>Page d’ajout de liquidité</p></figcaption></figure>

### 2. Choisir la paire

Dans « Choisir la paire », confirmez le token de base et le token de cotation, puis sélectionnez le pool STON.fi correspondant.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="Choix de la paire"><figcaption><p>Cadre rouge : confirmez la paire TON / USD₮ ou autre</p></figcaption></figure>

### 3. Définir les montants

Dans « Définir les montants », saisissez la quantité d’un des deux côtés :

* **Calcul automatique** : saisissez un côté, l’autre est ajusté selon le ratio actuel du pool ;
* **Saisie manuelle** : remplissez les deux côtés ; si le ratio s’écarte beaucoup du pool, la page affiche un avertissement.

Après l’ajout, vous recevez des tokens LP proportionnellement à votre part.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="Définition des montants"><figcaption><p>Cadre rouge : saisissez un montant du côté TON ou USD₮</p></figcaption></figure>

### 4. Vérifier l’aperçu de la transaction

L’« Aperçu de la transaction » à droite affiche les quantités des deux côtés, les LP estimés, votre part de LP après l’ajout, le slippage, les frais de service et le gas réseau.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="Aperçu de la transaction"><figcaption><p>Aperçu : montants, LP estimés, slippage et frais de service</p></figcaption></figure>

### 5. Ajouter la liquidité

Cliquez sur « Ajouter la liquidité » et confirmez la transaction dans le portefeuille. Une fois la transaction confirmée on-chain, les LP arrivent dans votre portefeuille et les réserves des deux côtés du pool augmentent en conséquence.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="Bouton d’ajout de liquidité"><figcaption><p>Cadre rouge : connectez le portefeuille, puis cliquez sur « Ajouter la liquidité »</p></figcaption></figure>

## Résultat et points importants

* Après confirmation dans le portefeuille, l’affichage du succès de la transaction et du nombre de LP signifie que l’ajout est terminé ; vous pouvez vérifier sur STON.fi ou dans l’explorateur de blocs TON.
* Les actifs des deux côtés sont ajustés au ratio actuel du pool ; si vous ne remplissez qu’un côté, l’autre est calculé automatiquement.
* Frais de service 2 TON par opération et par portefeuille, gas on-chain en plus ; le détail exact figure sur la page et sur la page de confirmation du portefeuille.
* La valeur des LP évolue ensuite avec le ratio des actifs du pool, pertes impermanentes comprises ; les commissions perçues se reflètent dans la valeur des LP.

## Questions fréquentes

### Q : Les deux montants doivent-ils avoir la même valeur ?

**R :** La page ajuste l’autre côté selon le ratio actuel du pool pour garder des valeurs à peu près équivalentes ; en saisie manuelle, un écart important par rapport au ratio déclenche un avertissement.

### Q : Quels sont les frais d’ajout de liquidité ?

**R :** 2 TON de frais de service par opération et par portefeuille, plus le gas on-chain, selon le montant affiché sur la page de confirmation du portefeuille.

### Q : Comment retirer la liquidité ensuite ?

**R :** Utilisez le [tutoriel de retrait de liquidité sur TON](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng) : choisissez la position LP et la part à retirer pour récupérer les actifs des deux côtés.

### Q : D’où viennent les revenus ?

**R :** Des commissions d’échange du pool, qui se traduisent par la hausse de la valeur des tokens LP ; la page n’affiche pas de rendement journalier distinct.

### Q : Peut-on ajouter de la liquidité depuis plusieurs portefeuilles ?

**R :** Oui. La page accepte l’opération par portefeuille connecté et l’opération par clé privée ; avec plusieurs portefeuilles importés, chacun signe et est facturé séparément.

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
