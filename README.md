# MultiACE écran Snapmaker U1

**Français** | [English](README.en.md)

> **Projet non officiel**, sans affiliation avec Snapmaker.<br><br>⚠️ **Après une mise à jour depuis l'écran, redémarrez l'imprimante pour réactiver MultiACE.** ✅ Mise à jour testée OK par Fabrice.

> [!WARNING]
> **Avertissement : logiciel communautaire fourni tel quel, sans garantie. Il modifie l'affichage de l'écran de l'imprimante. Le retour à l'origine est possible à tout moment avec l'outil de restauration inclus.** **Ça ne modifie pas le firmware.**

MultiACE écran Snapmaker U1 permet de choisir l'ACE à afficher à l'écran. Dans la **v1.28**, la bobine chargée affiche son **type**, sa **couleur**, sa **marque** et son **emplacement**.

![MultiACE écran U1 — démonstration](docs/MultiACE-ecran-U1-v1.26-apercu.png)


**Vidéo complète de démonstration v1.26 :**

[Vidéo complète v1.26](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.28/MultiACE-ecran-U1-video-complete-v1.26.mp4)



## Nouveautés de la v1.28 : séchage pendant impression, petite touche MultiACE page impression, mise à jour de l'écran

- **Séchage pendant impression** : le séchage peut se poursuivre pendant l'impression.
- **Petite touche MultiACE sur la page d'impression** : ajout d'une petite touche MultiACE sur la page d'impression.
- **Langues** : interface en plusieurs langues ; **préflight** : vérification avant impression ; **file** : file d'impression ; **Plus** : fonctions Plus ; **Spools** : gestion des bobines ; **Config** : configuration ; **grille filaments** : filaments en grille ; **photos montées**.
- **Touche MultiACE** sur le premier écran d'accueil, alignée avec les autres touches.
- **Cadre vert** sur l'ACE actif (impression ou séchage).
- **Fonctionne avec 1 seul ACE** : affichage et séchage adaptés.
- **Indications de séchage** : durée et température avant et pendant le séchage.
- **Séchage et impression en parallèle** : séchez sur les ACE libres pendant une impression, et inversez quand vous voulez.
- **Contrôle de la buse et du plateau** pendant le séchage, et bouton **« Arrêter le séchage »**.
- **Aucune mise à jour automatique** : pas de risque de perdre l'affichage MultiACE à la prochaine mise à jour Snapmaker.

## Prérequis

- Imprimante **Snapmaker U1** avec un ou plusieurs modules **ACE**.
- Ordinateur sous **Windows**.
- Ordinateur et imprimante sur le **même réseau local**.

## Installation

1. Téléchargez et décompressez **MultiACE-ecran-U1-Windows-v1.28.zip** depuis les [Releases](../../releases).
2. Lancez **1-Installer-MultiACE.bat**.
3. Saisissez l'**adresse IP de votre U1**.
4. L'installation se fait **automatiquement** sur l'imprimante, puis l'écran redémarre.
5. **Validez** dans la fenêtre de l'application : l'affichage MultiACE est en place.

## Mise à jour et retour à l'origine

- Pour mettre à jour, relancez simplement **1-Installer-MultiACE.bat** avec la nouvelle version.
- Pour revenir à l'affichage d'origine, lancez **2-Restaurer-origine.bat**.

## Avertissement

Logiciel communautaire fourni **tel quel, sans garantie**. Il modifie l'affichage de l'écran de l'imprimante. Le retour à l'origine est possible à tout moment avec l'outil de restauration inclus.
