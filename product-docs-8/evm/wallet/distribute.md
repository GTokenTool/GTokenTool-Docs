---
description: "Financez une série de nouveaux portefeuilles depuis une adresse unique en passant par plusieurs relais, avec des montants et des délais aléatoires."
---

# Transferts anonymes

**[Ouvrir l'outil](https://www.gtokentool.com/fr/wallet/distribute?chainId=56)** <!-- tool-cta -->

Le transfert anonyme envoie des fonds de démarrage à une série de nouveaux portefeuilles depuis une adresse approvisionnée, mais sans que cette même adresse ne les alimente directement : l’argent passe par plusieurs adresses relais, avec des montants et des intervalles aléatoires, et chaque adresse reçoit sa propre transaction. L’objectif est de casser le lien visuel entre l’émetteur et un groupe d’adresses.

Trois étapes : générer les relais, envoyer les fonds, suivre la progression.

## Prérequis

1. La page de l’outil portefeuille EVM : [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. La clé privée du portefeuille émetteur, avec assez de BNB pour couvrir les montants, les frais de service et le gas de chaque saut.
3. Les adresses destinataires des fonds de démarrage.
4. Le nombre de relais : 1 à 5 en général ; pour des montants importants et plus de discrétion, vous pouvez en ajouter, mais chaque relais supplémentaire coûte du gas et du temps.

## Étapes

### 1. Générez les portefeuilles relais

À l’étape 01, indiquez le nombre de relais, puis cliquez sur « Générer 1 relais » ou lancez la génération pour le nombre saisi. Les relais sont créés localement, rien à préparer en amont.

<figure><img src="../../.gitbook/assets/wallet-distribute-step1.png" alt=""><figcaption><p>Étape 01 : saisie du nombre de relais et génération des portefeuilles relais</p></figcaption></figure>

Une fois la génération faite, la page affiche la phrase de récupération. Vérifiez qu’elle est bien sauvegardée hors ligne, cochez « J’ai sauvegardé la phrase de récupération », puis passez à l’étape suivante.

<figure><img src="../../.gitbook/assets/wallet-distribute-generated.png" alt=""><figcaption><p>Sauvegarde de la phrase de récupération après génération des relais</p></figcaption></figure>

### 2. Envoyez les fonds

À l’étape 02, renseignez :

* **Clé privée du portefeuille émetteur** : l’adresse qui détient l’argent.
* **Montant à envoyer** : la somme à sortir de ce portefeuille ; « Tout envoyer » le vide entièrement.
* **Adresse de réception** : le portefeuille final ou l’adresse de dépôt d’un exchange.

La page affiche le gas des relais, les frais de service, le gas du portefeuille émetteur et le montant estimé à l’arrivée.

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>Étape 02 : portefeuille émetteur, montant et adresse de réception</p></figcaption></figure>

### 3. Suivez la progression

Cliquez sur « Envoyer les fonds » et confirmez chaque transaction comme indiqué. À l’étape 03, vous suivez l’avancement et l’état de chaque saut.

## Résultat et points importants

* Chaque relais supplémentaire coûte 0.0001 BNB, auquel s’ajoute le gas de chaque saut ; sur les autres chaînes, il faut 0.0001 de la monnaie native.
* Plus il y a de relais, plus le traçage est difficile, mais plus l’opération est lente et coûteuse ; 1 à 5 relais suffisent généralement.
* Cela ne fait que réduire le lien direct entre les adresses : l’anonymat absolu n’existe pas on-chain, et les habitudes de montant et de calendrier peuvent encore être analysées.
* La phrase de récupération des relais doit impérativement être conservée hors ligne : si vous la perdez, l’opération peut rester bloquée et les fonds immobilisés sur les adresses relais.

## Questions fréquentes

### Q : L’intraçabilité totale est-elle garantie ?

**R :** Non. L’outil atténue le lien direct le plus évident, mais une analyse on-chain peut encore regrouper les adresses à partir d’autres indices.

### Q : Combien de niveaux de relais faut-il ?

**R :** Un seul niveau suffit en général : les fonds passent par un relais, qui les répartit ensuite. Chaque niveau supplémentaire ralentit et renchérit l’opération.

### Q : Comment sont calculés les frais ?

**R :** 0.0001 BNB par relais ajouté, plus le gas de chaque saut ; sur les autres chaînes, 0.0001 de la monnaie native.

### Q : Que faire si la phrase de récupération est perdue ?

**R :** L’opération risque de ne pas pouvoir reprendre et les fonds de rester bloqués sur les adresses relais. Sauvegardez-la hors ligne dès la génération, ne la laissez pas uniquement dans le navigateur.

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
