# AGENTS.md

## Projet

Disable Wait Runtime est un plugin SKSE/CommonLibSSE-NG pour Skyrim SE/AE. Son objectif est de neutraliser l'action native `Wait` en gameplay sans supprimer son binding dans `ControlMap`, afin que la touche physique reste exploitable par d'autres mods et que les interfaces comme RaceMenu puissent continuer à réutiliser le binding vanilla.

## Avant toute modification

1. Lire ce fichier.
2. Lire `docs/STATUS.md` et `docs/HANDOVER.md`.
3. Consulter `docs/INDEX.md`, puis les documents pertinents.
4. Vérifier l'état Git local et préserver toute modification non commitée.
5. Examiner les décisions existantes dans `docs/DECISIONS.md` et les problèmes connus dans `docs/KNOWN_ISSUES.md`.
6. Ne pas modifier le code pour une préférence documentaire ou esthétique sans lien avec la tâche.

## Contraintes impératives

- Préserver le binding vanilla `Wait` dans `RE::ControlMap`.
- Ne pas réintroduire l'approche 0.2.x qui mettait `Wait` à `kInvalid`.
- Ne pas réintroduire le hook bas niveau de `RE::UIMessageQueue::AddMessage` utilisé en 0.3.0/0.3.1 : il a provoqué un crash au démarrage.
- Ne pas revenir à la fermeture différée du menu de la 0.3.2 : elle n'empêchait pas correctement l'ouverture de Wait.
- Ne pas distribuer de `controlmap.txt`, ESP/ESL ou script Papyrus sans décision explicite.
- Ne pas stocker de secret, jeton, mot de passe ou état local ChatGPT/Codex dans le dépôt.
- Ne pas réécrire l'historique Git et ne jamais faire de force-push.
- Ne pas supprimer, déplacer ou renommer un fichier source sans justification technique.

## Règles de développement

- Le code source décrit l'implémentation actuelle ; `docs/REQUIREMENTS.md` décrit le comportement attendu. Toute divergence doit être documentée.
- Limiter chaque changement au besoin demandé et signaler les risques de régression.
- Toute décision importante va dans `docs/DECISIONS.md`.
- Toute erreur significative ou régression utile à retenir va dans `docs/KNOWN_ISSUES.md` et, si durable, dans `docs/MEMORY.md`.
- Ne jamais présenter un test non exécuté comme réussi.
- Les modifications de code réalisées dans le cadre d'une tâche autorisée doivent être publiées sur le dépôt correspondant, conformément à la consigne permanente du projet. Les opérations Git destructives restent interdites sans autorisation explicite.

## Versionnage

`VERSION` est la source de vérité.
- Correction ou ajout mineur : incrémenter le troisième nombre.
- Changement structurel conséquent : incrémenter le deuxième nombre et remettre le troisième à zéro.
- Mettre à jour au minimum `vcpkg.json`, `README.md`, `CHANGELOG.md` et la documentation concernée.
- `CMakeLists.txt`, le log du plugin et le nom du ZIP dérivent de `VERSION`.

## Compilation

Environnement Windows avec CMake, MSVC et vcpkg. Définir `VCPKG_ROOT`, puis :

    build_release.bat

Sorties attendues :

    package/SKSE/Plugins/DisableWaitRuntime.dll
    dist/Disable-Wait-Runtime-v<version>.zip

Voir `docs/DEVELOPMENT.md` et `docs/TESTING.md`.

## Fin de session

Avant de terminer :
1. Examiner le diff et vérifier l'absence de changement hors périmètre.
2. Exécuter les vérifications pertinentes quand elles sont disponibles.
3. Mettre à jour `docs/STATUS.md` et `docs/HANDOVER.md`.
4. Mettre à jour `docs/MEMORY.md`, `docs/DECISIONS.md`, `docs/KNOWN_ISSUES.md`, `docs/ROADMAP.md`, `docs/REQUIREMENTS.md` et `CHANGELOG.md` selon les changements réels.
5. Fournir un bilan distinguant clairement : exécuté, vérifié, non vérifié et restant à faire.

## Documentation prioritaire

- `docs/INDEX.md` : navigation.
- `docs/STATUS.md` : état courant.
- `docs/HANDOVER.md` : reprise immédiate.
- `docs/MEMORY.md` : connaissances persistantes.
- `docs/ARCHITECTURE.md` : architecture.
- `docs/DECISIONS.md` : décisions historiques.
- `docs/KNOWN_ISSUES.md` : problèmes et régressions.
