---
description: "Les adresses Solana n’ont quasiment pas de somme de contrôle : vérifiez l’adresse complète avant tout virement pour ne pas envoyer dans un « trou noir »."
---

# Bonnes pratiques avec les adresses Solana

Les adresses de portefeuille Solana sont encodées en Base58 et comptent le plus souvent 43 ou 44 caractères ; les deux longueurs peuvent être valides.

Contrairement à certaines chaînes dotées d’une somme de contrôle robuste, il est **très difficile de repérer un caractère manquant à la simple forme d’une adresse Solana** : la chaîne modifiée reste souvent « valide en apparence », mais elle n’a plus aucun lien avec la clé privée d’origine, et les actifs envoyés dessus sont en général **irrécupérables** (l’équivalent d’un trou noir).

## Bonnes pratiques

1. Avant un virement, comparez les 4 à 6 premiers et derniers caractères, ou utilisez le carnet d’adresses du portefeuille.
2. Faites d’abord un petit test, puis le virement important.
3. Lors d’un retrait depuis un exchange, choisissez soigneusement le réseau **Solana** et l’adresse.
4. N’ajoutez ni ne supprimez de caractères à la main pour « corriger » la longueur d’une adresse.

## Questions fréquentes

### Q: Faut-il 43 ou 44 caractères ?

**A:** Les deux peuvent être corrects, selon le résultat d’encodage de l’adresse ; fiez-vous à l’adresse complète affichée par le portefeuille et ne complétez ni ne supprimez de caractères.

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
