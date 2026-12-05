# Exigences

Les identifiants servent à relier le comportement attendu, les tests et les décisions.

## Exigences fonctionnelles

### FR-001 — Neutraliser Wait en gameplay

Pendant le gameplay normal, une entrée mappée sur l'action vanilla `Wait` ne doit pas déclencher le comportement natif d'attente ni laisser le menu Wait s'ouvrir.

**Critère d'acceptation** : TC-01 dans [TESTING.md](TESTING.md).

### FR-002 — Préserver le binding Wait

Le plugin ne doit pas supprimer, invalider ou remplacer le mapping `Wait` dans `RE::ControlMap`.

**Motif** : des interfaces tierces, dont RaceMenu, interrogent ce binding.

### FR-003 — Préserver la touche physique pour les autres mods

Le keycode physique de l'événement ne doit pas être altéré par le plugin.

Un mod qui observe la touche physique doit pouvoir continuer à l'utiliser même si elle correspond au binding Wait.

### FR-004 — Compatibilité RaceMenu

Dans RaceMenu, le binding vanilla Wait doit rester disponible pour les actions qui le réutilisent, notamment `Choose Texture`.

**Critère d'acceptation** : TC-03.

### FR-005 — Ne pas affecter le sommeil via les lits

Le mécanisme de sommeil déclenché par activation d'un lit doit rester fonctionnel.

**Critère d'acceptation** : TC-04.

### FR-006 — Fonctionnement sans configuration

Le comportement de base ne doit pas nécessiter d'ESP, MCM, INI ou configuration utilisateur.

## Exigences techniques

### TR-001 — Plugin SKSE natif

Le projet doit être produit comme plugin SKSE via CommonLibSSE-NG.

### TR-002 — Pas de controlmap de remplacement

Ne pas distribuer ou modifier un `controlmap.txt`.

### TR-003 — Pas d'ESP/ESL/Papyrus

Le paquet runtime ne doit contenir qu'une DLL SKSE tant qu'aucune évolution fonctionnelle validée ne l'exige.

### TR-004 — Pas de données persistantes

Le plugin ne doit pas écrire de données dans les saves et ne doit pas nécessiter de nettoyage de save à la désinstallation.

### TR-005 — Éviter les hooks UI bas niveau rejetés

Ne pas réintroduire le hook `UIMessageQueue::AddMessage` de 0.3.0/0.3.1 sans nouvelle décision explicitement justifiée et validation sur les runtimes cibles.

### TR-006 — Cible SE/AE

Le manifeste actuel utilise `commonlibsse-ng-flatrim` et cible Skyrim SE/AE. Skyrim VR n'est pas une cible supportée.

### TR-007 — Packaging

Le ZIP final doit contenir :

    SKSE/
    └── Plugins/
        └── DisableWaitRuntime.dll

## Exigences de build et qualité

### BQ-001 — Version centralisée

`VERSION` est la source de vérité.

### BQ-002 — Build reproductible par script

Sur un environnement Windows correctement configuré avec `VCPKG_ROOT`, `build_release.bat` doit configurer, compiler, préparer le package et générer le ZIP.

### BQ-003 — Documentation synchronisée

Toute évolution comportementale ou structurelle doit mettre à jour les documents concernés, notamment STATUS, HANDOVER, DECISIONS, KNOWN_ISSUES et CHANGELOG.

### BQ-004 — Tests déclarés avec preuve

Un test n'est marqué réussi que s'il a réellement été exécuté. Les validations manuelles historiques doivent préciser leur contexte.

## Exigences explicitement refusées / hors portée actuelle

- Remplacer le fichier de contrôles global de Skyrim.
- Rendre le projet dépendant d'un ESP ou de Papyrus uniquement pour neutraliser Wait.
- Modifier le comportement du sommeil via les lits.
- Considérer CommonLibSSE-NG comme dépendance runtime à installer par l'utilisateur final : c'est une dépendance de build/liaison du plugin ; côté utilisateur, les prérequis publiés sont SKSE64 et Address Library.
