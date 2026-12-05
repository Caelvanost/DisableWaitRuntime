# État actuel du projet

**Date de mise à jour** : 2026-12-06  
**Branche auditée** : `main`  
**Version après restructuration** : `0.4.0`  
**Dernière version runtime validée** : `0.3.3`

## Résumé

Le plugin est fonctionnel selon la dernière validation manuelle connue. La restructuration 0.4.0 ajoute la mémoire documentaire et ne modifie pas volontairement le comportement de `src/plugin.cpp`.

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

La tâche en cours au moment de ce document est la formalisation documentaire du dépôt.

## À vérifier

- Compatibilité exhaustive avec les menus non pausants.
- Comportement avec manette.
- Autres runtimes SE/AE supportés par CommonLibSSE-NG.
- Mods qui attendent spécifiquement l'userEvent `Wait` en gameplay après le sink de Disable Wait Runtime.
- Compatibilité future après mise à jour de CommonLibSSE-NG.

## Tests

### Confirmé

Le 31 août 2026, après l'implémentation 0.3.3 :
- le build a réussi ;
- la mainteneuse a indiqué que le mod fonctionnait.

Le développement ciblait Skyrim SSE 1.6.1170 avec Skyrim Together et une modlist importante.

### Non automatisé

- Aucun test unitaire.
- Aucun test d'intégration automatisé.
- Aucun workflow CI visible dans le dépôt au moment de l'audit.
- Aucun build n'a été exécuté depuis cette session de restructuration documentaire.

Voir [TESTING.md](TESTING.md).

## Blocages actuels

Aucun blocage runtime connu confirmé sur la 0.3.3/0.4.0.

## Dette technique

- Priorisation du sink par accès direct à `BSTEventSource::sinks` et `lock`.
- Absence de CI.
- Validation essentiellement manuelle.
- Le manifeste vcpkg ne fixe pas une version explicite de CommonLibSSE-NG ; il dépend du baseline de registre.

## État Git et limites de l'audit

L'audit a pu inspecter le dépôt GitHub distant, sa branche `main`, ses fichiers et son historique Git.

**Non accessible depuis cette session** :
- état du working tree local de la mainteneuse ;
- modifications locales non commités ;
- fichiers présents uniquement sur le poste local ;
- mémoire locale Codex éventuelle.

Un nouvel agent travaillant sur une copie locale doit donc exécuter `git status` avant toute modification et préserver tout travail non commit.

## Prochaines actions recommandées

1. Sur une machine de développement, exécuter `git pull` puis vérifier `git status`.
2. Compiler 0.4.0 avec `build_release.bat`.
3. Rejouer le scénario manuel complet de [TESTING.md](TESTING.md), car la restructuration elle-même n'a pas été compilée dans cette session.
4. Si souhaité, ajouter une CI Windows comme amélioration séparée.
