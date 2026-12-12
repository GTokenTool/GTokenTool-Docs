---
description: "Convertir du SOL en WSOL et inversement, à 1:1 ; la page indique une gratuité limitée dans le temps, et le déballage n'est possible que pour la totalité."
---

# Échanger du WSOL

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/walletManagement/WSOL)** <!-- tool-cta -->

L’outil d’**échange de WSOL** de GTokenTool convertit du SOL natif en Wrapped SOL (WSOL) et inversement, au taux **1 SOL = 1 WSOL**, sans passer par un AMM et sans slippage. Utile lorsque vous avez besoin de WSOL pour la DeFi, le market making ou des transactions par lots.

Les frais affichés sur la page sont **gratuits pour une durée limitée** (aucun frais de service). Le premier emballage de SOL en WSOL crée automatiquement un compte de token WSOL, qui immobilise environ **0.00204 SOL** de rent ; ce montant est restitué lors du déballage et de la fermeture du compte. Pour des raisons mécaniques, **WSOL → SOL n’est possible que pour la totalité du solde**.

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Pour l’emballage, assez de SOL (montant à emballer, rent et frais de réseau) ; pour le déballage, du WSOL dans le portefeuille.
3. Choisissez le réseau **Solana Mainnet**. Les captures de démonstration peuvent afficher « Connect » sans connexion réelle : connectez le portefeuille et sélectionnez le mainnet.

## Étapes

### 1. Ouvrir l’échange de WSOL et connecter le portefeuille

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

Le sens par défaut est **SOL → WSOL**.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="Formulaire d'emballage WSOL"><figcaption><p>Sens de l'emballage : SOL en haut, WSOL en bas</p></figcaption></figure>

### 2. Saisir le montant et confirmer l’emballage

Saisissez le montant, ou utilisez **25 % / 50 % / 75 % / MAX**. Vérifiez que le taux est bien de 1:1, puis cliquez sur connecter / confirmer et signez dans le portefeuille.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="Confirmation de l'emballage"><figcaption><p>1 SOL = 1 WSOL ; confirmez puis signez</p></figcaption></figure>

### 3. Basculer vers le déballage (WSOL → SOL)

Cliquez sur la flèche « Échanger » au centre pour passer à WSOL → SOL. Les boutons de pourcentage disparaissent ; la page rappelle systématiquement que WSOL vers SOL ne se fait que pour la totalité.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="Sens de déballage WSOL"><figcaption><p>Basculer vers WSOL → SOL (totalité uniquement)</p></figcaption></figure>

{% hint style="warning" %}
Le déballage ne se fait que pour la totalité. Si vous ne voulez convertir qu’une partie de vos WSOL, passez d’abord par un autre outil, ou n’emballez que la quantité nécessaire.
{% endhint %}

### 4. Confirmer le déballage

Confirmez puis signez. Si le déballage réussit et que le compte WSOL est fermé, le rent immobilisé précédemment est restitué.

## Résultats et points importants

* Les soldes SOL / WSOL du portefeuille évoluent comme prévu : vérifiez sur [Solscan](https://solscan.io).
* Les frais sont ceux indiqués sur la page (« gratuits pour une durée limitée ») ; les frais de réseau restent prélevés on-chain.
* Les quelque 0.00204 SOL de rent du premier emballage sont restitués à la fermeture du compte WSOL (déballage total).

## Questions fréquentes

### Q : Y a-t-il du slippage ?

**R :** Non. Il s’agit d’un emballage / déballage à 1:1, sans passage par un AMM.

### Q : Pourquoi ne peut-on pas déballer seulement une partie ?

**R :** Cela tient au fonctionnement du compte WSOL : la page impose une conversion de la totalité.

### Q : Pourquoi mon SOL diminue-t-il un peu lors de l’emballage ?

**R :** En plus du montant emballé, la création du compte WSOL lors du premier emballage nécessite environ 0.00204 SOL de rent, auxquels s’ajoutent les frais de réseau.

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
