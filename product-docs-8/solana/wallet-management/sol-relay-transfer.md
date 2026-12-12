---
description: "Envoyer des SOL via des adresses relais générées en local, en plusieurs sauts ; frais de service de 0.0001 SOL par adresse relais."
---

# Transfert de SOL via relais

**[Ouvrir l'outil](https://sol.gtokentool.com/fr/walletManagement/relayTransfer)** <!-- tool-cta -->

Le **transfert via relais** de GTokenTool (dans le module **Outils par lots** de la barre latérale) envoie des SOL depuis un portefeuille payeur vers l’adresse de réception finale en passant par plusieurs adresses relais générées en local. Pratique lorsque vous voulez éviter une association directe entre l’émetteur et le destinataire.

Les frais de service sont de **0.0001 SOL / adresse relais**. S’y ajoutent environ **0.000005 SOL** de frais de réseau de base par saut et, en option, un pourboire Jito (0.0001 par défaut, ou 0.0003 en mode rapide, 0.0008 en mode très rapide, ou une valeur personnalisée). Le montant reçu est donc approximativement : montant saisi − frais de service × nombre de relais − frais de base par saut − pourboire Jito par saut.

## Prérequis

1. Un portefeuille Solana ([Guide d'installation du portefeuille Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), ou la clé privée du payeur.
2. L’adresse de réception finale (vérifiez-la plusieurs fois ; ne la copiez pas depuis un historique de « transferts récents » douteux).
3. Assez de SOL sur le portefeuille payeur : principal transféré, frais de service, frais de réseau et pourboire Jito.
4. Choisissez le réseau **Solana Mainnet**. Les captures de démonstration peuvent ne pas correspondre à une connexion réelle : sélectionnez bien le mainnet.

## Étapes

### 1. Ouvrir le transfert via relais et choisir la source de paiement

Ouvrez la page : [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

Le portefeuille payeur peut être fourni via « Portefeuille » ou « Clé privée ». Après connexion ou import, cliquez sur « Actualiser ».

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Source de paiement"><figcaption><p>Source de paiement : portefeuille ou clé privée ; à droite, le chemin du transfert</p></figcaption></figure>

### 2. Renseigner le montant, le nombre de transferts et l’adresse de réception finale

* **Montant à transférer** : par exemple 0.1 SOL par défaut.
* **Portefeuille de réception final** : l’adresse d’arrivée.
* **Nombre de transferts** : raccourcis 10 / 50 / 100 / 200 / 500, ou valeur personnalisée (c’est-à-dire le nombre d’adresses relais).

En dessous s’affichent le GAS estimé consommé, les frais de service estimés et le montant estimé reçu. Vérifiez que le montant reçu estimé est suffisant (un montant trop faible peut faire échouer l’opération).

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Paramètres du transfert"><figcaption><p>Montant, portefeuille de réception final et nombre de transferts</p></figcaption></figure>

### 3. Régler le pourboire Jito et le retour arrière de transaction (facultatif)

Le pourboire peut être réglé sur 0.0001 (par défaut), 0.0003 (rapide), 0.0008 (très rapide) ou une valeur personnalisée. Le « Retour arrière de transaction » est désactivé par défaut ; activé, il évite de payer le gas en cas d’échec mais exige un pourboire Jito plus élevé (la page indique environ 0.0008 SOL ou plus en pratique) : il est généralement conseillé de le laisser désactivé.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Paramètres avancés"><figcaption><p>Retour arrière de transaction et pourboire</p></figcaption></figure>

### 4. Générer les portefeuilles relais et sauvegarder impérativement la phrase de récupération

Cliquez sur « Générer les portefeuilles relais ». L’outil construit le chemin **en local**.

{% hint style="danger" %}
Téléchargez ou sauvegardez hors ligne la phrase de récupération des portefeuilles relais dès leur génération. Elle équivaut à une clé privée. Si vous poursuivez le transfert sans l’avoir sauvegardée, une interruption peut laisser les fonds bloqués sur les adresses relais, difficiles à récupérer. Vous pouvez aussi utiliser « Vous avez déjà une phrase de récupération ? Restaurer la tâche » pour reprendre après une interruption.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Génération des portefeuilles relais"><figcaption><p>Générer les portefeuilles relais ; « Restaurer la tâche » permet de reprendre un transfert interrompu</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Restauration d'une tâche interrompue"><figcaption><p>Restaurer une tâche interrompue : collez les 12/24 mots</p></figcaption></figure>

### 5. Vérifier le chemin et lancer le transfert

Aperçu du chemin : point de départ → N adresses relais → destination. Vérifiez une dernière fois que la phrase de récupération est sauvegardée et que l’adresse de réception est correcte, puis lancez le transfert et signez dans le portefeuille. Ligne de frais : **0.0001 SOL / adresse**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Chemin du transfert et estimation des frais"><figcaption><p>Chemin du transfert et estimation des frais</p></figcaption></figure>

{% hint style="info" %}
Cet outil fonctionne en local. Sauvegardez hors ligne la phrase de récupération des relais ; la plateforme ne la conserve pas pour vous.
{% endhint %}

## Résultats et points importants

* L’adresse finale reçoit un montant proche de l’estimation et le chemin est traçable sur [Solscan](https://solscan.io) : le transfert est terminé.
* Les frais de réseau réels peuvent varier légèrement.
* Si la phrase de récupération des relais est perdue et la tâche interrompue, il peut être impossible de reprendre ou de récupérer les fonds bloqués.

## Questions fréquentes

### Q : Quelle différence avec un transfert classique ?

**R :** Un transfert classique va directement de A à B ; le transfert via relais passe par plusieurs adresses relais générées en local avant d’atteindre la destination.

### Q : Faut-il envoyer des SOL à l’avance sur chaque adresse relais ?

**R :** Non. L’outil exécute le transfert selon le chemin ; assurez-vous simplement que le solde du portefeuille payeur couvre tous les frais et le principal.

### Q : Que faire en cas d’échec en cours de route ?

**R :** Si la phrase de récupération a été sauvegardée, utilisez « Vous avez déjà une phrase de récupération ? Restaurer la tâche ». Sans sauvegarde, le risque est très élevé.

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
