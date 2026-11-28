# 🧱 Pixel Vault

**Génère des mots de passe solides, teste ceux que tu as déjà, et garde-les dans un coffre chiffré.** Le tout dans une seule page web, avec une ambiance rétro 8-bit, inspirée des vieux jeux de plateforme, sans utiliser aucun personnage ou logo protégé.

![100% local](https://img.shields.io/badge/Serveur-aucun-blue) ![Chiffrement](https://img.shields.io/badge/Chiffrement-AES--GCM-brightgreen)

## 🎮 C'est quoi ?

Un outil à 3 fonctions :
1. **Générer** un mot de passe aléatoire et solide.
2. **Tester** la solidité d'un mot de passe que tu lui donnes.
3. **Stocker** tes mots de passe dans un coffre chiffré, protégé par un seul mot de passe maître.

L'interface reprend l'ambiance des jeux de plateforme 8-bit (police pixel, ciel bleu, sol en briques, blocs mystère cliquables qui rapportent des pièces), mais tout est dessiné à la main en CSS : aucun personnage ni logo appartenant à qui que ce soit d'autre.

## 🚀 Utiliser l'outil

Ouvre `pixel-vault.html` dans ton navigateur (double-clic, ou dépose-le dans un onglet). Aucune installation, aucun compte.

1. **Premier lancement** : choisis un mot de passe **maître** (deux fois, pour confirmer). C'est le seul que tu dois retenir.
2. **Génère** un mot de passe avec le curseur de longueur et les options (majuscules, chiffres, symboles).
3. **Teste** n'importe quel mot de passe dans le champ dédié pour voir sa solidité.
4. **Ajoute-le au coffre** avec un nom de site et un identifiant.
5. **Verrouille** le coffre quand tu as fini ; retape ton mot de passe maître pour tout retrouver.

## 🔒 Comment c'est sécurisé

- Ton mot de passe maître n'est **jamais stocké tel quel**. Il passe par **PBKDF2** (150 000 itérations), qui le transforme en clé de chiffrement, volontairement lent à calculer pour décourager une attaque par force brute.
- Cette clé chiffre tout le coffre en **AES-GCM** (256 bits), l'algorithme natif du navigateur (`crypto.subtle`), le même type de chiffrement utilisé par des services bancaires.
- Tout se passe **dans ton navigateur**. Rien n'est envoyé sur aucun réseau.

## 💾 Export / Import

- **Exporter le coffre** télécharge un fichier `pixel-vault-export.json`, qui contient ton coffre **toujours chiffré** : même ce fichier est illisible sans ton mot de passe maître.
- **Importer un coffre** permet de restaurer une sauvegarde sur un autre appareil ou après avoir vidé ton navigateur. Il faut ensuite le déverrouiller avec le mot de passe maître utilisé au moment de l'export.

## 🧮 Comment la solidité est calculée

L'outil calcule l'**entropie** du mot de passe (en bits) : plus les caractères utilisés sont variés et le mot de passe long, plus ce chiffre est élevé. Un mot de passe trop court, ou qui figure dans une petite liste de mots de passe très courants (`123456`, `azerty`...), est signalé comme faible quelle que soit son entropie.

| Entropie | Verdict |
|---|---|
| Moins de 28 bits | Faible |
| 28 à 40 bits | Correct |
| 40 à 60 bits | Solide |
| Plus de 60 bits | Très solide |

## ⚠️ Limites

- **Si tu oublies ton mot de passe maître, il n'y a aucun moyen de récupérer le coffre.** C'est voulu : personne d'autre ne peut le faire non plus, pas même moi. Note-le quelque part en sécurité (sur papier, par exemple).
- Le coffre est stocké dans **ce navigateur précis**, sur **cet appareil précis** (`localStorage`). Utilise l'export/import pour le déplacer ailleurs.
- Le presse-papier se vide automatiquement 20 secondes après une copie, mais seulement si tu restes sur la page.
- Pas de synchronisation entre appareils : c'est un outil local, pas un service en ligne.

## 💡 Pistes d'amélioration

- Recherche parmi les entrées du coffre.
- Détection si un mot de passe est réutilisé sur plusieurs sites.
- Changement du mot de passe maître (re-chiffrer le coffre avec une nouvelle clé).

## Licence

MIT. Projet personnel, à but éducatif.
