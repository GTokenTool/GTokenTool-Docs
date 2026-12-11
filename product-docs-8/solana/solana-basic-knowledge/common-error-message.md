---
description: "Les messages Program Error les plus fréquents sur Solana et GTokenTool, avec la marche à suivre correspondante."
---

# Erreurs on-chain courantes sur Solana

Les erreurs on-chain proviennent généralement de l’échec d’une instruction. Un `Instruction #N Failed` dans le portefeuille ou sur la page signifie que la N-ième instruction a échoué ; voici les cas les plus fréquents.

## Prérequis

1. Copier le message d’erreur complet (numéro d’instruction compris).
2. Ouvrir la signature de transaction dans [Solscan](https://solscan.io) pour consulter les logs.
3. Vérifier que le réseau est Mainnet et que le solde du portefeuille est suffisant.

## Erreurs courantes

### Account is frozen

**Signification :** le compte de token est gelé. Tant que l’autorité de gel n’a pas été abandonnée, son détenteur peut geler l’ATA, ce qui bloque les virements et les échanges.

**Que faire :** si vous êtes l’émetteur, vérifiez si le gel a été appliqué par erreur ; si le compte de la contrepartie est gelé, la transaction ne peut pas aboutir. Après l’émission, si le token doit être listé sur un DEX, il faut généralement renoncer à l’autorité de gel.

### Instruction #N Failed - InvalidInput / null

**Signification :** les paramètres de la N-ième instruction sont invalides ou l’entrée est vide.

**Que faire :** vérifiez l’adresse du token, la quantité, le type de pool, le slippage, l’heure de lancement, etc. ; actualisez la page et réessayez ; ne soumettez pas une adresse de testnet sur le mainnet.

### insufficient funds

**Signification :** solde insuffisant (SOL ou un token SPL).

**Que faire :** ajoutez du SOL (frais de service + rent + frais de priorité) ou la quantité de tokens nécessaire, puis soumettez à nouveau.

### Autres vérifications, dans l’ordre

1. Changez de RPC officiel ou réessayez plus tard (les dépassements de délai sont fréquents en cas de congestion).
2. Videz le cache du site (voir [vider le cache](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Vérifiez le type de pool sélectionné (un retrait sur le mauvais DEX affiche « aucune position »).
4. Pour poser la question sur le groupe Telegram, joignez la **signature de transaction** et une capture d’écran.

## Questions fréquentes

### Q: Les #3, #5 dans les erreurs ont-ils une signification fixe ?

**A:** Le numéro indique seulement l’ordre de l’instruction ; la cause exacte se lit dans les logs du programme concerné, on ne peut pas la déduire du chiffre seul.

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
