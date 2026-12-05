# État actuel du projet

**Date de mise à jour** : 2026-12-06  
**Branche auditée et mise à jour** : `main`  
**Version actuelle** : `0.4.0`  
**Dernière version runtime validée en jeu** : `0.3.3`

## Résumé

La restructuration documentaire est terminée. La 0.4.0 ajoute la mémoire persistante et l'architecture documentaire du dépôt. Aucun changement volontaire n'a été apporté au comportement runtime : `src/plugin.cpp` et `src/PCH.h` ont conservé exactement leurs blobs Git de la 0.3.3.

## Fonctionnalités opérationnelles

- Chargement comme plugin SKSE/CommonLibSSE-NG.
- Filtrage de l'userEvent `Wait` en gameplay non pausé.
- Conservation du mapping `Wait` dans `ControlMap`.
- Conservation du keycode physique.
- Compatibilité visée et validée manuellement avec le cas RaceMenu `Choose Texture`.
- Packaging Vortex sous `package/SKSE/Plugins/`.
- ZIP versionné sous `dist/`.
- Log SKSE dédié.
- Pas d'ESP/ESL, Papyrus, controlmap de remplacement ou donnée de save.

## En cours de développement

Aucune fonctionnalité runtime n'est actuellement marquée comme en cours.

## À vérifier

- Rebuild local de la 0.4.0 après la restructuration documentaire/version.
- Compatibilité exhaustive avec les menus non pausants.
- Comportement avec manette.
- Autres runtimes SE/AE supportés par CommonLibSSE-NG.
- Mods qui attendent spécifiquement l'userEvent `Wait` en gameplay après le sink de Disable Wait Runtime.
- Compatibilité future après mise à jour de CommonLibSSE-NG.

## Tests

### Confirmé historiquement

Le 31 août 2026, après l'implémentation 0.3.3 :
- le build a réussi ;
- la mainteneuse a indiqué que le mod fonctionnait.

Le développement ciblait Skyrim SSE 1.6.1170 avec Skyrim Together et une modlist importante.

### Vérifications effectuées pendant la restructuration 0.4.0

- `VERSION` = `0.4.0`.
- `vcpkg.json.version-string` = `0.4.0`.
- Tous les fichiers documentaires demandés existent.
- Tous les liens Markdown relatifs vérifiés pointent vers des fichiers existants.
- Comparaison Git avec le dernier commit runtime 0.3.3 : aucun changement dans `src/plugin.cpp` ni `src/PCH.h`.
- Blob `src/plugin.cpp` conservé : `135a6a622dab784441392e1600dbe6f549b53d61`.
- Blob `src/PCH.h` conservé : `a832007490374e3dda8be691d8c01b2ecea4a2a5`.

### Non exécuté dans cette session

- Compilation de 0.4.0.
- Lancement de Skyrim.
- Tests manuels en jeu.
- Tests automatisés : aucun n'existe actuellement.

Voir [TESTING.md](TESTING.md).

## Blocages actuels

Aucun blocage runtime connu confirmé sur la logique 0.3.3 conservée en 0.4.0.

## Dette technique

- Priorisation du sink par accès direct à `BSTEventSource::sinks` et `lock`.
- Absence de CI.
- Validation essentiellement manuelle.
- Le manifeste vcpkg ne fixe pas une version explicite de CommonLibSSE-NG ; il dépend du baseline de registre.

## État Git et limites de l'audit

L'audit a pu inspecter et modifier le dépôt GitHub distant, sa branche `main`, ses fichiers et son historique Git.

**Non accessible depuis cette session** :
- état du working tree local de la mainteneuse ;
- modifications locales non commités ;
- fichiers présents uniquement sur le poste local ;
- mémoire locale Codex éventuelle.

Un nouvel agent travaillant sur une copie locale doit donc exécuter `git status` avant toute modification et préserver tout travail non commit.

## Prochaines actions recommandées

1. Sur la machine de développement, exécuter `git pull` puis `git status`.
2. Compiler 0.4.0 avec `build_release.bat`.
3. Rejouer TC-01 à TC-04 de [TESTING.md](TESTING.md).
4. Reporter les résultats dans ce fichier et [HANDOVER.md](HANDOVER.md).
5. Si souhaité, traiter la CI Windows comme une amélioration séparée.
