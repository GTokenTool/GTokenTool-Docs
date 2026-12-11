---
description: "Ce qu’est le rent des comptes Solana, pourquoi il est récupérable, et son lien avec les ATA et les frais de service des outils."
---

# Le rent sur Solana

Solana stocke les données dans des comptes. Occuper de l’espace de stockage exige de déposer un **rent**, libellé en SOL ; son montant dépend de la taille des données du compte.

## Points clés

* Lors de la première réception d’un nouveau mint, un **ATA (compte de token associé)** est souvent créé automatiquement, avec environ **0.00204 SOL** de rent bloqués (le montant exact dépend du réseau et du type de compte).
* Dans la plupart des cas, **la fermeture du compte restitue le rent** à son propriétaire.
* Les outils de GTokenTool comme la [récupération du rent](../wallet-management/rent-withdrawal.md) consistent justement à scanner et fermer les comptes de tokens devenus inutiles pour récupérer ce rent (frais de service de la plateforme en sus).

## Différence avec les frais de service de la plateforme

* **Rent** : dépôt de stockage on-chain, récupérable (après fermeture du compte).
* **Frais de service** : tarif de l’outil, prélevé selon ce qu’affiche chaque page.
* **Frais de réseau** : montant payé au réseau pour chaque transaction.

## Questions fréquentes

### Q: Pourquoi la création d’un pool ou d’un marché demande-t-elle soudain beaucoup de SOL ?

**A:** Outre les frais de plateforme, il faut créer plusieurs comptes de programme et payer leur rent (file d’attente OpenBook, compte du pool, par exemple). Ce n’est pas un « supplément arbitraire du mineur », mais le coût de création des comptes.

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
