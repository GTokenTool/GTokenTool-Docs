---
description: "Même outil « Achat depuis de nouvelles adresses » ; désactivez « Revendre vers le portefeuille principal après l’achat » pour laisser les tokens sur les nouvelles adresses et augmenter le nombre d’adresses détentrices."
---

# Achat depuis de nouvelles adresses sur Pump (↑Holders)

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/pump/pumpMakerBuyers)** <!-- tool-cta -->

Cette page décrit l’utilisation avec « Revendre vers le portefeuille principal après l’achat » **désactivée** : les tokens achetés restent sur les nouvelles adresses, ce qui augmente l’activité de trading et le nombre d’achats depuis des adresses distinctes, tout en augmentant le nombre d’adresses détentrices. La collecte activée (par défaut) est décrite dans le guide Achat depuis de nouvelles adresses sur Pump (↑Makers). Vous pouvez ouvrir [Achat depuis de nouvelles adresses](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers). Les frais affichés en bas de page sont **0.001 SOL** ; le guide indique **0.001 SOL de frais de service par nouveau portefeuille**.

## Prérequis

1. Un ordinateur ou un téléphone, avec un portefeuille Solana installé ([installer Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. La clé privée du portefeuille de financement (à saisir uniquement sur la page officielle).
3. L’adresse de contrat du token à acheter.
4. Le portefeuille de financement doit couvrir le tampon d’approvisionnement, les montants d’achat, le pourboire, les frais de service et les frais de réseau ; la collecte désactivée, le système réserve aussi un peu de SOL sur les nouvelles adresses.
5. **Frais** : **0.001 SOL** ; le guide indique « 0.001 SOL de frais de service par nouveau portefeuille ». Paliers de pourboire (bribe) : **0.0001 / 0.0003 / 0.0008** SOL.

## Étapes

### 1. Ouvrir l’achat depuis de nouvelles adresses

Ouvrez : [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Le titre de la page est « Achat depuis de nouvelles adresses ». Désactivez « Revendre vers le portefeuille principal après l’achat » pour passer dans l’état décrit ici.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="Page Achat depuis de nouvelles adresses (collecte désactivée)"><figcaption><p>Ici, « Revendre vers le portefeuille principal après l’achat » est désactivée : les tokens restent sur les nouvelles adresses</p></figcaption></figure>

### 2. Choisir le token et le DEX

Dans « 01 Token à acheter », saisissez l’adresse du token ; le DEX sélectionné par défaut est **Pump**. Ces champs ne changent pas avec l’option de collecte.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Token à acheter et DEX"><figcaption><p>Saisir le token à acheter ; le DEX affiche Pump</p></figcaption></figure>

### 3. Renseigner le portefeuille de financement

Dans « 02 Portefeuille », saisissez la « Clé privée » et utilisez « Actualiser le solde » pour vérifier.

{% hint style="warning" %}
Ne saisissez votre clé privée que sur la page officielle. Avec la collecte désactivée, les nouvelles adresses détiennent des tokens et du SOL réservé : conservez d’autant plus soigneusement le tableau que le premier « Démarrer » peut télécharger.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Champ du portefeuille de financement vide"><figcaption><p>Zone de saisie de la clé privée du portefeuille de financement ; à vide, l’adresse et les soldes affichent --</p></figcaption></figure>

### 4. Désactiver la collecte et configurer les paramètres

Dans « 03 Paramètres d’achat », définissez le nombre d’adresses d’achat et le montant d’achat, puis mettez « Revendre vers le portefeuille principal après l’achat » sur **désactivé**. L’explication associée (texte d’origine) indique : les tokens achetés restent sur les nouvelles adresses, ce qui augmente l’activité de trading et le nombre d’achats depuis des adresses distinctes ainsi que le nombre d’adresses détentrices, et le système réserve un peu de SOL pour les transactions ou collectes ultérieures. Choisissez ensuite un palier de pourboire.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Paramètres d’achat avec collecte désactivée"><figcaption><p>« Revendre vers le portefeuille principal après l’achat » désactivée : vérifiez le montant d’achat et le pourboire</p></figcaption></figure>

### 5. Générer avec « Démarrer » puis confirmer les transactions

La version en ligne **ne propose pas** de bouton « Générer des portefeuilles ». Le contrôle équivalent est le bouton « Démarrer » non cliqué. La note associée (texte d’origine) indique : le premier clic génère de nouveaux portefeuilles et télécharge un tableau, le second confirme et lance les transactions. Frais : **0.001 SOL**.

La FAQ de la page ajoute : les clés privées des nouveaux portefeuilles sont-elles conservées ? / Non. Les nouveaux portefeuilles sont générés à la volée dans la page, le journal n’affiche que les adresses et les hash et aucun fichier de clés privées n’est exporté. L’explication près du bouton indique toutefois qu’un tableau est téléchargé au premier clic.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="Bouton Démarrer non cliqué et explication du téléchargement"><figcaption><p>Bouton « Démarrer » non cliqué et explication « le premier clic génère de nouveaux portefeuilles et télécharge un tableau » ; ce tutoriel ne clique pas sur ce bouton</p></figcaption></figure>

## Résultat et points importants

* La différence avec le guide Makers tient à l’option « Revendre vers le portefeuille principal après l’achat ».
* Désactiver la collecte augmente le nombre d’adresses détentrices ; les nouvelles adresses doivent conserver un peu de SOL pour les transactions ou collectes ultérieures.
* La FAQ de la page indique qu’aucun fichier de clés privées n’est exporté, alors que l’explication du bouton indique un téléchargement de tableau au premier clic ; conservez vous-même vos téléchargements locaux.

## Questions fréquentes

### Q : Quelle différence avec le guide Makers ?

**R :** Uniquement l’option de collecte : chez Makers elle est activée par défaut (les tokens reviennent au portefeuille principal) ; ici elle est désactivée (les tokens restent sur les nouvelles adresses). Les frais, le DEX et la logique du bouton de démarrage sont identiques. Voir le guide Makers pour le détail.

### Q : Y a-t-il un bouton « Générer des portefeuilles » ?

**R :** Non. Utilisez « Démarrer » : le premier clic génère les portefeuilles et télécharge un tableau, le second confirme et lance les transactions.

### Q : Les clés privées sont-elles finalement exportées ?

**R :** La FAQ indique qu’aucun fichier de clés privées n’est exporté ; l’explication du bouton indique qu’un tableau est téléchargé au premier clic. Conservez vous-même tout fichier téléchargé.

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
