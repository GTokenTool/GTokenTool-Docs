---
description: "Déplacez en une fois la monnaie native et les tokens de plusieurs anciens portefeuilles vers une nouvelle adresse : d’abord les tokens, la monnaie native en dernier."
---

# Migrer les actifs d’un portefeuille

**[Ouvrir l'outil](https://www.gtokentool.com/fr/wallet/migrate?chainId=56)** <!-- tool-cta -->

La migration déplace les tokens et la monnaie native d’anciens portefeuilles vers une nouvelle adresse : elle commence par scanner les actifs, vous fait vérifier la liste, puis confirme le transfert. La monnaie native part en dernier, avec de quoi payer le gas.

## Prérequis

1. La page de l’outil portefeuille EVM : [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. Les clés privées des portefeuilles sources, une par ligne ; plusieurs anciens portefeuilles peuvent être migrés en une fois.
3. L’adresse de destination : tous les actifs des portefeuilles sources y sont rassemblés.
4. Si un portefeuille source ne contient que des tokens, sans monnaie native, prévoyez un portefeuille qui avancera le gas.
5. Frais de service : 0.0001 BNB par token, plus les frais de réseau (gas).

## Étapes

### 1. Renseignez les clés privées sources et l’adresse de destination

Saisissez une clé privée par ligne dans « Clés privées des portefeuilles sources », puis l’adresse du nouveau portefeuille dans « Adresse de destination ». Une adresse copiée depuis la page de retrait de Binance, sans `0x`, se colle telle quelle.

<figure><img src="../../.gitbook/assets/wallet-migrate-form.png" alt=""><figcaption><p>Saisie des clés privées sources et de l’adresse de destination</p></figcaption></figure>

### 2. Activez l’avance de gas si besoin

Lorsqu’un portefeuille source ne contient que des tokens et plus de monnaie native pour le gas, activez « Un portefeuille avance le gas ». Ce portefeuille se contente d’envoyer au portefeuille source juste la monnaie native nécessaire ; le portefeuille source signe lui-même sa transaction, sa clé privée n’est jamais transmise au prêteur.

### 3. Réglez les critères de scan et lancez-le

* **Migrer uniquement les actifs ≥ (U)** : 0 signifie tout migrer ; les tokens sans cotation sont exclus du filtre.
* **Montant de BNB à laisser sur le portefeuille source** : 0 signifie ne rien laisser ; indiquez une valeur pour garder de la monnaie native.
* **Ajouter des contrats de tokens** : collez l’adresse du contrat pour réintégrer un token oublié par le scan.
* **Inclure les tokens à risque** : par défaut, les tokens poubelles d’airdrop et les honeypots sont ignorés ; activez l’option pour tout migrer.

Cliquez sur « Scanner les actifs » : la page liste les tokens, les soldes, les décimales et les frais de service.

<figure><img src="../../.gitbook/assets/wallet-migrate-scan.png" alt=""><figcaption><p>Vérification de la liste des actifs après le scan</p></figcaption></figure>

### 4. Vérifiez la liste et migrez

Validez chaque actif à migrer ; les tokens à risque sont exclus par défaut et peuvent être réintégrés une fois vérifiés. Confirmez, puis signez comme indiqué : les tokens partent d’abord, la monnaie native en dernier.

## Résultat et points importants

* Une transaction par actif, avec des frais de service calculés sur le nombre de tokens. La monnaie native part en dernier pour que chaque transaction précédente ait de quoi payer le gas.
* Le scan liste les tokens que l’adresse a cotoyés, puis la liste est vérifiée un par un on-chain ; un token manquant peut être ajouté à la main via son adresse de contrat.
* Les clés privées servent uniquement à signer localement dans le navigateur et ne sont jamais envoyées. Utilisez un portefeuille dédié à la migration et remplacez-le une fois l’opération terminée.
* Les tokens à risque ne sont pas migrés par défaut ; en cas de doute, testez d’abord avec un petit montant.

## Questions fréquentes

### Q : Comment les actifs sont-ils détectés ?

**R :** Le service d’indexation renvoie les tokens que l’adresse a cotoyés, puis la liste est vérifiée un par un on-chain ; un token manquant peut être ajouté à la main via son adresse de contrat.

### Q : Peut-on choisir les tokens à migrer ?

**R :** Oui, chaque ligne est sélectionnable ; les tokens à risque sont exclus par défaut et peuvent être réintégrés une fois vérifiés.

### Q : Une seule transaction ou plusieurs ?

**R :** Une par actif, avec des frais de service calculés sur le nombre de tokens ; la monnaie native part en dernier.

### Q : Que faire si le portefeuille source n’a pas de BNB pour le gas ?

**R :** Activez « Un portefeuille avance le gas » : un portefeuille approvisionné envoie au portefeuille source juste la monnaie native nécessaire.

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
