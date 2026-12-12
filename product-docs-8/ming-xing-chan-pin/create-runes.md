---
description: "Lancez un token à prix unitaire fixe : mint au moment du transfert, ou participation réservée aux portefeuilles Binance AI."
---

# Créer un lancement (runes / inscriptions)

**[Ouvrir l'outil](https://www.gtokentool.com/fr/createInscription?chainId=56)** <!-- tool-cta -->

Un lancement (souvent appelé runes ou inscriptions) repose sur un mint au moment du transfert : l’utilisateur envoie un montant de monnaie native à l’adresse du contrat, et le contrat lui envoie immédiatement les tokens selon « prix unitaire × nombre de parts », sans approbation ni seconde transaction.

L’outil de lancement de GTokenTool transforme ce processus en formulaire : renseignez l’adresse du token, le prix unitaire, la quantité par part et l’adresse de réception, puis déployez. Deux modes de participation sont proposés, **lancement standard** et **Binance AI exclusif**, avec en option un plafond total de parts et un plafond par adresse.



Deux modes de participation sont disponibles : le **lancement standard**, ouvert à tous les portefeuilles ; et le **Binance AI exclusif**, réservé aux portefeuilles détenteurs d’un Binance Agent ID. Dans ce second cas, la page ne fournit que les instructions à copier dans Binance AI, et seuls le mainnet et le testnet BNB Chain sont pris en charge.



## Prérequis

1. Un portefeuille EVM ([guide d’installation de MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), avec un peu de monnaie native pour les frais de déploiement et le gas.
2. Un token ERC-20 à distribuer, et assez de tokens sur le portefeuille du créateur :
   * le lancement envoie aux utilisateurs le nombre de parts qu’ils frappent, donc le créateur doit d’abord approuver ses tokens au contrat sur le point d’être déployé ;
   * prévoyez « nombre total de parts × quantité par part », ou au minimum de quoi couvrir les ventes réelles si aucun total n’est défini.
3. Les échanges du token doivent être désactivés. Sinon, un utilisateur peut ajouter les tokens du lancement en pool pour arbitrer, puis revenir participer.
4. La propriété du token ne doit pas être abandonnée, sous peine d’empêcher le contrat de distribuer normalement.

## Étapes

### 1. Connectez le portefeuille et choisissez le réseau

Ouvrez [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56) et connectez votre portefeuille en haut à droite. Le réseau affiché en haut de page est celui du déploiement ; en changer modifie les frais de service et les fonctionnalités disponibles.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Saisie des paramètres du lancement</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Sélection du mode Binance AI exclusif</p></figcaption></figure>

### 2. Renseignez les paramètres du lancement

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Saisie de l’adresse du token, du prix unitaire, de la quantité par part et de l’adresse de réception</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Lancement standard ou Binance AI exclusif</p></figcaption></figure>

Sur BNB Chain, par exemple, renseignez :

* **Adresse du token (libellé en BNB)** : l’adresse du contrat ERC-20 à distribuer. Une fois saisie, la page lit automatiquement le nom, le symbole et les décimales.
* **Prix unitaire** : combien de BNB l’utilisateur paie pour frapper une part.
* **Quantité par part** : combien de tokens représente une part, selon les décimales du token. Par exemple, avec 18 décimales, `10000` correspond à 10 000 tokens par part.
* **Adresse de réception** : les BNB payés lors du mint arrivent en temps réel à cette adresse.

### 3. Réglages avancés (facultatifs)

En activant « Avancé : plafond total de parts et plafond par adresse », vous pouvez limiter :

* **Nombre total de parts à frapper** : le nombre total de parts disponibles.
* **Plafond par adresse (parts)** : le nombre maximal de parts par adresse, pour éviter qu’une seule adresse rafle tout.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Réglage du total et du plafond par adresse</p></figcaption></figure>

### 4. Vérifiez les frais et créez

Le bas de page affiche :

* **Frais de service de déploiement** : facturés dans la monnaie de la chaîne courante, voir ce qu’affiche la page.
* **Frais de plateforme** : 2 % du montant des ventes du lancement.
* **Tokens à prévoir pour le lancement** : calculés à partir du total et de la quantité par part.

Après vérification, cliquez sur `Confirmer la création` et payez les frais de déploiement et le gas dans le portefeuille. Une fois le déploiement réussi, le mint est immédiatement ouvert.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Vérification des frais de déploiement avant l’envoi et la confirmation dans le portefeuille</p></figcaption></figure>

## Résultat et points importants

* Chaque lancement dispose de sa propre page de détail : vous pouvez envoyer le lien directement aux utilisateurs.
* Dans [Mes lancements](https://www.gtokentool.com/createInscription/list?chainId=56), vous suivez la progression des ventes et pouvez à tout moment `Fermer le mint` ou `Ouvrir le mint`. Fermé, il n’accepte plus de nouvelles parts ; les tokens déjà distribués ne sont pas affectés.
* Tous les projets apparaissent dans la [liste des lancements](https://www.gtokentool.com/fwlist), où les utilisateurs peuvent chercher par adresse de token.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>Gestion de l’état du mint dans « Mes lancements »</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>Liste des lancements</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>La page de détail telle que la voit l’utilisateur</p></figcaption></figure>

## Questions fréquentes

### Q : Lancement, runes et inscriptions désignent-ils la même chose ?

**R :** Sur cette plateforme, il s’agit du même type de produit : prix unitaire fixe et mint au moment du transfert. La page parle de « lancement » ; les utilisateurs de longue date disent aussi « runes » ou « inscriptions ».

### Q : L’argent payé par les utilisateurs passe-t-il par la plateforme ?

**R :** Non. La monnaie native payée lors du mint arrive en temps réel à l’adresse de réception que vous avez indiquée ; la plateforme ne prélève que 2 % de frais sur le montant des ventes.

### Q : Peut-on modifier le prix unitaire, la quantité par part ou le total après la création ?

**R :** Non. Ces paramètres sont inscrits dans le contrat : après la création, vous pouvez seulement ouvrir ou fermer le mint. Pour les changer, il faut créer un nouveau lancement.

### Q : Pourquoi faut-il absolument désactiver les échanges du token ?

**R :** Le contrat de lancement distribue les tokens à prix unitaire fixe. Si le token se négocie déjà en pool, un utilisateur peut acheter en pool puis participer au lancement, ou revendre aussitôt en pool les tokens obtenus pour arbitrer : le prix du lancement perd alors tout sens.

### Q : Quelle différence entre lancement standard et Binance AI exclusif ?

**R :** Avec le lancement standard, n’importe quel portefeuille peut participer par simple transfert. Le mode Binance AI exclusif n’accepte, au niveau du contrat, que les portefeuilles détenteurs d’un Binance Agent ID ; la page fournit seulement les instructions à copier dans Binance AI, sans bouton de mint direct.

### Q : Pourquoi une création échoue-t-elle ?

**R :** Le plus souvent : pas assez de monnaie native pour les frais de déploiement, solde ou approbation de tokens insuffisants, token encore échangeable, ou adresse saisie qui n’est pas un contrat ERC-20. La page liste le motif avant l’envoi.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**
