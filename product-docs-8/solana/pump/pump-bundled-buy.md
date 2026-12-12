---
description: "Achetez un token pump.fun avec plusieurs portefeuilles importés dans un même Jito Bundle."
---

# Achat en un clic sur Pump

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/pump/pumpBuy)** <!-- tool-cta -->

« Achat par lots avec des portefeuilles importés » permet à plusieurs portefeuilles d’acheter ensemble, via un routage, dans un même Jito Bundle. La page indique : environ **10** portefeuilles maximum pour la plateforme interne Pump et PumpSwap, environ **15** pour Raydium ; **0.005 SOL** de frais de service par portefeuille (0.001 SOL pour les abonnés), payés avec le pourboire Jito par le **premier portefeuille importé** ; slippage fixé à 100 %.

## Tutoriel vidéo

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Prérequis

1. Un portefeuille Solana ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), sur le réseau **Solana Mainnet**.
2. L’adresse du token à acheter, ainsi que les portefeuilles importés qui serviront à l’achat.
3. Pour chaque portefeuille, prévoir selon le guide de la page : le montant d’achat de la ligne × 1.01, plus environ 0.007 SOL de frais de réseau (gas) ; le premier portefeuille importé doit en plus couvrir le total des frais de service et le pourboire Jito.
4. **Frais (selon l’affichage actuel de la page)** : frais affichés **0.005 SOL** ; paliers de pourboire (bribe) par défaut **0.0001** / rapide **0.0003** / ultra-rapide **0.0008** SOL.

## Étapes

### 1. Ouvrir la page d’achat par lots avec des portefeuilles importés

Ouvrez : [https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

Le titre de la page est « Achat par lots avec des portefeuilles importés ». Cliquez sur **Connect** pour connecter le portefeuille.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="Page Achat par lots avec des portefeuilles importés, non connectée"><figcaption><p>Page avant connexion : token à acheter, liste des portefeuilles et pourboire d’accélération</p></figcaption></figure>

### 2. Renseigner le token à acheter

Dans « 01 Token à acheter », saisissez ou sélectionnez le token en suivant l’indication « Sélectionnez ou saisissez l’adresse du token ».

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Champ du token à acheter vide"><figcaption><p>Sélectionner ou saisir l’adresse du token à acheter</p></figcaption></figure>

### 3. (Facultatif) Acheter vers une adresse spécifique

« Acheter les tokens vers une adresse spécifique (facultatif) » précise : les TOKEN achetés vont vers l’adresse indiquée ; si le champ reste vide, ils sont achetés sur le compte correspondant. Le bouton « Portefeuille actuel » est disponible (selon les indications de la page).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Champ facultatif d’adresse de réception"><figcaption><p>Adresse de réception facultative ; si elle est vide, l’achat se fait sur le compte importé correspondant</p></figcaption></figure>

### 4. Importer les portefeuilles et saisir les quantités

Dans « 02 Liste des portefeuilles », cliquez sur « Importer des portefeuilles ». L’état vide indique qu’aucun portefeuille n’est importé et invite à cliquer sur « Importer des portefeuilles ». Les colonnes du tableau sont : #, adresse, solde SOL, quantité d’achat, action. La zone de total affiche le nombre d’adresses, le solde SOL et la quantité totale achetée.

{% hint style="warning" %}
Les clés privées sont utilisées localement, uniquement pour la signature. Ne les transmettez à personne. Après l’import, utilisez « Actualiser les portefeuilles » pour vérifier les soldes, puis saisissez la quantité d’achat de chaque ligne.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Liste des portefeuilles d’achat vide"><figcaption><p>Après l’import, saisissez la quantité de chaque ligne ; la liste est vide tant qu’aucun portefeuille n’est importé</p></figcaption></figure>

### 5. Définir le pourboire et envoyer

Dans « 03 Pourboire d’accélération », choisissez par défaut / rapide / ultra-rapide ou un pourboire personnalisé. Sans connexion, le bouton affiche **Connect** ; une fois connecté et la quantité totale vérifiée, envoyez avec le bouton de la page et confirmez dans le portefeuille. Si le bundle n’est pas inclus on-chain, aucun frais de service ni pourboire n’est facturé, selon le guide (ce tutoriel ne montre pas de capture de hash de réussite).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Pourboire d’accélération et frais de 0.005 SOL"><figcaption><p>Choisir le palier de pourboire ; les frais affichent 0.005 SOL</p></figcaption></figure>

## Résultat et points importants

* Tous les ordres d’achat partent dans un seul Jito Bundle : tout ou rien.
* Le premier portefeuille importé doit couvrir les frais de service × nombre de portefeuilles, le pourboire Jito et, si une adresse de réception est renseignée, le loyer éventuel du compte de token.
* Les montants d’achat peuvent différer d’un portefeuille à l’autre ; une ligne vide empêche généralement l’envoi.
* La page détermine automatiquement si le token est encore sur la bonding curve ou déjà sur PumpSwap ; un token en cours de migration peut être impossible à acheter.

## Questions fréquentes

### Q : Combien de SOL prévoir par portefeuille ?

**R :** Le guide de la page indique : au moins le montant de la ligne × 1.01, plus 0.007 SOL de frais de réseau. Le premier portefeuille importé paie en plus les frais de service et le pourboire Jito.

### Q : Tous les portefeuilles doivent-ils acheter le même montant ?

**R :** Non. Chaque adresse importée a son propre champ de quantité d’achat.

### Q : Combien de portefeuilles au maximum ?

**R :** L’introduction et le guide indiquent : 10 pour la plateforme interne Pump et PumpSwap, 15 pour Raydium. Fiez-vous aux indications actuelles de la page.

### Q : Un bundle échoué entraîne-t-il des frais de service et un pourboire ?

**R :** Selon la page, les frais de service et le pourboire font partie de la transaction groupée : si le bundle n’est pas inclus on-chain, ils ne sont pas prélevés. Seules les transactions réellement incluses paient leurs frais de réseau.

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
