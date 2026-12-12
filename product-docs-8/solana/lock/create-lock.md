---
description: "Verrouillez des tokens SPL / Token-2022 ou des LP sur Solana jusqu’à une date fixée ; création 0.02 SOL, retrait à l’échéance 0.0001 SOL."
---

# Créer un verrou Solana

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/locks/managementLock)** <!-- tool-cta -->

L’outil **Créer un verrou** de GTokenTool transfère une quantité donnée de tokens SPL ou Token-2022 (LP compris) vers un compte de verrouillage dédié, jusqu’à la date de déverrouillage que vous fixez. Pendant cette période, aucun retrait anticipé n’est possible : c’est un **verrou temporel**, sans protection de prix.

Frais de service : **0.02 SOL par verrou** (page : « Frais : 0.02 SOL »), auxquels s’ajoutent les frais de réseau et le rent du compte de verrouillage. À l’échéance, le retrait depuis **Gérer les verrous** coûte **0.0001 SOL** supplémentaires, plus les frais de réseau.

{% hint style="info" %}
L’arborescence de la documentation ne contient pour l’instant que la page « Créer un verrou Solana ». Ce guide couvre les deux étapes, **Créer un verrou** et **Gérer les verrous** ; accès à la gestion : https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## Prérequis

1. Un portefeuille Solana ([installer Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), sur le réseau **Solana Mainnet**.
2. Les tokens ou LP à verrouiller dans le portefeuille, avec **0.02 SOL** de marge, plus le rent et les frais de réseau.
3. Un nom de verrou (il est inscrit dans les métadonnées on-chain) et une date de déverrouillage **future** (affichée selon l’heure locale du navigateur).
4. L’acceptation de ces contraintes : avant l’échéance, **aucune** annulation, réduction ou récupération anticipée ; le déverrouillage libère **la totalité en une seule fois**, il n’y a pas de libération jour par jour.

## Étapes

### A. Créer un verrou

### 1. Ouvrir la page de création et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

En haut à droite, vérifiez que la langue est bien le chinois et le réseau **Solana Mainnet**, puis cliquez sur « Connect ».

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Formulaire de création de verrou, état vide"><figcaption><p>Créer un verrou (non connecté / Frais : 0.02 SOL)</p></figcaption></figure>

### 2. Choisir un token ou un LP

Dans « Token ou LP », sélectionnez une entrée de la liste ou collez directement l’adresse du mint. Vérifiez le solde disponible avant de saisir la quantité.

### 3. Renseigner le nom du verrou, la quantité et la date de déverrouillage

* **Nom du verrou** : pour le retrouver ensuite dans la gestion des verrous et dans l’historique on-chain.
* **Quantité verrouillée** : à saisir en nombre de tokens ; les raccourcis **25 % / 50 % / 75 % / 100 %** sont disponibles, sans dépasser le solde.
* **Date de déverrouillage** : choisissez une date et une heure futures ; aucun retrait n’est possible avant l’échéance.

{% hint style="warning" %}
Vérifiez attentivement l’heure de déverrouillage dans votre fuseau horaire. Un verrou ne peut être ni raccourci ni annulé ; avant de valider, contrôlez à nouveau la quantité et le type d’actif (token ou LP).
{% endhint %}

### 4. Signer le déploiement

Après avoir vérifié la ligne **Frais : 0.02 SOL**, validez et payez dans le portefeuille les frais de service, les frais de réseau et le rent. Les tokens ou LP sont transférés vers le compte de verrouillage. Conservez la signature de la transaction.

### B. Gérer les verrous (retrait à l’échéance)

### 5. Ouvrir la gestion des verrous avec le **même** portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Liste de gestion des verrous, état vide"><figcaption><p>Gérer les verrous (connectez le portefeuille / Frais : gratuit)</p></figcaption></figure>

Un autre portefeuille ne voit pas les mêmes enregistrements. La consultation et le filtrage sont **gratuits** ; les statuts sont généralement verrouillé / réclamable / réclamé.

### 6. Retrouver le verrou souhaité

Vous pouvez rechercher par adresse de token ou de LP, puis filtrer par verrou de token, verrou de LP et statut. Vérifiez la quantité verrouillée et la date de déverrouillage ; le retrait n’est possible que lorsque « réclamable » s’affiche — à l’échéance, les actifs ne reviennent pas automatiquement dans le portefeuille.

### 7. Retirer après l’échéance

Cliquez sur retirer et confirmez dans le portefeuille. Le transfert de retrait coûte **0.0001 SOL** plus les frais de réseau. Les actifs reviennent dans le portefeuille de réception associé à ce verrou ; conservez la nouvelle signature de transaction et actualisez la liste pour vérifier que le statut passe à « réclamé ».

## Résultat et points importants

* Peut être verrouillé : tout SPL / Token-2022 du portefeuille, **y compris les LP** (verrouiller un LP prouve que le pool ne peut pas être retiré avant l’échéance).
* Règle de déverrouillage : libération unique en falaise, pas de vesting linéaire.
* En cas d’échec de la transaction, les frais de création ne sont pas facturés (la page et le résultat on-chain font foi).
* Si votre objectif est de renoncer définitivement au retrait du pool plutôt que de fixer une échéance, utilisez plutôt [brûler la liquidité](../liquidity-management/burn-liquidity.md).

## Questions fréquentes

### Q: Peut-on récupérer les tokens avant l’échéance ?

**A:** Non. Le verrou ne peut pas non plus être annulé ni raccourci.

### Q: Le déverrouillage se fait-il par tranches ?

**A:** Non. À l’échéance, tout le solde devient réclamable d’un seul coup.

### Q: Peut-on verrouiller un LP ?

**A:** Oui. Un LP se verrouille via le même parcours qu’un token SPL classique.

### Q: Combien ça coûte ?

**A:** **0.02 SOL** à la création, plus le rent et les frais de réseau ; **0.0001 SOL** au retrait, plus les frais de réseau.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
