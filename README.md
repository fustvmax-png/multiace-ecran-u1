<p align="center">
  <img src="docs/hero-multiace-ecran-u1.png" alt="MultiACE sur l'écran de la Snapmaker U1" width="100%">
</p>

<h1 align="center">MultiACE sur l'écran de la Snapmaker U1</h1>

<p align="center">
  <strong>Vos ACE Pro directement sur l'écran tactile de l'imprimante,<br>
  en gardant l'écran Snapmaker d'origine.</strong>
</p>

<p align="center">
  <strong>Français</strong> | <a href="README.en.md">English</a>
</p>

<p align="center">
  <img alt="Version v1.43 Latest" src="https://img.shields.io/badge/version-v1.43%20Latest-10b981?style=for-the-badge">
  <img alt="1 à 4 ACE" src="https://img.shields.io/badge/ACE-1%20%C3%A0%204-0f766e?style=for-the-badge">
  <img alt="9 langues" src="https://img.shields.io/badge/langues-9-334155?style=for-the-badge">
  <img alt="Projet non officiel" src="https://img.shields.io/badge/projet-non%20officiel-f59e0b?style=for-the-badge">
</p>

> [!IMPORTANT]
> **Projet non officiel et indépendant**, sans affiliation avec Snapmaker.
> **Ça ne modifie pas le firmware.** L'écran Snapmaker d'origine et ses
> paramètres ne sont pas touchés : seule la touche **MultiACE** est ajoutée.
> **Fiabilité d'abord.**

---

## ⬇️ Télécharger la v1.43

| | Fichier | Lien |
|---|---|---|
| 🖥️ **Installateur graphique Windows** | `MultiACE-Installer.exe` | **[⬇ Télécharger l’installateur](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.43/MultiACE-Installer.exe)** |


