# Guide de développement

## Prérequis

Environnement officiellement documenté pour le build :
- Windows ;
- Visual Studio / MSVC avec charge de travail C++ Desktop ;
- CMake >= 3.21 ;
- vcpkg ;
- accès aux registres définis dans `vcpkg-configuration.json`.

Le projet utilise C++23.

## Dépendances

### Runtime utilisateur

- Skyrim Special Edition / Anniversary Edition ;
- SKSE64 ;
- Address Library for SKSE Plugins.

### Build

- CommonLibSSE-NG via le package vcpkg `commonlibsse-ng-flatrim`.

Baselines actuels :
- vcpkg : `ef3a5a82e39424b7f5740c4576f027c3173767f4`
- ColorGlass : `9eae9f03f03e0ca96fce5031f44f4e64cd6debdc`

Le manifeste ne fixe pas explicitement un numéro de version CommonLibSSE-NG. Un build historique ayant échoué en 0.3.0 mentionnait CommonLibSSE-NG 3.5.3 dans les chemins/diagnostics locaux ; ce numéro est historique, pas une contrainte codée dans le dépôt.

## Mise en place

1. Cloner le dépôt.
2. Lire `AGENTS.md`, `docs/STATUS.md` et `docs/HANDOVER.md`.
3. Exécuter :

    git status

4. Préserver toute modification locale existante.
5. Définir `VCPKG_ROOT` vers l'installation vcpkg de la machine.

Exemple PowerShell :

    $env:VCPKG_ROOT = "C:\dev\vcpkg"

Le chemin est un exemple ; le projet ne doit pas dépendre d'un chemin fixe.

## Compilation et packaging

Depuis la racine :

    .\build_release.bat

Le script :
- nettoie `build/` et `package/` ;
- configure CMake avec le toolchain vcpkg ;
- compile `Release` ;
- copie la DLL dans `package/SKSE/Plugins/` ;
- crée `dist/Disable-Wait-Runtime-v<version>.zip`.

## Build manuel équivalent

Configuration :

    cmake -S . -B build ^
      -DCMAKE_BUILD_TYPE=Release ^
      -DCMAKE_TOOLCHAIN_FILE="%VCPKG_ROOT%\scripts\buildsystems\vcpkg.cmake"

Compilation :

    cmake --build build --config Release

Le script reste la procédure de référence car il prépare aussi le package.

## Installation de développement

Installer le ZIP produit avec Vortex ou copier la DLL obtenue vers :

    Data/SKSE/Plugins/DisableWaitRuntime.dll

Ne pas committer les fichiers générés.

## Débogage

Log attendu :

    Documents/My Games/Skyrim Special Edition/SKSE/DisableWaitRuntime.log

Au démarrage, rechercher :
- `Disable Wait Runtime v<version> loading`
- `Wait input filter registered at highest input-sink priority`

Erreurs pertinentes :
- `BSInputDeviceManager singleton is unavailable`
- échec d'enregistrement du listener SKSE.

Pour un crash :
1. conserver le crash log complet ;
2. vérifier la présence de `DisableWaitRuntime.dll` dans la call stack ;
3. comparer avec [KNOWN_ISSUES.md](KNOWN_ISSUES.md) avant de modifier l'architecture ;
4. ne pas conclure qu'un autre mod est responsable uniquement parce qu'il apparaît dans la pile.

## Procédure de modification

Avant code :
- lire les exigences et ADR pertinents ;
- vérifier que la solution ne réintroduit pas un problème historique.

Pendant :
- limiter le diff ;
- conserver le mapping `Wait` ;
- mettre à jour la documentation en même temps que le comportement.

Après :
- compiler ;
- exécuter les tests manuels pertinents ;
- mettre à jour STATUS/HANDOVER et les registres documentaires ;
- incrémenter VERSION selon [CONVENTIONS.md](CONVENTIONS.md).

## Publication

Le paquet final doit contenir uniquement :

    SKSE/
    └── Plugins/
        └── DisableWaitRuntime.dll

La licence du projet est MIT. CommonLibSSE-NG est une dépendance de développement, pas un fichier à redistribuer dans le ZIP produit ici.
