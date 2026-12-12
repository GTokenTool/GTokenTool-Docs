---
description: "Vendez des positions pump.fun avec plusieurs portefeuilles, regroupés dans un même bloc."
---

# Vente en un clic sur Pump

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/pump/pumpSell)** <!-- tool-cta -->

« Vente par lots multi-portefeuilles » regroupe les ventes de 34 adresses environ au maximum dans une même exécution groupée, pour concentrer la sortie dans un seul bloc autant que possible. La page affiche **0.005 SOL** de frais de service par portefeuille (0.001 SOL pour les abonnés). Sur la prise en charge des frais de réseau Jito et du pourboire (bribe), les frais indiqués dans le formulaire et l’introduction ou le guide en haut de page ne concordent pas toujours : fiez-vous à ce qui est affiché avant l’envoi (voir les étapes et la FAQ ci-dessous).

## Tutoriel vidéo

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Prérequis

1. Un ordinateur ou un téléphone, avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L’adresse de contrat du token à vendre, ainsi que les portefeuilles qui le détiennent.
3. Chaque portefeuille participant doit garder un peu de SOL pour les frais de réseau ; selon la page, les frais de service sont prélevés en une fois sur le premier portefeuille.
4. **Frais (selon l’affichage actuel de la page)** : **0.005 SOL** de frais de service par portefeuille (0.001 SOL pour les abonnés) ; paliers de pourboire (bribe) par défaut **0.0001** / rapide **0.0003** / ultra-rapide **0.0008** SOL, personnalisables. Le guide indique **34** adresses maximum par opération.

## Étapes

### 1. Ouvrir la page de vente par lots multi-portefeuilles

Ouvrez : [https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

Le titre de la page est « Vente par lots multi-portefeuilles ». Cliquez sur **Connect** pour connecter le portefeuille et vérifiez **Solana Mainnet**. Cette page n’a pas de liste déroulante DEX / type de pool ; les mentions PUMP / SEL de la barre supérieure sont des libellés statiques.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Page Vente par lots multi-portefeuilles, non connectée"><figcaption><p>Page avant connexion : adresse du token, liste des portefeuilles et pourboire d’accélération ; le bouton d’action affiche Connect</p></figcaption></figure>

### 2. Saisir l’adresse du token

Dans « 01 Adresse du token », renseignez le token à vendre en suivant l’indication « Sélectionnez ou saisissez l’adresse du token ».

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Champ d’adresse du token vide"><figcaption><p>Sélectionner ou saisir le token à vendre dans le champ d’adresse</p></figcaption></figure>

### 3. Importer les portefeuilles de vente

Dans « 02 Liste des portefeuilles », cliquez sur « Importer des portefeuilles ». Vous pouvez aussi utiliser « Actualiser les portefeuilles », « Tout supprimer », « Transférer » et « Collecter ». L’état vide indique qu’aucun portefeuille n’est importé et invite à cliquer sur « Importer des portefeuilles ». Les colonnes du tableau sont : #, adresse, solde SOL et action.

{% hint style="warning" %}
Importez uniquement depuis la page officielle et ne transmettez jamais une clé privée, ni dans un chat. Après l’import, cliquez d’abord sur « Actualiser les portefeuilles » pour vérifier les soldes avant de continuer.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Liste des portefeuilles vide"><figcaption><p>Liste vide : cliquez sur « Importer des portefeuilles » ; actualiser, tout supprimer, transférer et collecter restent disponibles</p></figcaption></figure>

### 4. Vérifier les frais et définir le pourboire

Les frais indiqués dans la liste des portefeuilles précisent :

* Frais de service : 0.005 SOL par portefeuille (0.001 SOL pour les abonnés), prélevés en une fois sur le **premier portefeuille**.
* Pourboire (bribe) : prélevé une seule fois par envoi, quel que soit le nombre de portefeuilles ; selon l’explication, également sur le **premier portefeuille**.
* Frais de réseau : prélevés séparément sur chaque transaction, sur le portefeuille qui l’envoie.

Dans « 03 Pourboire d’accélération », choisissez **Par défaut 0.0001** / **Rapide 0.0003** / **Ultra-rapide 0.0008**, ou saisissez un pourboire personnalisé. Sans connexion, le bouton du bas affiche **Connect** ; une fois connecté et les portefeuilles cochés, lancez la vente avec le bouton de la page et confirmez dans le portefeuille (ce tutoriel ne fournit pas de capture de résultat).

L’introduction en haut de page et le guide, à la ligne « qui paie les frais », indiquent aussi : la première adresse paie les frais de service, **la dernière paie le pourboire Jito**. Cela diffère de la mention du formulaire, selon laquelle le pourboire est aussi prélevé sur le premier portefeuille. Lisez les deux explications et fiez-vous au texte réellement affiché avant l’envoi.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Frais et pourboire d’accélération"><figcaption><p>Vérifier les frais de service, le pourboire et les frais de réseau, puis choisir le palier de pourboire</p></figcaption></figure>

## Résultat et points importants

* La vente groupée vise à ce que plusieurs ordres de vente profitent autant que possible du même prix d’avant-vente ; il s’agit néanmoins de transactions on-chain réelles : commencez par un petit montant.
* Assurez-vous que le premier portefeuille contient assez de SOL pour les frais de service (et pour le pourboire indiqué dans le formulaire, si c’est bien ce mode de prélèvement qui s’applique).
* Chaque portefeuille doit conserver de quoi payer ses frais de réseau.
* Cette page n’a pas de liste déroulante DEX ; si le token a quitté la bonding curve de pump.fun, vérifiez d’abord que l’outil s’applique encore.

## Questions fréquentes

### Q : Pourquoi vendre en groupé plutôt que portefeuille par portefeuille ?

**R :** Sur la bonding curve, chaque vente fait baisser le prix : vendre l’un après l’autre donne un résultat de plus en plus mauvais. La vente groupée vise à exécuter les ordres le plus simultanément possible.

### Q : Qui paie les frais de service et le pourboire ?

**R :** Le formulaire indique que les frais de service et le pourboire sont prélevés sur le premier portefeuille, et les frais de réseau sur le portefeuille qui envoie chaque transaction. L’introduction et le guide précisent de leur côté que « la dernière adresse paie le pourboire Jito ». En cas d’écart, fiez-vous à l’affichage avant l’envoi et vérifiez que les portefeuilles concernés ont assez de SOL.

### Q : Combien d’adresses au maximum ?

**R :** Le guide de la page indique 34 exécutions groupées au maximum.

### Q : Chaque portefeuille doit-il contenir des SOL ?

**R :** Oui. Chaque adresse paie ses frais de réseau avec son propre solde, même si les frais de service sont supportés par la première adresse.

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
