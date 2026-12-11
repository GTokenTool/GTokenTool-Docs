---
description: "Comment un Jito Bundle exécute plusieurs transactions de façon atomique, et à quoi il sert dans GTokenTool."
---

# Bundles Jito

## Qu’est-ce qu’un Jito Bundle ?

Un Jito Bundle regroupe plusieurs transactions pour tenter de les exécuter dans l’ordre et de façon **atomique** : les transactions du bundle passent soit ensemble comme prévu, soit, en cas d’échec, sans exposer un résultat « à moitié réussi » (le résultat final dépend du validateur / du constructeur de bloc).

Exemple simple : regrouper « création de liquidité + achat » dans un bundle réduit le risque d’être pris en sandwich ou doublé entre les deux transactions.

## Lien avec GTokenTool

1. **Pourboire au validateur / constructeur** : améliore la priorité d’inclusion.
2. **Stratégies en plusieurs étapes** : dans les outils de création de pool, d’achat ou de transfert après émission, activez l’option Jito si la page la propose, en suivant les indications.
3. **Pas une solution miracle** : en cas de paramètres erronés, de solde insuffisant ou de mauvaises autorisations de compte, le bundle échoue aussi ; en cas d’échec, les frais de service de la plateforme ne sont en général pas prélevés, mais des frais de réseau peuvent rester dus.

## Questions fréquentes

### Q: Toutes les opérations GTokenTool passent-elles par Jito ?

**A:** Non. Seuls certains outils ou modes le proposent ; regardez si un pourboire de bundle ou une option Jito apparaît sur la page.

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
