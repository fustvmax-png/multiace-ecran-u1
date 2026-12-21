# MultiACE écran Snapmaker U1

**Français** | [English](README.en.md)

> **Projet non officiel**, sans affiliation avec Snapmaker.<br><br>⚠️ **Après une mise à jour depuis l'écran, l'écran reste ouvert et la touche MultiACE revient après Retour, sans redémarrer l'imprimante.** ✅ Mise à jour testée OK par Fabrice.

> [!WARNING]
> **Avertissement : logiciel communautaire fourni tel quel, sans garantie. Il modifie l'affichage de l'écran de l'imprimante. Le retour à l'origine est possible à tout moment avec l'outil de restauration inclus.** **Ça ne modifie pas le firmware.**

MultiACE écran Snapmaker U1 permet de choisir l'ACE à afficher à l'écran. Dans la **v1.31**, la bobine chargée affiche son **type**, sa **couleur**, sa **marque** et son **emplacement**.

![MultiACE écran U1 — démonstration](docs/MultiACE-ecran-U1-v1.26-apercu.png)

**Vidéo complète de démonstration v1.26 :**

[Vidéo complète v1.26](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.31/MultiACE-ecran-U1-video-complete-v1.26.mp4)

## Nouveautés de la v1.31 : écran qui reste ouvert après mise à jour, touche de retour sans redémarrer

- **Écran qui reste ouvert après mise à jour** : après une mise à jour depuis l'écran, l'écran reste ouvert.
- **Touche qui revient après Retour** : la touche MultiACE revient après **Retour**, sans redémarrer l'imprimante.
- **Détection de la langue améliorée** : la langue de l'écran est mieux détectée.
- **Anglais par défaut** : si la langue n'est pas détectée, l'affichage passe en anglais par défaut.
- **Choix de langue mémorisé** : dans **Plus → Langue**, votre choix de langue est mémorisé.
- **Réactivation sans redémarrer** : après une mise à jour depuis l'écran, MultiACE peut être réactivé sans redémarrer l'imprimante.
- **Installateur EN complet** : l'installateur anglais est désormais complet (voir le ZIP EN dans les Releases).
- **Clé SSH changée gérée** : l'installateur gère le cas d'une clé SSH de l'imprimante qui a changé.
- **SSH à activer avant** : activez SSH dans le firmware **paxx12** avant de lancer l'installation.
- **Mot de passe invisible : c'est normal** : quand vous saisissez le mot de passe SSH, rien ne s'affiche à l'écran, c'est normal, continuez et validez.
- **Séchage pendant impression** : le séchage peut se poursuivre pendant l'impression.
- **Petite touche MultiACE sur la page d'impression** : ajout d'une petite touche MultiACE sur la page d'impression.
- **Langues** : interface en plusieurs langues : **Préflight** : vérification avant impression : **File** : file d'impression : **Plus** : fonctions Plus : **Spools** : gestion des bobines : **Config** : configuration : **grille filaments** : filaments en grille : **photos montées**.
- **Touche MultiACE** sur le premier écran d'accueil, alignée avec les autres touches.
- **"Cadre vert"** sur l'ACE actif (impression ou séchage).
- **Fonctionne avec 1 seul ACE** : affichage et séchage adaptés.
- **Indications de séchage** : durée et température avant et pendant le séchage.
- **Séchage et impression en parallèle** : séchez sur les ACE libres pendant une impression, et inversez quand vous voulez.
- **Contrôle de la buse et du plateau** pendant le séchage, et bouton **« Arrêter le séchage »**.
- **Aucune mise à jour automatique** : pas de risque de perdre l'affichage MultiACE à la prochaine mise à jour Snapmaker.

## Prérequis

- Imprimante **Snapmaker U1** avec un ou plusieurs modules **ACE**.
- Ordinateur sous **Windows**.
- Ordinateur et imprimante sur le **même réseau local**.
- **SSH activé dans le firmware paxx12 avant l'installation.**

## Installation

1. Activez **SSH** dans le firmware **paxx12** de l'imprimante, avant de lancer l'installation.
2. Téléchargez et décompressez **MultiACE-ecran-U1-Windows-v1.31.zip** depuis les [Releases](../../releases).
3. Lancez **1-Installer-MultiACE.bat**.
4. Saisissez l'**adresse IP** de votre U1.
5. Si un mot de passe SSH est demandé, saisissez-le : **rien ne s'affiche pendant la saisie, c'est normal**. Si la clé SSH de l'imprimante a changé, l'installateur gère ce cas.
6. L'installation se fait **automatiquement** sur l'imprimante, puis l'écran redémarre.
7. **Validez** dans la fenêtre de l'application : l'affichage MultiACE est en place.

## Mise à jour et retour à l'origine

- Pour mettre à jour, relancez simplement **1-Installer-MultiACE.bat** avec la nouvelle version.
- Après une mise à jour depuis l'écran, l'écran reste ouvert : appuyez sur **Retour**, la touche MultiACE revient **sans redémarrer l'imprimante**.
- Pour changer de langue, allez dans **Plus → Langue** : votre choix est mémorisé.
- Pour revenir à l'affichage d'origine, lancez **2-Restaurer-origine.bat**.

## Avertissement

Logiciel communautaire fourni **tel quel, sans garantie**. Il modifie l'affichage de l'écran de l'imprimante. Le retour à l'origine est possible à tout moment avec l'outil de restauration inclus.
