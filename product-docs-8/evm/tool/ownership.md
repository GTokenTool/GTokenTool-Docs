---
description: "Lisez owner() on-chain, transférez la propriété du contrat à une nouvelle adresse ou abandonnez-la définitivement."
---

# Propriété du contrat : transférer / renoncer

**[Ouvrir l'outil](https://www.gtokentool.com/fr/tool/ownership?chainId=56)** <!-- tool-cta -->

L’outil de propriété lit d’abord le `owner()` du contrat et affiche le propriétaire actuel, pour que vous décidiez ensuite de le transférer ou de l’abandonner pour de bon. Après un abandon, les réglages de frais, d’émission supplémentaire et de liste noire ne fonctionnent plus pour personne, vous compris. Les deux écritures font l’objet d’une simulation avant la signature.

## Prérequis

1. Ouvrez l’outil de propriété : [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56) et sélectionnez dans la barre du haut le réseau du token.
2. Préparez le **portefeuille propriétaire du contrat** : le transfert comme l’abandon ne peuvent être lancés que par le propriétaire actuel ; avec un autre portefeuille, la page bloque l’opération.
3. Avant un transfert, définissez l’adresse du nouveau propriétaire (un portefeuille que vous pourrez gérer sur la durée) ; avant un abandon, vérifiez que le portefeuille marketing et les dividendes ont bien été perçus.

## Étapes

### 1. Saisissez l’adresse du token et lisez le propriétaire actuel

Dans la carte « Contrat du token », saisissez l’adresse du token et cliquez sur `Lire le propriétaire`. Le nom, le symbole et les décimales déclarés on-chain s’affichent sous le champ, ce qui permet de vérifier que l’adresse est correcte ; la ligne du dessous indique `Propriétaire actuel : 0x…`. Si le contrat n’a pas de méthode `owner()`, la page signale l’échec de la lecture.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>Lecture de owner() : les informations du token et le propriétaire actuel s’affichent sous le champ</p></figcaption></figure>

Si le portefeuille connecté n’est pas le propriétaire, la carte affiche « Le portefeuille 0x… n’est pas propriétaire de ce contrat (0x…) ; basculez sur le portefeuille propriétaire pour continuer » et les deux boutons d’action restent grisés.

### 2. Transférez la propriété

Dans la carte « Transférer la propriété », saisissez l’adresse du nouveau propriétaire, cliquez sur `Transférer la propriété` et confirmez dans le portefeuille. L’état de la transaction passe par la simulation, l’attente de signature, puis la confirmation. Sur la capture d’exemple, le portefeuille connecté n’est pas le propriétaire du contrat, d’où les boutons grisés ; ils deviennent actifs avec le portefeuille propriétaire.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Saisie de l’adresse du nouveau propriétaire avant d’envoyer le transfert</p></figcaption></figure>

### 3. Abandonnez la propriété

La carte « Abandonner la propriété » expose d’abord les conséquences : avant d’abandonner, vérifiez que le portefeuille marketing et les dividendes ont bien été perçus ; les frais doivent s’accumuler jusqu’au « seuil défini » pour être convertis automatiquement, et si le volume d’échanges est faible, la liquidité trop mince ou la part détruite trop importante, ce seuil peut rester longtemps inatteignable — or après l’abandon, il sera impossible de l’abaisser. Cochez `Je comprends que l’abandon de propriété est irréversible et sans retour`, puis cliquez sur le bouton rouge `Abandonner la propriété` (là encore, seul le portefeuille propriétaire peut cliquer).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>La case de confirmation est obligatoire avant d’envoyer l’abandon</p></figcaption></figure>

## Résultat et points importants

* Après un transfert réussi, le propriétaire devient la nouvelle adresse ; après un abandon, le propriétaire est l’adresse zéro et un nouveau clic sur `Lire le propriétaire` affiche « (propriété abandonnée) ».
* L’abandon est irréversible : sans propriétaire, les méthodes d’administration (frais, émission supplémentaire, plafonds, liste noire) ne fonctionnent plus pour personne.
* Seul le propriétaire peut envoyer ces deux transactions ; les autres portefeuilles voient un message et des boutons grisés. C’est une protection de la page, pas un dysfonctionnement.
* Les deux opérations ne coûtent que le gas on-chain : la page ne prélève aucun frais de service supplémentaire.
* Avant l’écriture, la page simule l’exécution : une simulation en échec ne vous fait pas payer de gas.

## Questions fréquentes

### Q : Peut-on revenir sur un abandon de propriété ?

**R :** Non. Une fois le contrat sans propriétaire, plus personne ne peut appeler les méthodes d’administration ; les acheteurs y voient d’ailleurs souvent un gage de sécurité.

### Q : Que faire face au message « n’est pas propriétaire de ce contrat » ?

**R :** Le portefeuille connecté n’est pas le owner. Basculez sur le portefeuille qui a déployé ou repris le contrat, relisez le propriétaire, puis recommencez.

### Q : Pourquoi la lecture du propriétaire échoue-t-elle ?

**R :** Le contrat n’a peut-être pas de méthode `owner()`, ou utilise un autre modèle de permissions (multisig, AccessControl, administrateur de proxy). Ces contrats ne peuvent pas être transférés ni abandonnés avec cet outil.

### Q : Faut-il d’abord transférer ou d’abord abandonner ?

**R :** Si quelqu’un doit encore administrer le contrat, transférez ; si vous voulez que plus personne ne puisse le modifier, abandonnez directement. Vous pouvez transférer puis abandonner, l’inverse est impossible.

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
