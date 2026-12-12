---
description: "Rassemblez le TON ou les Jetton de plusieurs portefeuilles TON sur une seule adresse."
---

# Collecte groupée sur TON

**[Ouvrir l'outil](https://ton.gtokentool.com/collection)** <!-- tool-cta -->

L’outil de collecte groupée rassemble le TON ou les Jetton de plusieurs portefeuilles sur une même adresse de réception : collez les phrases de récupération ou les clés privées des portefeuilles sources, définissez la destination et le montant, et l’outil signe localement puis envoie pour chaque portefeuille. Idéal pour récupérer les soldes des comptes secondaires vers le portefeuille principal.

Une page traite jusqu’à **200** portefeuilles ; chaque portefeuille collecté avec succès est facturé **0.02 TON** de frais de service, avec un budget de frais réseau d’environ **0.001 TON/portefeuille**. Les clés privées ne servent qu’en mémoire de la page pour la signature locale : elles ne sont jamais transmises.

## Prérequis

1. Une adresse TON pour recevoir les actifs.
2. Les phrases de récupération ou clés privées des portefeuilles sources, une par ligne ; il est conseillé de n’utiliser que des portefeuilles temporaires dédiés à la collecte, jamais la clé d’un portefeuille principal.
3. Laissez un peu de TON dans chaque portefeuille source pour payer les frais réseau ; lors d’une collecte de TON, l’outil conserve automatiquement un peu de gas.
4. Pour collecter des Jetton, préparez l’adresse du contrat principal du token ; pour collecter du TON, laissez le champ vide.

## Étapes

### 1. Ouvrir la page de collecte groupée

Ouvrez la page : [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection)

La collecte groupée ne nécessite pas de connecter le portefeuille principal : les actifs viennent des portefeuilles collés plus bas, et l’adresse de destination se renseigne séparément.

<figure><img src="../.gitbook/assets/ton-batch-collect-open-2026-12.png" alt="Paramètres de collecte"><figcaption><p>Point d’entrée des paramètres de collecte</p></figcaption></figure>

### 2. Définir la destination

* **Adresse du contrat du token** : laissez vide pour collecter du TON ; saisissez l’adresse du contrat principal Jetton pour collecter ce token.
* **Collecter vers** : l’adresse qui recevra les actifs ; tous les portefeuilles sources sélectionnés y seront transférés.
* **Montant par portefeuille** : laissez vide pour collecter **tout le solde** de l’actif ; vous pouvez aussi indiquer un montant fixe.
* **Actif collecté** : la page indique si le TON ou un Jetton est sélectionné, ainsi que les frais de service estimés.

Lors d’une collecte de TON, les frais de service et le gas réseau sont prélevés sur les portefeuilles sources ; en collecte totale, le dernier transfert emporte le solde restant, si bien que le solde final du portefeuille source est de 0.

<figure><img src="../.gitbook/assets/ton-batch-collect-target-2026-12.png" alt="Définition de la destination"><figcaption><p>Cadre rouge : saisissez l’adresse de collecte</p></figcaption></figure>

### 3. Importer les portefeuilles sources

Dans « Importer les portefeuilles sources », collez les phrases de récupération ou les clés privées, une par ligne. Les clés restent uniquement en mémoire de la page pour la signature locale : rien n’est transmis, écrit sur disque ni envoyé à un serveur.

Après l’import, la page affiche « N portefeuilles reconnus » et « N portefeuilles exécutables », puis liste pour chacun l’adresse, la version du portefeuille et le solde. La capture ne montre que le résultat de la reconnaissance et la liste, jamais les phrases de récupération.

Les portefeuilles récemment générés peuvent apparaître comme « non activés » : la première collecte déploie et active automatiquement le portefeuille, qui doit contenir assez de TON pour ce premier déploiement et pour le gas ; la page indique le solde minimum.

<figure><img src="../.gitbook/assets/ton-batch-collect-wallets-2026-12.png" alt="Import des portefeuilles sources"><figcaption><p>Cadre rouge : nombre reconnu / exécutable ; en dessous, la liste des portefeuilles</p></figcaption></figure>

### 4. Vérifier les frais et lancer la collecte

* **Frais de service** : 0.02 TON par portefeuille collecté avec succès ;
* **Budget de frais réseau** : environ 0.001 TON/portefeuille ;
* seuls les portefeuilles collectés avec succès sont facturés ; les adresses en erreur ne sont pas débitées.

Après avoir vérifié l’adresse de destination, le nombre de portefeuilles exécutables et le total des frais, cliquez sur « Lancer la collecte ». L’outil signe et envoie portefeuille par portefeuille, puis affiche le résultat de chacun.

<figure><img src="../.gitbook/assets/ton-batch-collect-ready-2026-12.png" alt="Lancement de la collecte"><figcaption><p>Cadre rouge : vérifiez les frais ci-dessus, puis cliquez sur « Lancer la collecte »</p></figcaption></figure>

## Résultat et points importants

* La page indique un succès et le solde de l’adresse de destination augmente : la collecte de ce portefeuille est terminée.
* Une page traite jusqu’à 200 portefeuilles ; au-delà, procédez par étapes.
* Chaque portefeuille collecté avec succès coûte 0.02 TON de frais de service, plus le gas réseau ; les portefeuilles en échec ne sont pas facturés.
* Après une collecte totale du TON, le solde du portefeuille source tombe à 0 ; pour conserver un peu de gas, indiquez un montant fixe dans « Montant par portefeuille ».
* Les clés privées restent locales, mais utilisez de préférence des portefeuilles temporaires dédiés et faites un essai sur quelques portefeuilles.

## Questions fréquentes

### Q : Les clés privées sont-elles transmises ?

**R :** Non. Les clés restent uniquement en mémoire de la page pour la signature locale ; elles ne sont ni transmises, ni écrites sur disque, ni envoyées à un serveur.

### Q : Pourquoi certains portefeuilles échouent-ils ?

**R :** Les causes fréquentes : solde insuffisant pour les frais de service et le gas, adresse ou clé mal formée, réseau congestionné. Corrigez d’abord les adresses en erreur, puis relancez.

### Q : À quoi correspondent les 0.02 TON ?

**R :** Aux frais de service de chaque portefeuille collecté avec succès ; le gas réseau s’y ajoute, et les portefeuilles en échec ne sont pas facturés.

### Q : Peut-on laisser un peu de solde sur le portefeuille source ?

**R :** Oui. Indiquez un montant fixe dans « Montant par portefeuille » : l’outil ne transfère que ce montant, le reste demeure sur le portefeuille source.

### Q : Une collecte de Jetton emporte-t-elle aussi le TON ?

**R :** Les TON ne sont pas transférés, mais chaque portefeuille source doit tout de même contenir du TON pour payer le gas réseau.

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoignez le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [Abonnez-vous à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et investir ou trader ces actifs comporte un risque majeur. **Investissez avec prudence.**