Version actuelle : **v1.43 (Latest)** —
**Nouveau en v1.43 :** choix **Normal / Développement** dans **Plus → Mise à jour** — Normal (par défaut) est la version testée, Développement est non testée et à essayer seulement ; arrêter Développement revient à la version normale. [voir la Release](https://github.com/fustvmax-png/multiace-ecran-u1/releases/tag/v1.43).
Les **anciennes versions sont conservées** dans les
[Releases](https://github.com/fustvmax-png/multiace-ecran-u1/releases).

### 🎬 Vidéos

- ▶️ **[Vidéo complète](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.43/MultiACE-ecran-U1-video-complete-v1.26.mp4)** — installation et utilisation en entier
- ▶️ **[Démo courte](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.43/MultiACE-ecran-U1-demo.mp4)**

---

## ✨ Ce que fait l'application

MultiACE s'ouvre **par-dessus** l'écran d'origine, le temps de gérer vos
ACE, puis **Retour** vous rend l'écran Snapmaker, comme avant. Rien n'est
remplacé.

| | Fonction |
|---|---|
| 🖨️ **1 à 4 ACE, automatique** | 1 ACE = ACE 1 seulement, 2 ACE = ACE 1 et ACE 2, et pareil jusqu'à 4. Menu simple : **ACE / Fichiers / Plus**. |
| 🎨 **Photo du vrai ACE Pro** | Bobines aux vraies couleurs, étiquettes lisibles (ex. **T1 PLA**, pourcentage), cadre vert = bobine chargée. Toucher une bobine : **Charger / Décharger / Modifier** couleur, matériau, quantité. |
| 🔀 **Changement d'ACE automatique** | Charger une bobine de **l'autre ACE** sur une tête déjà chargée **décharge d'abord l'ancienne**, puis charge la nouvelle, tout seul. |
| 🧵 **Têtes Snapmaker sous l'ACE** | T1 à T4 en réduit, avec leur liaison : **ACE/emplacement**, **ACE libre** ou **Origine** (moteur d'origine, mode Head). |
| 🔥 **Séchage** | Démarrer / arrêter le séchage de chaque ACE, **même pendant une impression**. |
| 📂 **Fichiers : Tout / File** | Vos G-code et la file d'impression, avec **préflight complet** avant de lancer. |
| ✅ **Préflight + options** | Choix de la bobine par couleur, plans d'échange, et options **Timelapse / Nivellement / Dynamic flow** (choix mémorisé, désactivées par défaut). |
| ↩️ **Retour automatique à l'origine** | Après un lancement immédiat réussi, MultiACE **se ferme tout seul** et l'écran d'origine affiche la pièce, avec **Pause / Annuler** comme avant. Mise en file seule : MultiACE reste ouvert. |
| 🎨 **Apparence au choix** | **Plus → Apparence** : Photo ACE (par défaut), Grosses bobines, Cartes emplacements ou Liste claire ; couleur **Vert émeraude** (par défaut), Bleu, Orange ou Violet, harmonisée dans tous les menus. Choix mémorisé. |
| 🗂️ **Plus → Spools et Config** | Stock de bobines par couleur, et réglages MultiACE simples, directement à l'écran. |
| 🌍 **9 langues** | Français, anglais, allemand, espagnol, italien, portugais, turc, russe, néerlandais. Automatique selon l'imprimante, ou **Plus → Langue** (choix mémorisé). |
| 🔔 **Mise à jour depuis l'écran** | Bandeau **« Mise à jour disponible »** automatique sur l'écran ACE, puis mise à jour en un toucher, sans PC. |

<p align="center">
  <img src="docs/apercu-ecrans-multiace.png" alt="Écrans MultiACE : ACE 1 en photo, panneau bobine, séchage, ACE 2" width="100%">
</p>

---

## 🛠️ Installation (première fois, depuis Windows)

### Avant d'installer : activer l'accès SSH dans paxx12

1. Sur l'écran de l'imprimante : **Réglages → Maintenance → Mode avancé**,
   activez-le, puis **redémarrez** l'imprimante.
2. Sur l'ordinateur, ouvrez `http://IP-DE-L-IMPRIMANTE/firmware-config/`
3. Descendez jusqu'à **SSH Access** et mettez **Enabled**.
4. Redémarrez l'imprimante si elle le demande.

> [!WARNING]
> **Ne connectez pas l'imprimante à un répéteur Wi-Fi, notamment un
> TP-Link Deco.** Le Deco peut lui donner une adresse IP se terminant par
> **100** et vous faire perdre l'accès à Fluidd et aux slicers.
> Connectez l'imprimante directement au Wi-Fi de votre box.

## Installation facile (Windows) — installateur graphique

<p align="center"><img src="docs/MultiACE-Installer-graphique-apercu.png" alt="Installateur graphique MultiACE" width="720"></p>


Téléchargez **[MultiACE-Installer.exe](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.43/MultiACE-Installer.exe)** en lien direct, double-cliquez, tapez l'IP de l'imprimante et le mot de passe SSH, cliquez **Installer**. Hors impression, SSH paxx12 activé avant. Version normale v1.43 installée par-dessus l'ancienne.

Programme non signé : Windows SmartScreen peut avertir, Informations complémentaires puis Exécuter quand même seulement si le fichier vient bien d'ici. Empreinte dans SHA256SUMS.

**Désinstaller** retire juste notre programme. Le mode debug, IP jaune, et le multiACE de decay71 sont gardés. Ne modifie ni le firmware, ni l'écran d'origine, ni ses réglages.

### Installer (méthode ZIP, avancée)

1. Téléchargez le ZIP depuis les fichiers de la version v1.43 et **décompressez tout le ZIP** dans un
   nouveau dossier.
2. Double-cliquez **`1-Installer.bat`**, tapez l'**IP de l'imprimante**,
   confirmez avec **`o`**, tapez le mot de passe SSH si demandé.
   > 💡 Quand vous tapez le mot de passe, **rien ne s'affiche : c'est
   > normal**. Tapez-le puis Entrée.
3. Double-cliquez **`4-Activer-bouton-ACE.bat`**, même IP, **`o`**.
4. Sur l'écran d'accueil de l'imprimante, **appui long** sur la touche
   verte **MultiACE** pour ouvrir. **Retour** = écran Snapmaker d'origine.

Installation **par-dessus l'ancienne** : rien à désinstaller.
Le fichier `paquet-multiace.dat` est le programme : ne pas l'ouvrir,
`1-Installer.bat` l'envoie tout seul.

### Les autres lanceurs

| Lanceur | À quoi il sert |
|---|---|
| `2-Essai-lecture-30-secondes.bat` | Essai en lecture seule, 30 secondes, sans commande |
| `3-Ouvrir-MultiACE.bat` | Ouvrir MultiACE depuis l'ordinateur |
| `5-Desactiver-bouton-ACE.bat` | Retirer la touche MultiACE de l'écran |
| `6-Desinstaller.bat` | Désinstaller complètement |

> **Clé SSH changée** (`REMOTE HOST IDENTIFICATION HAS CHANGED`) : la clé
> de l'imprimante est mémorisée dans le dossier de l'installateur, pas
> dans Windows. Si elle a changé (firmware réinstallé, IP reprise), le
> lanceur explique, demande confirmation, oublie l'ancienne clé de cette
> adresse et réessaie une fois. Ne confirmez que si c'est bien votre
> imprimante, sur votre réseau.

---

## 🔄 Mise à jour (ensuite, depuis l'écran)

Après la première installation, plus besoin du PC :

- Si une version plus récente existe, un bandeau
  **« Mise à jour disponible — Touchez pour mettre à jour »** apparaît
  automatiquement sur l'écran ACE.
- Ou à la main : **Plus → Mise à jour → Vérifier**, puis
  **Mettre à jour** (confirmation au doigt, hors impression).
- La progression s'affiche, puis **« Mise à jour effectuée »** :
  MultiACE se ferme et la touche MultiACE revient, sans redémarrer
  l'imprimante. Au besoin : **Plus → Réactiver MultiACE**.

---

## ⚠️ À savoir

### Adresse IP en jaune sur l'écran : c'est normal

Elle vient du **mode debug/persistance de paxx12**, nécessaire pour que
MultiACE revienne après un redémarrage de l'imprimante.
**Ne désactivez pas ce mode** : sans lui, la touche MultiACE peut
disparaître au redémarrage, et le projet multiACE de decay71 peut aussi
être touché. **Le mode debug ne change rien à l'impression.** Pour ne
plus afficher cette adresse IP, il faudrait une intégration dans le
**firmware paxx12 lui-même**.

### Indépendant du projet multiACE de decay71

Ce projet **ne fait pas partie du projet multiACE de decay71** : c'est
une interface tactile indépendante qui l'utilise. **Un grand merci à
decay71** pour son projet multiACE, son installation et son travail
énorme. 🙏

### Fiabilité

- **Ça ne modifie pas le firmware.**
- L'écran Snapmaker d'origine et ses paramètres ne sont pas touchés :
  juste la touche/logo **MultiACE** ajouté, comme avant.
- Le site MultiACE (via l'IP) n'est pas modifié : l'application lit les
  infos et envoie seulement les actions que vous touchez.
- Confirmations au doigt avant les commandes, blocages pendant
  l'impression (sauf séchage), retour à l'écran d'origine toujours
  possible avec **Retour**.

Projet communautaire **non officiel**, fourni tel quel et sans garantie,
sans affiliation avec Snapmaker. Testez prudemment, sur une petite pièce
d'abord.

---

<p align="center">
  <strong>Application faite par fustvmax-png</strong><br>
  MultiACE écran U1 <strong>v1.43</strong> · Projet non officiel, non affilié à Snapmaker
</p>
