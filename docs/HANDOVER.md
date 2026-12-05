# Passation de projet

## À lire en premier

1. [../AGENTS.md](../AGENTS.md)
2. [STATUS.md](STATUS.md)
3. [MEMORY.md](MEMORY.md)
4. [ARCHITECTURE.md](ARCHITECTURE.md)
5. [DECISIONS.md](DECISIONS.md)
6. [KNOWN_ISSUES.md](KNOWN_ISSUES.md)
7. [TESTING.md](TESTING.md)

## Contexte essentiel

Disable Wait Runtime est un plugin SKSE pour Skyrim SE/AE. Son rôle est d'empêcher l'action native Wait en gameplay sans supprimer le binding vanilla Wait.

Cette nuance est essentielle : RaceMenu réutilise le binding Wait pour `Choose Texture`. Les versions 0.2.x invalidaient le mapping et cassaient donc RaceMenu.

La solution fonctionnelle retenue depuis 0.3.3 filtre le `userEvent` transitoire `Wait` avant les handlers natifs, uniquement quand le jeu n'est pas pausé.

## État actuel

- Branche : `main`.
- Version : `0.4.0`.
- Restructuration documentaire : terminée le 6 décembre 2026.
- Comportement runtime : identique intentionnellement à 0.3.3.
- Code principal : `src/plugin.cpp`.
- Build : `build_release.bat`.
- Tests automatisés : aucun.
- Dernière validation manuelle en jeu : 0.3.3, build et fonctionnement confirmés le 31 août 2026.
- 0.4.0 n'a pas encore été recompilée/testée en jeu dans le cadre de la restructuration.

## Derniers problèmes importants

### RaceMenu

Le commentaire Nexus « Choose Texture key ... is no longer bound » a révélé l'incompatibilité de l'unbind `ControlMap`.

**Ne pas réintroduire l'invalidation du mapping Wait.**

### Hook UI 0.3.1

Le hook trampoline de `UIMessageQueue::AddMessage` a compilé mais provoqué un crash au démarrage dans un environnement contenant OStim.

**Ne pas réintroduire ce hook sans nouvelle analyse complète.**

### Approche 0.3.2

La fermeture différée du menu était stable mais n'empêchait pas Wait de s'afficher.

**Ne pas revenir à cette approche.**

## Solution actuelle

À `SKSE::MessagingInterface::kInputLoaded` :
1. le plugin s'enregistre comme sink de `BSInputDeviceManager` ;
2. il se déplace en tête de `source->sinks` sous verrou ;
3. pour les `ButtonEvent` non pausés avec `userEvent == "Wait"`, il remplace seulement ce nom par `DisableWaitRuntime_Consumed`.

`ControlMap` et `idCode` ne sont pas modifiés.

## Vérifications de la restructuration

La session du 6 décembre 2026 a vérifié :
- présence de toute l'architecture documentaire demandée ;
- cohérence `VERSION` / `vcpkg.json` à 0.4.0 ;
- absence de lien Markdown relatif cassé parmi les documents créés/modifiés ;
- absence de modification de `src/plugin.cpp` et `src/PCH.h` par rapport au dernier état 0.3.3 ;
- diff Git limité à la documentation, aux métadonnées de version et aux protections `.gitignore`.

## Précautions

- L'accès direct à `source->sinks` et `source->lock` est une dette technique à revalider lors d'une mise à jour CommonLib.
- Un mod placé après le filtre et dépendant spécifiquement du nom `Wait` en gameplay ne le verra plus.
- La compatibilité avec des menus non pausants utilisant Wait n'est pas exhaustive.
- Aucun test n'est automatisé : compiler et tester en jeu avant publication d'une nouvelle version runtime.

## Reprise concrète

Sur une nouvelle machine :

    git clone https://github.com/Caelvanost/DisableWaitRuntime.git
    cd DisableWaitRuntime
    git status

Installer/configurer vcpkg, définir `VCPKG_ROOT`, puis :

    .\build_release.bat

Ensuite exécuter le scénario minimal de [TESTING.md](TESTING.md).

## Ce qui n'a pas été accessible lors de la restructuration

La session du 6 décembre 2026 n'avait pas accès :
- au working tree local de la mainteneuse ;
- aux éventuels fichiers non commités ;
- à une mémoire locale Codex ;
- à des journaux de tests locaux autres que ceux fournis dans l'historique de conversation.

Si ces sources existent sur la machine de reprise, les examiner avant de conclure qu'elles sont déjà intégrées.

## Prochaine action concrète

Compiler la 0.4.0 sur la machine de développement et rejouer TC-01 à TC-04. Si le comportement est identique à 0.3.3, consigner cette validation dans STATUS et ce document.
