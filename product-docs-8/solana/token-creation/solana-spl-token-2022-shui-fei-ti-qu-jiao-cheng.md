---
description: "Avec le portefeuille qui détient l’autorité de retrait, récupérez les frais de transfert Token-2022 retenus sur les comptes de token."
---

# Retirer les frais SPL Token-2022

Sur un token Token-2022 doté de l’extension de taxe de transfert, les frais prélevés à chaque transfert n’arrivent pas directement : ils sont retenus sur les comptes de token concernés. L’outil de retrait des frais scanne ces montants retenus et les reverse sur le compte de token du portefeuille qui détient l’autorité de retrait.

L’outil ne concerne que les tokens Token-2022 équipés de l’extension de taxe de transfert. Pour un token SPL standard, un token ancien ou un Token-2022 sans extension de frais, un message signale dès le chargement de l’adresse que le token n’est pas pris en charge : ces tokens ne retiennent pas de frais, il n’y a donc rien à retirer. Pour créer un token avec frais, voir [Créer un token SPL Token-2022 avec frais de transfert](token-2022-creation.md).

## Prérequis

Avant de commencer, vérifiez deux points :

* **Le portefeuille connecté doit être l’actuel détenteur de l’autorité de retrait du token** (withdraw withheld authority). Si l’autorité de retrait a été abandonnée ou n’a jamais été définie, les frais retenus ne peuvent pas être libérés et restent sur les comptes de token ; la configuration de la taxe de transfert elle-même n’est modifiable que par le portefeuille qui détient l’autorité.
* **Le portefeuille doit contenir au moins 0.052 SOL.** L’outil paie d’abord les frais de réseau et les frais de priorité avant de lancer le scan, et les 0.05 SOL de frais de service sont ajoutés à la dernière transaction de retrait.

## Étapes

### 1. Sélectionner le token

Ouvrez « Retrait des frais », puis choisissez un token Token-2022 dans la liste des tokens du portefeuille, ou collez directement son adresse. La page lit le mint on-chain et vérifie s’il possède une configuration de taxe de transfert.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Saisir un token Token-2022</p></figcaption></figure>

### 2. Connecter le portefeuille qui détient l’autorité de retrait

Connectez le portefeuille qui détient l’autorité de retrait. L’adresse de l’autorité de retrait affichée sur la page doit correspondre à celle du portefeuille connecté.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>L’adresse de l’autorité de retrait correspond à celle du portefeuille connecté</p></figcaption></figure>

### 3. Scanner et retirer

Cliquez sur le scan, puis confirmez le retrait. L’outil scanne les montants retenus sur tous les comptes de token du token concerné (y compris les coffres de pools et les comptes de programme), n’inclut dans la transaction que les comptes dont le montant retenu est supérieur à 0, et affiche le nombre de comptes concernés.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Lancer le scan et le retrait</p></figcaption></figure>

* Chaque transaction contient au maximum 30 comptes ; toutes les transactions partagent un même blockhash, sont signées en une fois, puis envoyées et confirmées l’une après l’autre.
* Les frais retenus arrivent sur le compte de token associé du token concerné, au nom du portefeuille. Si ce compte n’existe pas, il est créé automatiquement dans la première transaction, avec environ 0.00204 SOL de loyer, récupérables en fermant ensuite le compte.
* La page fournit enfin le lien vers la dernière transaction.

## Comment lire les résultats

* Le retrait n’émet pas de tokens et ne change pas l’offre totale : les frais ont déjà été déduits du payeur à chaque transfert, le retrait ne fait que transférer les montants retenus sur votre compte.
* Le montant réel peut différer du calcul « montant de la transaction × taux » : le taux dépend du taux en points de base et du plafond par transaction, et les montants retenus cumulent plusieurs transferts, éventuellement avant et après un changement de taux.
* Un message « aucun frais à retirer » signifie généralement qu’aucun transfert n’a eu lieu depuis l’activation de la taxe, ou que les frais ont déjà été retirés. Les transferts vers un pool ou un compte de programme sont également taxés et comptent dans les montants retenus.
* Impossible de retirer les frais vers un autre portefeuille : la transaction de retrait est signée par le portefeuille qui détient l’autorité et ne peut alimenter que son propre compte de token. Pour retirer vers une autre adresse, il faut d’abord lui transférer l’autorité de retrait.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [s’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, pour quelque raison que ce soit et à sa seule discrétion, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion disponible sur sa plateforme. Le prix des actifs virtuels est très volatil : investir ou trader des actifs virtuels comporte des risques importants. **Investissez avec prudence.**
