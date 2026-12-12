---
description: "Saisissez les réserves cibles : le contrat n’ajoute que la différence et remet le pool V2 au niveau voulu."
---

# Réparer la liquidité

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tool/liquidity?chainId=56)** <!-- tool-cta -->

Réparer la liquidité ne consiste pas à indiquer « combien ajouter », mais « combien le pool doit contenir à la fin ». Le contrat lit les réserves on-chain, n’ajoute que la différence « cible − actuel » et frappe les LP excédentaires au portefeuille courant ; une cible inférieure à la réserve actuelle provoque un revert.

## Prérequis

1. Ouvrez l’outil de réparation de liquidité : [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56), et sélectionnez dans la barre du haut le réseau du pool.
2. L’adresse du token, ainsi que la factory du pool et la devise de l’autre côté : `Factory V2` propose PancakeSwap V2 ou FistSwap, et `Devise` propose BNB (monnaie native), USDT, USD1, BUSD, U, DOGE ou FIST.
3. Prévoyez dans le portefeuille **les deux côtés** (la part correspondant à la différence) et du gas. Le côté monnaie native se règle via `msg.value` ; le côté token est approuvé automatiquement avant la transaction, à hauteur de la différence calculée.

## Étapes

### 1. Choisissez la factory et la devise, puis saisissez l’adresse du token et les réserves cibles

Sélectionnez d’abord `Factory V2` et `Devise (l’autre côté du pool)`, puis renseignez l’adresse de l’autre token du pool dans « Adresse du token (ERC-20) ». Le nom, le symbole et les décimales du token s’affichent sous le champ, ce qui rend immédiatement visible une adresse mal copiée.

Les deux champs `Réserve cible` désignent le **total final** du pool, pas la quantité ajoutée cette fois ; le « Actuel … » affiché sous chaque champ correspond aux réserves on-chain existantes. Une fois les valeurs saisies, cliquez sur `Lire le pool et calculer la différence` : il faut cliquer à nouveau pour que le « Détail du calcul » se rafraîchisse selon la nouvelle cible.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Choix de la factory et de la devise, puis saisie des réserves cibles totales</p></figcaption></figure>

### 2. Vérifiez le détail du calcul

Le « Détail du calcul » fige la différence : adresse de la paire, réserves actuelles, réserves cibles, montant à ajouter cette fois, LP estimés et prix (inchangé lorsque le ratio cible reste proche du marché). La différence provient du `calculateTokenAmount` on-chain, recalculé aussi en local pour comparaison ; en cas d’écart, la page vous invite à vérifier avant de continuer.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Vue d’ensemble des réserves actuelles, des réserves cibles et du montant à ajouter</p></figcaption></figure>

### 3. Lancez la réparation

La carte « Exécution » liste d’abord les soldes des deux côtés, en rouge sur la ligne concernée en cas d’insuffisance. Cliquez sur `Exécuter la réparation de liquidité` : les étapes s’enchaînent — approbation du token au contrat de réparation, puis, si l’autre côté est aussi un token, approbation de la devise, et enfin la transaction de réparation. Le côté monnaie native se règle via `msg.value` et ne demande aucune approbation.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>Un solde insuffisant passe en rouge, pour éviter un échec au clic</p></figcaption></figure>

## Résultat et points importants

* En cas de succès, la page affiche « Réparation réussie » et le hash de la transaction, puis relit le pool ; la « Réserve actuelle » correspond alors à la nouvelle cible.
* Les `LP estimés` sont une estimation : le montant réel dépend des frais prélevés. Fiez-vous au reçu de la transaction et à votre solde de LP.
* La cible doit être supérieure aux réserves actuelles, sinon le contrat effectue un revert. Pour simplement inspecter le pool, lisez sans saisir de cible : aucune différence ne sera calculée.
* Les deux côtés doivent être renseignés au même prix : un ratio faussé revient à déplacer vous-même le prix.
* Sur une chaîne où le contrat de réparation n’est pas déployé, la page signale « Aucun contrat de réparation de liquidité déployé sur cette chaîne » : changez de chaîne.

## Questions fréquentes

### Q : La réserve cible est-elle le montant à ajouter ?

**R :** Non. C’est le total du pool après réparation ; la page calcule elle-même la différence « cible − actuel ».

### Q : La réparation modifie-t-elle le prix du pool ?

**R :** Les deux côtés sont complétés dans le même ratio, donc le prix reste globalement inchangé. Si le ratio cible s’écarte du prix de marché, vous déplacez volontairement le prix.

### Q : Faut-il d’abord retirer la liquidité puis la remettre ?

**R :** Non. Le contrat n’ajoute que la différence et vous frappe directement les LP correspondants, ce qui évite le retrait puis la recréation du pool.

### Q : Pourquoi le bouton est-il grisé ?

**R :** Il reste inactif si le pool n’a pas été lu, si aucune différence n’a été calculée, ou si la réserve cible est inférieure à la réserve actuelle. Corrigez la cible, puis cliquez à nouveau sur `Lire le pool et calculer la différence`.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**
