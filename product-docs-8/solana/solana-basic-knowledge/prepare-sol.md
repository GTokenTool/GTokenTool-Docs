---
description: "Pourquoi il faut du SOL pour utiliser GTokenTool, et de quoi se composent les frais."
---

# Préparer du SOL

## Qu’est-ce que le SOL ?

Le SOL est le token natif de Solana ; il sert à payer les frais de transaction du réseau, et aussi au staking. **1 SOL = 10⁹ lamports** (0.000000001 SOL = 1 lamport).

## Pourquoi faut-il du SOL ?

Sur GTokenTool, émettre un token, créer un pool, verrouiller des actifs ou envoyer des tokens par lots consomme presque toujours :

* des **frais de réseau / de priorité** (versés aux validateurs)
* le **rent des comptes** (création d’ATA, de marché, de compte de verrou, etc., partiellement récupérable à la fermeture)
* les **frais de service de la plateforme** (le prix varie selon l’outil : 0.08 SOL pour un pool, 0.02 SOL pour un verrou, etc.)

Le portefeuille doit donc conserver assez de SOL : « des tokens sans SOL » ne suffit pas.

## Bonnes pratiques

1. Retirez du SOL depuis un exchange conforme vers votre adresse **Solana** Phantom.
2. Additionnez les frais de service affichés pour les outils que vous allez utiliser, ajoutez une marge, puis transférez ce montant.
3. Avant de soumettre, relisez la ligne de frais de la page et l’estimation du portefeuille.

## Questions fréquentes

### Q: Les frais de service sont-ils prélevés en cas d’échec ?

**A:** La plupart des outils ne facturent pas de frais de service lorsque la transaction échoue, mais une petite part de frais de réseau peut être perdue ; le résultat on-chain fait foi.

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
