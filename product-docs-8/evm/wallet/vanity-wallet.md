---
description: "Balayage local de clés privées dans le navigateur pour obtenir un portefeuille EVM ordinaire avec une terminaison facile à retenir, du type 8888."
---

# Portefeuille à adresse vanity

**[Ouvrir l'outil](https://www.gtokentool.com/fr/wallet/vanity?chainId=56)** <!-- tool-cta -->

L’outil d’adresses vanity génère des clés privées en continu, en dérive l’adresse et la compare, jusqu’à obtenir le préfixe ou le suffixe demandé (le suffixe 8888 étant le plus courant). Le résultat est un portefeuille EVM ordinaire, sans privilège particulier, qui s’importe directement dans MetaMask.

## Prérequis

1. La page de l’outil portefeuille EVM : [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. Un préfixe ou un suffixe défini. L’hexadécimal n’utilise que `0-9` et `a-f`, par exemple `8888`, `6666`, `abcd`.
3. Plus la chaîne est longue, plus le balayage est lent : 3 caractères prennent quelques secondes, 4 environ une demi-minute, 5 parfois un quart d’heure ou plus.

## Étapes

### 1. Saisissez le préfixe ou le suffixe

Ouvrez la page et renseignez les caractères voulus dans « Suffixe ». Pour un préfixe, utilisez « Préfixe (facultatif) », sans le `0x`.

<figure><img src="../../.gitbook/assets/wallet-vanity-form.png" alt=""><figcaption><p>Saisie du préfixe ou du suffixe avant de lancer le balayage</p></figcaption></figure>

### 2. Lancez le balayage

Cliquez sur `Démarrer le balayage` : le navigateur génère des clés privées en boucle sur votre machine et compare les adresses. Laissez-le tourner et ne fermez pas la page.

### 3. Enregistrez l’adresse et la clé privée

Le balayage s’arrête dès qu’une adresse correspond au préfixe ou au suffixe, et la page affiche l’adresse et la clé privée. Cliquez sur `Copier la clé privée` ou `Télécharger la sauvegarde`, puis mettez immédiatement le résultat hors ligne.

<figure><img src="../../.gitbook/assets/wallet-vanity-result.png" alt=""><figcaption><p>Adresse et clé privée affichées une fois la correspondance trouvée</p></figcaption></figure>

## Résultat et points importants

* Une adresse vanity est un portefeuille EVM ordinaire, sans privilège supplémentaire : seule l’adresse est facile à retenir et à reconnaître.
* La clé privée est générée localement et n’est jamais envoyée à un serveur, mais la stocker sur cet appareil revient à la stocker sur cet appareil.
* N’envoyez jamais de clé privée par messagerie et effacez les données du navigateur après usage sur un poste partagé.
* Les adresses vanity servent généralement de portefeuille pour bot ou de portefeuille de passage : les fonds à long terme restent sur un portefeuille matériel.

## Questions fréquentes

### Q : Une adresse vanity est-elle sûre ?

**R :** La clé privée est générée sur votre machine, comme pour un portefeuille créé par vos soins. Exportez-la, conservez-la hors ligne et traitez-la comme un portefeuille chaud.

### Q : Combien de temps prend un suffixe de 4 caractères ?

**R :** Cela dépend de la combinaison de caractères : de quelques secondes à plusieurs dizaines de minutes. Laissez le balayage se dérouler sans rafraîchir la page.

### Q : Peut-on l’utiliser comme portefeuille principal ?

**R :** Oui, mais une adresse vanity sert surtout de portefeuille pour bot ou de petit portefeuille. Pour des fonds à long terme, préférez un portefeuille matériel.

### Q : Peut-on en générer plusieurs d’un coup ?

**R :** Oui, avec « Génération de portefeuilles par lots », qui produit une série d’adresses et de clés privées en une fois.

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
