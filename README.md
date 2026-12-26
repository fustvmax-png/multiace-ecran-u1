<p align="center">
  <img src="docs/MultiACE-ecran-U1-README-hero-v2.0.4.png" alt="MultiACE sur l'écran de la Snapmaker U1" width="100%">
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
  <img alt="Version v2.0.5 Latest" src="https://img.shields.io/badge/version-v2.0.5%20Latest-10b981?style=for-the-badge">
  <img alt="1 à 4 ACE" src="https://img.shields.io/badge/ACE-1%20%C3%A0%204-0f766e?style=for-the-badge">
  <img alt="9 langues" src="https://img.shields.io/badge/langues-9-334155?style=for-the-badge">
  <img alt="Projet non officiel" src="https://img.shields.io/badge/projet-non%20officiel-f59e0b?style=for-the-badge">
</p>

> [!IMPORTANT]
> **Nouvelle version v2.0.5 — Latest.** C'est la version normale à installer : historique des impressions avec relancer, préflight avec photo et comparaison des couleurs, purge réglable, notification de fin, miniatures aux couleurs du fichier, temps restant et heure de fin, entretien et coût d'impression, retour simple à l'écran d'origine et audit de fiabilité, et correction des traductions des messages de commande en cours dans les 9 langues (issue #2). Les anciennes versions **v2.0.4, v2.0.3, v2.0.2 et v1.43 sont conservées** dans les [releases](https://github.com/fustvmax-png/multiace-ecran-u1/releases).
>
> MultiACE s'ajoute à côté de l'écran Snapmaker d'origine : **il ne modifie ni le firmware, ni l'écran d'origine, ni vos réglages.** Un bouton permet de revenir à l'écran Snapmaker à tout moment.

## 🎬 Vidéo détaillée en français

Regardez-la directement ci-dessous, sans téléchargement :

https://github.com/user-attachments/assets/1b68e4c8-96fb-43d4-af5a-3fcf991af23b

**Aperçu de la vidéo :**


<img width="1280" height="720" alt="MultiACE-ecran-U1-video-detaillee-FR-apercu" src="https://github.com/user-attachments/assets/82b9c8fc-fa32-4b90-97c8-91ead2172de8" />

## ✨ Interface v2.0.5

Accueil avec la photo des ACE et des bobines aux vraies couleurs, 9 couleurs de thème, 9 langues, historique des impressions avec relancer, préflight avec photo du fichier, comparaison des couleurs et vignette repeinte aux bobines choisies, purge réglable, notification de fin d'impression, miniatures aux couleurs du fichier, temps restant et heure de fin, entretien des têtes, coût d'impression, débit réglable pendant l'impression sans message « bloqué », et retour simple et direct à l'écran d'origine.

## 📥 Télécharger

### Installateur Windows

<table>
<tr>
<td width="55%" valign="top">

![Installateur Windows MultiACE](docs/MultiACE-Installer-FR-v204.png)

</td>
<td valign="top">

**[⬇️ Télécharger l'installateur Windows (.exe) — lien direct](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v2.0.5/MultiACE-Installer.exe)**

Installateur Windows v2.0.5. Double-cliquez le fichier téléchargé, saisissez l'adresse IP de l'imprimante dans l'installateur (il ne la détecte pas automatiquement), puis suivez l'assistant en français : il installe le canal Normal par-dessus l'installation existante, sans tout refaire.

</td>
</tr>
</table>

### Version normale v2.0.5 (Latest) — ZIP

- **[MultiACE-ecran-U1-Windows-v2.0.5.zip](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v2.0.5/MultiACE-ecran-U1-Windows-v2.0.5.zip)** — version française
- **[MultiACE-screen-U1-Windows-v2.0.5-EN.zip](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v2.0.5/MultiACE-screen-U1-Windows-v2.0.5-EN.zip)** — English version

Anciennes versions conservées : **[v2.0.3](https://github.com/fustvmax-png/multiace-ecran-u1/releases/tag/v2.0.3)**, **v2.0.2** et **[v1.43](https://github.com/fustvmax-png/multiace-ecran-u1/releases/tag/v1.43)**.

## Ce que fait MultiACE

Pilotez jusqu'à **4 ACE Pro (16 bobines)** depuis l'écran tactile de la Snapmaker U1 : état des bobines et de l'imprimante, chargement et déchargement du filament, séchage, impression depuis les fichiers de l'imprimante ou d'une clé USB, pause et reprise, caméra en direct, console Klipper, maintenance et statistiques. Interface disponible en **9 langues**.

## Installation

1. Téléchargez l'installateur Windows ci-dessus (ou le ZIP v2.0.5), puis lancez-le depuis un PC connecté au même réseau que l'imprimante.
2. Saisissez l'adresse IP de l'imprimante dans l'installateur (pas de détection automatique).
3. Suivez l'assistant jusqu'au bout, puis redémarrez l'imprimante si c'est demandé.
4. Sur l'écran de l'imprimante, touchez le bouton **MultiACE** pour ouvrir la nouvelle interface ; le bouton de retour ramène à l'écran Snapmaker d'origine.

## Mises à jour

- **Normal** : version **v2.0.5 (Latest)**, la version normale recommandée pour tous.
- **Développement** : canal de test, réservé aux essais ; ne l'installez que si on vous le demande.
- **Anciennes versions v2.0.4, v2.0.3, v2.0.2 et v1.43** : conservées dans les releases si vous devez y revenir.

## 🟡 Debug : l'adresse IP en jaune

Si l'adresse IP s'affiche **en jaune** dans l'écran de debug, l'imprimante est joignable mais une vérification demande votre attention : notez l'adresse IP affichée en jaune, vérifiez que le PC et l'imprimante sont bien sur le même réseau, puis réessayez en saisissant cette adresse IP dans l'installateur. Si le jaune persiste, communiquez l'adresse IP en jaune et une photo de l'écran de debug dans votre demande d'aide.

## Désinstallation

L'installateur Windows propose la désinstallation, qui retire MultiACE et restaure l'écran Snapmaker d'origine. Vos réglages d'origine ne sont pas modifiés.

## Projet indépendant

Projet **indépendant et non officiel**, sans lien avec Snapmaker ni Anycubic. Un grand merci à **decay71** pour son super projet MultiACE. Le présent projet est totalement indépendant : il n'a rien à voir avec le projet de **decay71** et ne fait pas partie de son projet.

## Aide

Une question ou un souci ? Ouvrez une [issue](https://github.com/fustvmax-png/multiace-ecran-u1/issues) en indiquant votre version (v2.0.5), le nombre d'ACE et, en cas de debug, l'adresse IP affichée en jaune.

---

<p align="center">MultiACE écran U1 — v2.0.5 (Latest) · Anciennes versions v2.0.4, v2.0.3, v2.0.2 et v1.43 conservées</p>

## Avertissements importants

- **SSH du firmware paxx12 : activez-le avant** de lancer l'installateur MultiACE (avant toute installation ou mise à jour).
- **Installez hors impression** : ne lancez jamais l'installation pendant qu'une impression est en cours.
- **IP en jaune / mode debug : c'est nécessaire, gardez-le.** L'adresse IP affichée en jaune et le mode debug sont nécessaires au fonctionnement de MultiACE ; laissez-les activés. Cela **ne change rien à l'impression**.
- **Pas de répéteur Wi-Fi Deco** : n'utilisez pas de répéteur Wi-Fi (type Deco) entre l'imprimante et le réseau ; connectez l'imprimante directement au Wi-Fi principal.
- **SmartScreen** : l'installateur n'est **pas signé**, Windows SmartScreen peut donc afficher un avertissement ; c'est normal pour un exécutable non signé.
- MultiACE **ne modifie ni le firmware, ni l'écran d'origine, ni vos réglages**.
- Un grand merci à **decay71** pour son super projet MultiACE. Le présent projet est totalement indépendant : il n'a rien à voir avec le projet de **decay71** et ne fait pas partie de son projet.
