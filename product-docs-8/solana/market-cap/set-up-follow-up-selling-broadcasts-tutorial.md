---
description: "Envoyez les résultats d’exécution du bot de copy-sell dans un groupe Telegram."
---

# Configurer les alertes de copy-sell

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/followUpSell)** <!-- tool-cta -->

Le bot de copy-sell peut envoyer les ordres d’achat détectés et les résultats de vente dans le groupe Telegram de votre choix. Pour activer cette fonction, récupérez d’abord l’ID du groupe, ajoutez le bot d’alerte au groupe, puis revenez sur la page de copy-sell pour saisir cet ID.

## Prérequis

1. Un compte Telegram actif et un groupe destiné à recevoir les alertes (mieux vaut commencer par un groupe de test).
2. L’ID du groupe. Vous pouvez l’obtenir avec un bot, voir les étapes ci-dessous. Pour un supergroupe, l’ID commence généralement par `-100`.
3. La page du bot de copy-sell ouverte, prête à recevoir l’« ID du groupe ». Voir [Bot de copy-sell Solana](solana-follow-up-robot-tutorial.md).

## Étapes

### 1. Récupérer l’ID du groupe Telegram

Invitez <mark style="color:purple;">@raw\_data\_bot</mark> dans le groupe, puis envoyez `/start`. Le bot renvoie les informations complètes du groupe, dont son ID. Notez cet ID : il faudra le saisir sur la page de copy-sell.

Exemple (les chiffres sont fictifs, remplacez-les par votre propre ID) :

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` correspond à l’ID à renseigner. Pour un supergroupe, il commence généralement par `-100`.

### 2. Inviter le bot d’alerte de copy-sell

Dans le même groupe, invitez <mark style="color:purple;">@hdjfnmdbot</mark>. Une fois l’invitation faite, activez encore les notifications sur la page de copy-sell et saisissez l’ID du groupe pour que les alertes fonctionnent.

### 3. Saisir l’ID du groupe sur la page de copy-sell

Ouvrez la page du bot de copy-sell : [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Sous « Règles de vente », trouvez « Notifications et infrastructure ». C’est une option : le suivi fonctionne même sans la remplir. Sur la page de copy-sell, « Notification Telegram » est activée par défaut. Saisissez dans « ID du groupe » l’ID copié à l’étape précédente ; le texte indicatif est « Saisissez l’ID de votre groupe Telegram ».

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Notification Telegram et ID du groupe dans Notifications et infrastructure"><figcaption><p>Renseignez l’ID de votre groupe Telegram dans « ID du groupe »</p></figcaption></figure>

Après la saisie, lancez le suivi et gardez la page ouverte. Si la configuration est correcte, le groupe reçoit les messages de vente. La capture ci-dessous montre un ancien format d’alerte : elle sert seulement à illustrer la structure du message, pas le résultat de cette procédure.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Exemple de message de vente Telegram"><figcaption><p>Exemple de format d’alerte Telegram (pas le résultat de cette procédure)</p></figcaption></figure>

## Résultat et points importants

* Un ID erroné, l’absence de <mark style="color:purple;">@hdjfnmdbot</mark> ou la désactivation de « Notification Telegram » peuvent empêcher la réception des messages.
* « Notifications et infrastructure » est facultatif : sans ID de groupe, le suivi fonctionne, mais rien n’est envoyé sur Telegram.
* Gardez la page de copy-sell ouverte pendant l’exécution, sinon le suivi et les alertes peuvent s’interrompre.
* Ne publiez jamais votre ID personnel ou l’ID d’un groupe dans un espace public.

## Questions fréquentes

### Q: Pourquoi je ne reçois toujours pas d’alertes ?

**A:** Vérifiez dans l’ordre : <mark style="color:purple;">@hdjfnmdbot</mark> a bien été invité dans le groupe ; « Notification Telegram » est activée sur la page de copy-sell et l’ID du groupe est correct ; le suivi est lancé et la page est restée ouverte.

### Q: Peut-on faire du copy-sell sans renseigner d’ID de groupe ?

**A:** Oui. La page précise « paramètre facultatif, le suivi fonctionne sans rien remplir ». L’ID du groupe ne conditionne que l’envoi des alertes sur Telegram.

### Q: Où saisir l’ID du groupe sur la page de copy-sell ?

**A:** Sur la page décrite dans [Bot de copy-sell Solana](solana-follow-up-robot-tutorial.md), ouvrez « Notifications et infrastructure » et utilisez « Notification Telegram » et « ID du groupe ».

## Rejoindre GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivez-nous pour les dernières actualités](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code open source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool peut modifier, changer ou retirer cet avis à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou promotion sur cette plateforme. Les prix des actifs virtuels sont très volatils et leur trading comporte un risque important. **Investissez avec prudence.**
