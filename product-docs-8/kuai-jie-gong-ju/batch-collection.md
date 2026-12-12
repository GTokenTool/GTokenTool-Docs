---
description: "Rassemblez en un clic les BNB ou tokens BEP20 détenus sur de nombreux portefeuilles vers une adresse principale, pour une gestion centralisée."
---

# Collecte groupée

L’**outil de collecte groupée** de **GTokenTool** concentre en un clic les actifs disséminés sur de nombreux portefeuilles. Il gère **la collecte d’un actif précis, l’import de clés privées de plusieurs adresses et l’exécution entièrement automatisée**, et regroupe ainsi instantanément des fonds éparpillés. Sa force : simplifier la gestion de trésorerie, accélérer fortement la consolidation et rester très simple à prendre en main. Il vise particulièrement les **investisseurs Web3, les habitués des airdrops et les équipes de gestion** qui pilotent une multitude de petits comptes, et devient l’outil indispensable pour rationaliser un parc de portefeuilles et récupérer les fonds efficacement.

## Tutoriel vidéo

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Prérequis

* Les clés privées des portefeuilles sources à vider, une par ligne.
* L’adresse de réception et l’actif à collecter.
* Conservez un peu de monnaie native sur chaque portefeuille source pour payer le gas.

## Étapes

### 1. Renseignez les paramètres de collecte

Ouvrez [Collecte groupée](https://gtokentool.com/collection?chainId=56). Laissez l’adresse de token vide pour collecter la monnaie native. Indiquez l’adresse cible dans « Collecter vers », et laissez « Montant par portefeuille » vide pour tout transférer après avoir gardé de quoi payer le gas.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Adresse du token, destination de la collecte et montant par portefeuille</p></figcaption></figure>

### 2. Importez les portefeuilles sources

Une clé privée par portefeuille, séparées par des retours à la ligne, des virgules ou des espaces. Les clés servent uniquement à signer localement, en mémoire de la page : elles ne sont ni envoyées ni écrites sur le disque. Après l’import, la page liste les portefeuilles reconnus et leurs soldes.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>Portefeuilles reconnus et soldes après l’import</p></figcaption></figure>

### 3. Lancez la collecte et confirmez dans le portefeuille

Vérifiez l’adresse cible et le nombre de portefeuilles, puis cliquez sur « Lancer la collecte ». Chaque portefeuille paie son propre gas ; ceux qui n’ont pas assez de fonds sont ignorés avec le motif affiché.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Lancement de la collecte après vérification</p></figcaption></figure>

## Résultat et points importants

* L’outil rassemble les actifs de plusieurs portefeuilles sources vers une seule adresse de réception.
* Les clés privées ne servent qu’à signer localement. Utilisez des comptes dédiés à la collecte, jamais un portefeuille contenant des fonds à long terme.
* Faites d’abord un essai avec un petit montant pour vérifier l’actif et l’adresse avant la collecte complète.

## Questions fréquentes

### Q : Quels actifs sont pris en charge ?

**R :** L’outil collecte les BNB de la chaîne BSC et n’importe quel token au standard BEP20. Une seule catégorie d’actif peut être collectée à la fois.

### Q : Peut-on récupérer des fonds envoyés à une mauvaise adresse ?

**R :** Une transaction on-chain est irréversible : une fois l’adresse soumise au réseau, elle ne peut plus être retirée ni modifiée. Vérifiez donc l’adresse de réception avec le plus grand soin.

### Q : Quels sont les frais ?

**R :** Sur le site EVM (BNB Chain, Ethereum, Base, etc.), la collecte groupée ne prélève aujourd’hui aucun frais de service : seuls les frais de réseau (gas) de chaque portefeuille sont dus. Laissez donc un peu de monnaie native sur chacun, sinon la transaction échoue. Sur les sites Solana, TON, Sui et Tron, la collecte suit les tarifs propres à chaque site, voir [Frais de service](../fu-wu-fei-yong.md).

### Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> Avertissement sur les risques et clause de non-responsabilité
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion proposé sur cette plateforme. Le cours des actifs virtuels est très volatil et investir ou négocier des actifs virtuels comporte des risques considérables. **Investissez avec prudence.**

