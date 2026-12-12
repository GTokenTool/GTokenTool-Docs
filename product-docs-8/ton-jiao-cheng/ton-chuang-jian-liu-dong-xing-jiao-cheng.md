---
description: "Créez un pool de liquidité pour un token TON sur STON.fi et fixez son prix initial."
---

# Créer de la liquidité sur TON

**[Ouvrir l'outil](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

L’outil de création de liquidité sert à créer une paire TON / Jetton sur STON.fi : choisissez le token, saisissez les quantités des deux côtés, le ratio du premier dépôt fixe le prix initial, puis, après confirmation, signez dans votre portefeuille pour créer le pool et recevoir des LP. Conçu pour la première ouverture d’un token après son émission.

Les frais de service sont de **2 TON par opération et par portefeuille**, gas on-chain en plus ; vous pouvez connecter un portefeuille ou importer une clé privée ou une phrase de récupération pour signer localement.

## Prérequis

1. Un portefeuille Tonkeeper ([tutoriel d’installation du portefeuille Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), ou la clé privée / phrase de récupération à importer.
2. Assez de TON et de Jetton à apparier dans le portefeuille, avec une valeur préparée de chaque côté selon votre prix d’ouverture.
3. L’adresse du contrat principal du Jetton visé.
4. Frais de service 2 TON par opération et par portefeuille, gas on-chain en plus ; l’import de plusieurs portefeuilles est facturé au nombre de portefeuilles.

## Étapes

### 1. Ouvrir la page de création de liquidité

Ouvrez la page : [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="Création de liquidité"><figcaption><p>Page de création de liquidité</p></figcaption></figure>

### 2. Préparer le portefeuille

* **Portefeuille connecté** : utilisez directement le portefeuille connecté en haut à droite, sans saisir de clé privée ;
* **Clé privée / phrase de récupération** : importez-la dans la zone portefeuille ; la clé ne sert qu’à la signature locale et n’est pas transmise.

Après l’import, la page affiche l’adresse du portefeuille et son solde en TON.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="Préparation du portefeuille"><figcaption><p>Connectez le portefeuille ou importez une clé privée / phrase de récupération ci-dessous</p></figcaption></figure>

### 3. Choisir le DEX

Dans « Choix du DEX », confirmez **STON.fi**. Seul STON.fi est pris en charge pour l’instant ; les autres DEX sont en cours d’intégration.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="Choix du DEX"><figcaption><p>Cadre rouge : sélectionnez STON.fi</p></figcaption></figure>

### 4. Définir Token A et Token B

* **Token A** : par défaut le TON natif ; saisissez la quantité de TON à placer dans le pool ;
* **Token B** : recherchez ou collez l’adresse du contrat principal Jetton, puis saisissez la quantité de tokens à placer ;
* la page calcule le **prix initial estimé** et les **LP estimés** à partir des quantités des deux côtés.

Le ratio du premier dépôt fixe le prix initial du pool. Par exemple, 100 TON et 10 000 tokens donnent un prix initial de 1 TON = 100 tokens.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Réglage de Token A et Token B"><figcaption><p>Cadre rouge : choisissez Token B, puis saisissez les quantités des deux côtés</p></figcaption></figure>

### 5. Vérifier le slippage et les frais

* **Slippage (%)** : 1 % par défaut ; les LP estimés sont réduits de ce pourcentage, ce qui donne le minimum reçu ;
* **Frais de service** : 2 TON par opération et par portefeuille, plus le gas on-chain ;
* vérifiez que le portefeuille contient assez de TON et de Jetton.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="Slippage et frais"><figcaption><p>Cadre rouge : slippage ; en dessous, le détail des frais de service</p></figcaption></figure>

### 6. Créer la liquidité

Cliquez sur « Créer la liquidité » et confirmez la transaction dans le portefeuille. Une fois la transaction confirmée on-chain, le pool apparaît sur STON.fi et les LP arrivent dans votre portefeuille.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="Bouton de création de liquidité"><figcaption><p>Cadre rouge : créer la liquidité ; le bouton s’active une fois le portefeuille connecté et le formulaire rempli</p></figcaption></figure>

## Résultat et points importants

* Après confirmation dans le portefeuille, l’affichage des informations du pool et du nombre de LP signifie que la création a réussi ; vous pouvez vérifier sur STON.fi ou dans l’explorateur de blocs TON.
* Le prix initial dépend du ratio du premier dépôt ; ensuite, l’ajout ou le retrait de liquidité et les échanges modifient le ratio du pool, mais pas le prix directement.
* Frais de service 2 TON par opération et par portefeuille, gas on-chain en plus ; l’import de plusieurs portefeuilles est facturé au nombre de portefeuilles.
* Vérifiez l’adresse du contrat et les quantités avant de créer : les actifs du pool sont ensuite verrouillés au prorata, et leur retrait passe par une opération de retrait de liquidité.

## Questions fréquentes

### Q : Comment le prix initial est-il fixé ?

**R :** Par le ratio des deux quantités du premier dépôt. 100 TON et 10 000 tokens donnent un prix initial de 1 TON = 100 tokens.

### Q : Combien coûte la création d’un pool ?

**R :** 2 TON de frais de service par opération et par portefeuille, plus le gas on-chain, selon le montant affiché sur la page de confirmation du portefeuille.

### Q : Quelle différence avec une création directement sur STON.fi ?

**R :** Ici, le choix du token, la saisie des quantités et le calcul du prix initial et des LP sont réunis sur une seule page, avec import de portefeuilles pour les opérations par lots ; la plateforme facture 2 TON par opération et par portefeuille. Une création directe sur STON.fi évite ces frais, mais demande plus d’étapes.

### Q : Peut-on modifier le prix initial après la création ?

**R :** Pas directement. Le prix dépend du ratio actuel des deux actifs du pool ; seuls l’ajout ou le retrait de liquidité et les échanges peuvent le faire évoluer.

### Q : D’autres DEX sont-ils pris en charge ?

**R :** Seul STON.fi est pris en charge pour l’instant ; les autres DEX sont en cours d’intégration.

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
