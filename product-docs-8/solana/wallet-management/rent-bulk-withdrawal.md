---
description: "Fermer des comptes et récupérer le rent en mode « Importer des portefeuilles par lots » de la page de récupération du rent ; frais de service de 5 %."
---

# Solana : récupérer le rent par lots

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/walletManagement/rentRecovery?mode=batch)** <!-- tool-cta -->

La récupération du rent par lots et la récupération du rent sur le « Portefeuille actuel » sont deux onglets du **même outil**. L’entrée par lots redirige vers :

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery` redirige également vers cette adresse.)

Dans ce mode, vous pouvez importer les clés privées de plusieurs portefeuilles, puis scanner et fermer les comptes inactifs en une seule fois. Les frais de service restent de **5 %** du montant récupéré. La page précise : chaque adresse nécessite environ **0.00001 GAS** et un solde supérieur à **0.001 SOL** pour lancer la récupération ; **un portefeuille payeur est recommandé**, c’est lui qui règle le GAS. **L’USDC n’est pas récupéré.**

## Tutoriel vidéo

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), pour la connexion et, éventuellement, le paiement du GAS.
2. La liste des clés privées des portefeuilles à récupérer (une par ligne), ou un fichier à importer.
3. Un portefeuille payeur ou suffisamment de SOL sur chaque portefeuille concerné (le paiement délégué est recommandé).
4. Choisissez le réseau **Solana Mainnet**. Les captures de démonstration peuvent ne pas correspondre à une connexion réelle : sélectionnez bien le mainnet.

## Étapes

### 1. Ouvrir le mode par lots

Ouvrez : [https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

Vérifiez que vous êtes bien sur l’onglet « Importer des portefeuilles par lots » : le titre reste « Fermer des comptes et récupérer du SOL », avec un sous-texte sur la fermeture groupée des comptes inactifs et la récupération du rent.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Formulaire de récupération du rent par lots"><figcaption><p>Import de portefeuilles par lots : frais de service, import et fermeture de tous les comptes</p></figcaption></figure>

Vous pouvez aussi y accéder en changeant d’onglet depuis la page de [récupération du rent](rent-withdrawal.md).

### 2. Importer les portefeuilles

Cliquez sur « Importer un portefeuille », puis choisissez « Assistant portefeuille local » ou « Import manuel de portefeuille ». En import manuel, collez les clés privées ligne par ligne ou importez un fichier ; le système déduplique les doublons. Vous pouvez cocher « Enregistrer également dans l’assistant portefeuille local ».

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Fenêtre d'import par lots"><figcaption><p>Fenêtre d'import de portefeuilles (une clé privée par ligne)</p></figcaption></figure>

{% hint style="warning" %}
La clé privée ne sert qu’à signer en local. Après avoir utilisé une fonction impliquant des clés privées, changez de portefeuille sans tarder ; ne négligez pas la sécurité par simple commodité.
{% endhint %}

Après l’import, la page affiche l’adresse du portefeuille, le nombre total de comptes, le nombre de comptes vides, le SOL récupérable, le statut et le solde. Cliquez sur « Actualiser les portefeuilles » pour relancer le scan.

### 3. Choisir l’étendue de fermeture

Par défaut, seuls les comptes vides sont traités. Si vous activez « Fermer tous les comptes », tous les comptes détectés sont fermés — **les comptes non vides voient d’abord leurs tokens détruits**, et pas seulement les comptes vides. Ne l’activez qu’après avoir confirmé qu’aucun actif n’a de valeur.

### 4. Paiement délégué du GAS et adresse de réception (recommandé)

Activez « Paiement délégué du GAS (recommandé) » pour qu’un portefeuille bien approvisionné règle le GAS nécessaire à chaque adresse.

L’« Adresse de réception » permet d’envoyer le SOL récupéré vers une adresse précise ; laissez vide pour le renvoyer vers le compte concerné. Vous pouvez aussi choisir « Portefeuille actuel ».

### 5. Confirmer la récupération

Vérifiez le récapitulatif (nombre total de comptes, SOL récupérable, nombre de comptes sélectionnés, etc.), cliquez sur « Récupérer », puis signez. Une fois terminé, cliquez sur « Actualiser les portefeuilles » pour vérifier le statut.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Liste des portefeuilles par lots"><figcaption><p>Liste des portefeuilles : adresse, nombre de comptes, SOL récupérable et statut</p></figcaption></figure>

{% hint style="danger" %}
1. Fermer un compte non vide détruit les tokens / NFT qu’il contient, sans retour possible.
2. Le montant récupéré ne dépend pas du nombre de tokens du compte, seulement du rent restitué à la fermeture.
3. Le montant estimé peut différer légèrement du montant réel.
4. Chaque adresse nécessite environ 0.00001 GAS et un solde supérieur à 0.001 SOL ; le paiement délégué est recommandé.
5. L’USDC n’est pas récupéré.
{% endhint %}

## Résultats et points importants

* Le statut est mis à jour et les SOL arrivent (sur l’adresse d’origine ou l’adresse de réception indiquée) : vérifiez sur [Solscan](https://solscan.io).
* Les frais de service sont de 5 % ; la ligne « Frais » de la page fait foi.
* La logique de fermeture des comptes est la même qu’en mode « Portefeuille actuel » ; la différence est la prise en charge de plusieurs clés privées en une fois.

## Questions fréquentes

### Q : Peut-on regrouper le rent sur une seule adresse ?

**R :** Oui. Renseignez l’« Adresse de réception » ; si vous la laissez vide, le rent retourne sur chaque compte concerné.

### Q : Peut-on récupérer le rent si les portefeuilles importés n’ont pas de SOL ?

**R :** Oui, à condition d’activer le paiement délégué du GAS : le portefeuille payeur règle alors les frais de réseau. Vérifiez qu’il est suffisamment approvisionné.

### Q : Quelle différence avec la récupération du rent sur le « Portefeuille actuel » ?

**R :** Ce sont deux onglets de la même page. Le mode portefeuille actuel traite le portefeuille connecté ; le mode par lots permet d’importer plusieurs clés privées et de tout traiter en une fois.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, changer ou annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif uniquement. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion présent sur cette plateforme. Les prix des actifs virtuels sont très volatils et le trading d’actifs virtuels comporte un risque élevé. **Investissez avec prudence.**
