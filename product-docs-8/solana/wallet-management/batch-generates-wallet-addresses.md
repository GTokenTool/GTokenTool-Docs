---
description: "Générer en local des adresses et clés privées Solana par lots, avec export Excel et sans frais de service."
---

# Solana : créer des adresses de portefeuille par lots

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/walletManagement/batchCreateWallet)** <!-- tool-cta -->

L’outil de **génération de portefeuilles par lots** de GTokenTool génère plusieurs adresses et clés privées Solana directement dans le navigateur : indiquez la quantité, cliquez sur « Générer les portefeuilles », puis sur « Exporter en Excel ». Pratique pour constituer une matrice d’adresses temporaires ou distribuer un airdrop.

Les frais de service de la plateforme sont **nuls**. La génération se fait entièrement en local : la plateforme ne peut récupérer ni la phrase de récupération ni la clé privée.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=7WbdDzfv_20" %}

## Prérequis

1. Un simple navigateur sur ordinateur ou mobile suffit (cet outil **ne nécessite pas de connecter un portefeuille**).
2. Exportez et sauvegardez immédiatement le résultat ; utilisez ces portefeuilles comme portefeuilles temporaires et n’y stockez pas vos actifs principaux.
3. Choisissez le réseau **Solana Mainnet**. Les captures de démonstration peuvent afficher « Connect » sans connexion réelle : cet outil ne demande aucune connexion.

## Étapes

### 1. Ouvrir la page de génération de portefeuilles par lots

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

En haut à droite, vérifiez que le sélecteur de langue affiche « Chinois » et que le réseau est **Solana Mainnet**. La page rappelle que la génération des portefeuilles se fait entièrement sur votre ordinateur.

<figure><img src="../../.gitbook/assets/01-batch-create-wallet-form.png" alt="Formulaire de génération de portefeuilles par lots"><figcaption><p>Générer des adresses de portefeuille SOL par lots (quantité / générer / exporter en Excel)</p></figcaption></figure>

### 2. Saisir la quantité et générer

Dans « Saisir la quantité », indiquez le nombre de portefeuilles à générer, puis cliquez sur « Générer les portefeuilles ». La page liste les adresses et les clés privées (base58).

{% hint style="warning" %}
Le résultat contient des clés privées. Ne faites pas de capture d’écran à partager et n’opérez pas sur un appareil non fiable. Exportez une sauvegarde dès la génération terminée.
{% endhint %}

### 3. Exporter en Excel et sauvegarder

Cliquez sur « Exporter en Excel » pour enregistrer les adresses et les clés privées en local. Vérifiez que le fichier s’ouvre correctement avant de fermer la page.

{% hint style="info" %}
Les clés privées et la génération restent côté front-end, en local : la plateforme ne stocke pas vos clés. Les portefeuilles générés sont destinés à un usage temporaire et peuvent être abandonnés ensuite ; pour un usage durable, vous devez les sauvegarder vous-même correctement.
{% endhint %}

## Résultats et points importants

* La page liste les adresses et les clés privées et le fichier Excel s’ouvre pour vérification : la génération est terminée.
* Les frais de service sont nuls ; les opérations on-chain ultérieures nécessitent tout de même des SOL pour les frais de réseau.
* Ne stockez jamais d’actifs importants sur une clé privée non sauvegardée.

## Questions fréquentes

### Q : Les portefeuilles générés incluent-ils une clé privée ? Comment l’exporter ?

**R :** Oui. Chaque portefeuille génère sa clé privée correspondante ; cliquez sur « Exporter en Excel » après la génération pour l’enregistrer.

### Q : Les clés privées sont-elles envoyées à la plateforme ?

**R :** Non. La génération et le traitement des clés privées se font dans votre navigateur, en local ; la plateforme ne les téléverse ni ne les conserve.

### Q : Puis-je y stocker mes actifs principaux ?

**R :** Ce n’est pas recommandé. Considérez-les comme des portefeuilles temporaires ; pour un usage durable, sauvegardez la clé privée / la phrase de récupération hors ligne et vérifiez que la sauvegarde est complète.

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
