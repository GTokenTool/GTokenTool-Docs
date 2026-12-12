---
description: "Envoyez les alertes d’auto-freeze dans un groupe Telegram."
---

# Configurer les alertes d’auto-freeze

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/market/autoFreeze)** <!-- tool-cta -->

L’auto-freeze peut envoyer les situations détectées dans le groupe Telegram de votre choix, pour que vous puissiez vérifier puis agir ; il peut aussi fonctionner avec le gel automatique. Pour activer cette fonction, récupérez d’abord l’ID du groupe, ajoutez le bot d’alerte au groupe, puis revenez sur la page d’auto-freeze pour activer les notifications et saisir cet ID.

## Prérequis

1. Un compte Telegram actif et un groupe destiné à recevoir les alertes (mieux vaut commencer par un groupe de test).
2. L’ID du groupe. Vous pouvez l’obtenir avec un bot, voir les étapes ci-dessous. Pour un supergroupe, l’ID commence généralement par `-100`.
3. La page d’auto-freeze ouverte, prête à recevoir l’« ID du groupe ». Voir [Auto-freeze Solana](solana-auto-freeze-tutorial.md).

## Étapes

### 1. Récupérer l’ID du groupe Telegram

Invitez <mark style="color:purple;">@raw\_data\_bot</mark> dans le groupe, puis envoyez `/start`. Le bot renvoie les informations complètes du groupe, dont son ID. Notez cet ID : il faudra le saisir sur la page d’auto-freeze.

Exemple (les chiffres sont fictifs, remplacez-les par votre propre ID) :

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` correspond à l’ID à renseigner. Pour un supergroupe, il commence généralement par `-100`.

### 2. Inviter le bot d’alerte d’auto-freeze

Dans le même groupe, invitez <mark style="color:purple;">@OfflineTxBot</mark>. Une fois l’invitation faite, activez encore « Notification Telegram » sur la page d’auto-freeze et saisissez l’ID du groupe pour que les alertes fonctionnent.

### 3. Activer les notifications et saisir l’ID du groupe

Ouvrez la page d’auto-freeze : [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Dans « Paramètres de suivi », ouvrez « Paramètres avancés » (facultatif, replié par défaut). Sur cette page, « Notification Telegram » est désactivée par défaut : activez-la manuellement, puis saisissez dans « ID du groupe » l’ID copié à l’étape précédente ; le texte indicatif est « Saisissez l’ID de votre groupe Telegram ».

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Activer la notification Telegram et saisir l’ID du groupe"><figcaption><p>Sur la page d’auto-freeze, la notification Telegram est désactivée par défaut ; activez-la puis renseignez « ID du groupe »</p></figcaption></figure>

L’auto-freeze et les alertes Telegram sont deux interrupteurs indépendants : vous pouvez n’envoyer que les alertes, n’activer que l’auto-freeze, ou activer les deux. Après la saisie, gardez la page ouverte. La capture ci-dessous montre un ancien format d’alerte : elle sert seulement à illustrer la structure du message, pas le résultat de cette procédure.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Exemple d’alerte d’auto-freeze Telegram"><figcaption><p>Exemple de format d’alerte Telegram (pas le résultat de cette procédure)</p></figcaption></figure>

## Résultat et points importants

* Un ID erroné, l’absence de <mark style="color:purple;">@OfflineTxBot</mark> ou la désactivation de « Notification Telegram » peuvent empêcher la réception des messages.
* Sur la page d’auto-freeze, la notification Telegram est désactivée par défaut, contrairement à la page de copy-sell (activée par défaut) : activez d’abord l’interrupteur, puis saisissez l’ID.
* Gardez la page d’auto-freeze ouverte pendant l’exécution, sinon le suivi et les alertes peuvent s’interrompre.
* Ne publiez jamais votre ID personnel ou l’ID d’un groupe dans un espace public.

## Questions fréquentes

### Q: Pourquoi je ne reçois toujours pas d’alertes ?

**A:** Vérifiez dans l’ordre : <mark style="color:purple;">@OfflineTxBot</mark> a bien été invité dans le groupe ; « Paramètres avancés » est ouvert sur la page d’auto-freeze, « Notification Telegram » est activée et l’ID du groupe est correct ; le suivi est lancé et la page est restée ouverte.

### Q: Peut-on activer seulement les alertes Telegram, sans l’auto-freeze ?

**A:** Oui. La page précise que l’auto-freeze et les alertes Telegram sont deux interrupteurs indépendants : vous pouvez n’envoyer que les alertes, ou activer les deux.

### Q: Où saisir l’ID du groupe sur la page d’auto-freeze ?

**A:** Sur la page décrite dans [Auto-freeze Solana](solana-auto-freeze-tutorial.md), ouvrez « Paramètres avancés » et utilisez « Notification Telegram » et « ID du groupe ».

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
