---
description: "Les 14 réseaux EVM pris en charge par GTokenTool, et les fonctions utilisables d’une chaîne à l’autre."
---

# Prise en charge multichaîne

La page de création et la plupart des outils GTokenTool suivent le sélecteur de réseau situé en haut de page : les manipulations sont les mêmes sur BNB Chain, Ethereum, Base, Arbitrum et les autres réseaux. Les quelques fonctions réservées à certaines chaînes sont listées séparément ci-dessous.

Pour savoir comment émettre un token, étape par étape, consultez [Token standard](../../chuang-jian-dai-bi/standard-token.md).

## Réseaux EVM (14)

Changez de réseau dans le menu en haut de page ; une URL contenant `?chainId=` ouvre aussi directement le réseau correspondant.

| Réseau | chainId | Description |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20, réseau principal pour l’émission de tokens et la grande majorité des outils |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | L2 Ethereum de Coinbase |
| Arbitrum One | 42161 | L2 Ethereum |
| Polygon | 137 | Réseau EVM |
| opBNB | 204 | L2 de BNB Chain |
| Core | 1116 | Compatible EVM |
| X Layer (chaîne OKB) | 196 | Réseau EVM d’OKX |
| Conflux eSpace | 1030 | Espace compatible EVM de Conflux |
| ApeChain | 33139 | Réseau EVM |
| Morph | 2818 | Réseau EVM |
| ARC | 5042 | Réseau EVM |
| Robinhood | 4663 | Réseau EVM |
| BNB Chain Testnet | 97 | Testnet, les jetons n’ont aucune valeur réelle |

Le gas est payé dans la devise native de chaque chaîne ; les frais de déploiement de la plateforme varient selon le réseau et le type de token (token standard : BSC 0.05 BNB, ETH/Base/ARB 0.02 ETH, Core 1 CORE, X Layer 0.2 OKB, Conflux 200 CFX). Pour le reste, le montant affiché sur la page de création fait foi.

## Fonctions disponibles sur plusieurs chaînes

Elles suivent le sélecteur de réseau et sont directement utilisables après un changement de chaîne :

* Émission et gestion de tokens (7 types de tokens)
* Pools et liquidité : ajout/retrait de liquidité V2, création de liquidité avec achat
* Outils par lots : envoi groupé, plusieurs vers plusieurs, NFT par lots, ajout d’adresses de détenteurs, vérification des soldes par lots, collecte groupée
* Verrouillage : lock de tokens, lock de LP, historique des locks
* Outils de portefeuille : génération par lots, portefeuilles vanity, consultation des soldes, transfert discret, migration d’actifs
* Outils on-chain : gestion des approbations, adresses vanity de contrat, appels par lots, inscriptions, snapshot de tokens, téléversement d’images
* Site officiel, IDO, NFT, minage, lancements

## Fonctions réservées à BNB Chain

* **Pools stables V3** : uniquement sur le mainnet et le testnet BNB Chain.
* **Marché interne et bundling** : création, achats groupés et vente en un clic sur FOUR / Flap, uniquement sur le mainnet BNB Chain.
* **Bot de capitalisation, copy trading** : les bots suivent le menu de réseau et fonctionnent sur toutes les chaînes ; l’**abonnement capitalisation** ne peut être souscrit que sur BNB Chain, puis il reste valable sur toutes les chaînes.

Si vous êtes sur la mauvaise chaîne, la page reste consultable, mais les actions sont désactivées ou un message vous invite à changer de réseau.

## Questions fréquentes

### Q : Pourquoi certaines fonctions ne sont-elles pas disponibles sur une autre chaîne ?

**R :** Les pools stables V3 ainsi que le marché interne et le bundling ne sont ouverts que sur BNB Chain ; l’abonnement capitalisation doit être souscrit sur BNB Chain. Les autres fonctions suivent le changement de réseau.

### Q : Les frais sont-ils identiques après un changement de réseau ?

**R :** Non. Les frais de déploiement de la plateforme varient selon le réseau et le type de token, et le gas on-chain diffère d’une chaîne à l’autre : fiez-vous aux montants affichés sur la page et à l’écran de confirmation du portefeuille.
