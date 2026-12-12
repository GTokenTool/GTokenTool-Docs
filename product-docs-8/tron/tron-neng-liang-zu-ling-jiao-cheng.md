# Louer de l’énergie sur Tron

**[Ouvrir l'outil](https://tron.gtokentool.com/energy)** <!-- tool-cta -->

L’outil de location d’énergie de GTokenTool permet d’acheter de l’énergie Tron à l’heure : choisissez la quantité et la durée, payez avec votre portefeuille, et l’énergie est déléguée à l’adresse payeuse en **6 secondes** environ. Un transfert TRC-20 consomme environ 32,000 d’énergie : louer de l’énergie revient généralement moins cher que brûler des TRX.

La location minimale est de **65,000** d’énergie par commande, jusqu’à **2,000,000,000** ; les durées disponibles sont 15 minutes, 1 heure, 3 heures et 1 jour. Le prix suit le marché, avec un plafond de **100 sun / unité d’énergie** : au-delà, la commande est bloquée.

## Prérequis

1. TronLink, ou n’importe quel portefeuille de navigateur qui injecte l’objet Tron.
2. Assez de TRX dans le portefeuille pour payer la location et les frais de réseau ; l’énergie est déléguée à l’adresse qui effectue le paiement.
3. Déterminez votre besoin : un transfert TRC-20 ordinaire consomme environ 32,000 d’énergie, et une commande démarre à 65,000.
4. Sélectionnez le réseau « Mainnet ».

## Étapes

### 1. Ouvrir la page de location d’énergie

Ouvrez la page : [https://tron.gtokentool.com/energy](https://tron.gtokentool.com/energy)

La page affiche le prix du marché de l’énergie, les quantités minimale et maximale par commande et les durées disponibles.

<figure><img src="../.gitbook/assets/en-tron2-energy-form.png" alt="Commande de location d’énergie"><figcaption><p>Indiquez la quantité et la durée</p></figcaption></figure>

### 2. Connecter le portefeuille

Cliquez sur « Connecter le portefeuille » en haut à droite et autorisez TronLink. L’énergie est déléguée à l’adresse du portefeuille qui paie ; le champ « Destination du paiement » affiche l’adresse d’encaissement du fournisseur, rien à y saisir.

### 3. Saisir la quantité

Dans « Quantité louée », indiquez le nombre d’unités d’énergie voulu, entre 65,000 et 2,000,000,000 par commande. Des boutons rapides permettent d’ajouter 65,000, 100,000 ou 1,000,000 d’énergie.

### 4. Choisir la durée

Les durées disponibles sont 15 minutes, 1 heure, 3 heures et 1 jour. Louer plus longtemps ne coûte qu’un peu plus cher : choisissez selon votre besoin réel.

### 5. Vérifier le devis

Une fois le formulaire rempli, le panneau de droite affiche le récapitulatif de la commande, le montant à payer et le nombre de transferts estimés. Le devis est calculé à prix fixe ; le prix réel est celui du marché au moment de la commande, protégé par le plafond de 100 sun / unité d’énergie.

Exemple : 100,000 d’énergie pour 1 heure donne un devis d’environ **8.75 TRX**, soit environ 3 transferts TRC-20 ordinaires.

<figure><img src="../.gitbook/assets/en-tron2-energy-quote.png" alt="Devis d’énergie"><figcaption><p>Récapitulatif, montant à payer et nombre de transferts estimés</p></figcaption></figure>

### 6. Payer et vérifier la réception

Cliquez sur « Payer maintenant » et confirmez la transaction dans le portefeuille. Une fois le paiement effectué, l’énergie arrive en général en 6 secondes environ ; la page interroge le réseau pendant 90 secondes au maximum. Dès réception, vous pouvez reprendre vos transactions.

{% hint style="info" %}
L’énergie est un droit d’usage acheté pour une durée fixe : elle expire automatiquement à échéance, sans staking de TRX ni délai de déblocage.
{% endhint %}

## Résultat et points importants

* L’énergie s’achète au prix du marché, à partir de 65,000 par commande, avec un plafond de 100 sun / unité d’énergie.
* La commande n’est créée que si elle peut être exécutée au prix annoncé ; les exécutions partielles ne sont pas acceptées et une location échouée n’est pas facturée.
* L’énergie est déléguée à l’adresse du portefeuille payeur et arrive en général en 6 secondes environ.
* Un transfert TRC-20 consomme de l’énergie ; la bande passante ne couvre que le volume de la transaction. Gardez tout de même un peu de TRX dans le portefeuille.
* L’énergie expire à échéance : repassez une commande pour continuer à l’utiliser.

## Questions fréquentes

### Q : Une location échouée est-elle facturée ?

**R :** Non. La commande n’est créée que si elle peut être exécutée ; les exécutions partielles ne sont pas acceptées et une location non aboutie n’entraîne aucun frais.

### Q : Faut-il staker des TRX pour louer de l’énergie ?

**R :** Non. Vous achetez de l’énergie pour une durée fixe, elle expire à échéance : pas de staking, pas de délai de déblocage.

### Q : Pourquoi un minimum de 65,000 ?

**R :** Le marché refuse les commandes de 64,000 et moins ; l’outil fixe donc le seuil à 65,000 pour éviter de soumettre une commande vouée à l’échec.

### Q : Au bout de combien de temps l’énergie arrive-t-elle ?

**R :** En général en 6 secondes environ. La page interroge le réseau pendant 90 secondes au maximum et vous indique dès réception que vous pouvez continuer.

### Q : Faut-il de l’énergie ou de la bande passante ?

**R :** Un transfert TRC-20 consomme de l’énergie, la bande passante ne couvrant que le volume de la transaction. Si l’une des deux ressources manque, la transaction échoue : gardez donc un peu de TRX dans le portefeuille.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
