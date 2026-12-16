# Servat GTA VI Launcher

## Version 2.0

[Telecharger le setup Windows 64 bits](https://github.com/tiktokservat7-stack/servat-gta-vi-launcher/releases/latest/download/Servat-GTA-VI-Launcher-2.0.3-Setup.exe)

[Toutes les versions](https://github.com/tiktokservat7-stack/servat-gta-vi-launcher/releases)

Le setup installe le launcher compile, le moteur et les shaders de remplacement.
Le jeu n'est pas inclus et doit etre fourni separement par l'utilisateur.
Les composants manquants peuvent etre installes depuis l'onglet Runtimes.
Le mode invite fonctionne sans serveur de comptes. Les fonctions de
compte utilisent le site SERVAT ; les sauvegardes en ligne ne sont pas encore actives.

Le launcher verifie les mises a jour GitHub au demarrage puis toutes les 30 minutes.
Un bandeau propose d'installer la prochaine version. Les archives de mise a jour
sont verifiees par SHA-256 ; le jeu doit etre ferme avant l'installation.

L'installation ne contient aucun dossier de developpement. Le code correspondant
est propose separement dans les assets de chaque release sous GPL-3.0-or-later,
conformement a la licence du projet VODKA sur lequel ce launcher est base.
Voir LICENSE. L'installeur et les executables ne sont pas signes numeriquement.

## Pour publier une prochaine version

Suivre les instructions SERVAT-RELEASE.md dans l'archive de sources.
Les assets requis par l'application sont `vodka-win64.zip` et `SHA256SUMS.txt`.
Utiliser un tag stable `v2.0.3`, `v2.1.0`, etc. et une version strictement superieure.
