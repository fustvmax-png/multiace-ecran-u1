# MultiACE écran Snapmaker U1

**Français** | [English](README.en.md)

> **Projet non officiel et indépendant**, sans affiliation avec Snapmaker. Il ne fait pas partie du projet **multiACE** de **decay71**.<br><br>⚠️ **Nouveauté v1.36 : langue néerlandaise ajoutée à l'application écran.**

> [!WARNING]
> **Avertissement : logiciel communautaire fourni tel quel, sans garantie. Il modifie l'affichage de l'écran de l'imprimante. Le retour à l'origine est possible à tout moment avec l'outil de restauration inclus.** **Ça ne modifie pas le firmware.**

MultiACE écran Snapmaker U1 permet de choisir l'ACE à afficher à l'écran. Dans la **v1.36**, la bobine chargée affiche son **type**, sa **couleur**, sa **marque** et son **emplacement**.

![MultiACE écran U1 — démonstration](docs/MultiACE-ecran-U1-v1.26-apercu.png)

## Télécharger la v1.36

**[⬇ Télécharger MultiACE écran U1 v1.36 (ZIP Windows)](https://github.com/fustvmax-png/multiace-ecran-u1/releases/latest)**

1. Téléchargez `MultiACE-ecran-U1-Windows-v1.36.zip` dans les **Assets** de la dernière release.
2. Décompressez le ZIP sur votre PC Windows.
3. Lancez `MultiACE-ecran-U1.exe`.

## Vidéo de démonstration

**[▶ Regarder la vidéo complète](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.36/MultiACE-ecran-U1-video-complete-v1.26.mp4)**

**[▶ Regarder la démo courte](https://github.com/fustvmax-png/multiace-ecran-u1/releases/download/v1.36/MultiACE-ecran-U1-demo.mp4)**

## Nouveautés v1.36

- **Langue néerlandaise ajoutée à l'application écran.**
- **Dans « Plus », nouvelle section « Apparence » avec choix de styles et de couleurs.**
- **Plusieurs styles d'interface et couleurs au choix.**
- **Fond d'écran entièrement personnalisable avec votre propre image.**
- **Choix du type de fond : flou, net, noir, blanc, ou image perso.**
- **Mise à jour automatique incluse.**
- **Application entièrement en français.**
- **Version anglaise aussi disponible : `MultiACE-screen-U1-Windows-v1.36-EN.zip`.**
- **La bobine chargée affiche son type, sa couleur, sa marque et son emplacement.**
- **Détection automatique de l'IP de l'imprimante et connexion automatique au démarrage.**
- **Restauration de l'écran d'origine depuis l'application.**
- **Désinstallation automatique de MultiACE écran.**

## Installation depuis le ZIP

1. Téléchargez `MultiACE-ecran-U1-Windows-v1.36.zip` dans les [Releases](https://github.com/fustvmax-png/multiace-ecran-u1/releases).
2. Décompressez le fichier sur votre PC.
3. Lancez `MultiACE-ecran-U1.exe`.
4. Suivez l'assistant : il installe le service sur l'imprimante, puis lance le menu écran.

Le ZIP contient :

- `MultiACE-ecran-U1.exe` : application Windows (tout-en-un).
- `MultiACE-ecran-U1-video-complete-v1.26.mp4` : vidéo complète de démonstration.
- `MultiACE-ecran-U1-demo.mp4` : démo courte.

## Fonctionnalités

- **Installation simple depuis Windows.**
- **Détection automatique de l'imprimante.**
- **Menu écran multi-ACE.**
- **Retour à l'écran d'origine.**
- **Désinstallation automatique.**
- **Plusieurs styles d'interface et couleurs au choix.**
- **Fond d'écran entièrement personnalisable avec votre propre image.**
- **Choix du type de fond : flou, net, noir, blanc, ou image perso.**
- **Mise à jour automatique incluse.**
- **Application entièrement en français.**
- **Langue néerlandaise disponible dans l'application écran.**
- **Version anglaise aussi disponible.**

## Prérequis

- **Un PC Windows.**
- **Une imprimante Snapmaker U1 sur le même réseau Wi-Fi. ⚠️ Ne connectez pas l’imprimante à un répéteur Wi-Fi, notamment un Deco : le Deco attribue une adresse IP se terminant par `100`.**
- **Le multiACE de decay71 installé sur l'imprimante.**

## IP affichée en jaune à l'écran de l'imprimante

Si l'adresse IP s'affiche **en jaune** sur l'écran de l'imprimante, cela indique que le **mode debug du firmware paxx12** est actif. Ce mode est nécessaire à l'intégration de MultiACE écran au firmware : **ne le désactivez pas**. Après l'avoir activé, **redémarrez l'imprimante** pour qu'il soit pris en compte. Le mode debug ne change rien à l'impression. Pour masquer l'adresse IP affichée en jaune, le firmware paxx12 est nécessaire.

## Avertissement

Ce projet est un **logiciel communautaire non officiel**. Il modifie l'affichage de l'écran de l'imprimante. Le retour à l'origine est possible à tout moment avec l'outil de restauration inclus. **Ça ne modifie pas le firmware.**

## Licence

MIT — voir [LICENSE](LICENSE).
