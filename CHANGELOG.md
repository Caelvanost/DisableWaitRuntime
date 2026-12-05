# CHANGELOG

Historique reconstitué à partir du dépôt Git et des validations connues. Lorsqu'un détail n'est pas prouvable, il n'est pas présenté comme certain.

## 0.4.0 — 2026-12-06

### Modifications
- Mise en place de l'architecture documentaire persistante : `AGENTS.md`, `docs/` et ce changelog.
- Formalisation des exigences, décisions, conventions, procédures de développement, tests, état courant et passation.
- Ajout des protections documentaires contre la répétition des régressions 0.2.x à 0.3.2.
- Mise à jour du README pour servir de point d'entrée public et renvoyer vers la documentation détaillée.

### Compatibilité
- Aucun changement volontaire du comportement runtime par rapport à 0.3.3.
- `src/plugin.cpp` et `src/PCH.h` restent fonctionnellement inchangés.

## 0.3.3 — 2026-08-31

### Corrections
- Remplacement de la fermeture différée du menu par un filtrage de l'événement d'entrée `Wait`.
- Le filtre est déplacé en tête des sinks de `BSInputDeviceManager` afin d'intervenir avant les handlers natifs.
- Seul le `userEvent` transitoire est renommé ; le keycode physique et `ControlMap` restent intacts.
- L'entrée `Wait` n'est pas modifiée lorsque `UI::GameIsPaused()` est vrai, afin de préserver les usages d'interface comme RaceMenu.

### Validation connue
- Build réussi et fonctionnement confirmé manuellement par la mainteneuse dans l'environnement Skyrim SSE 1.6.1170/Skyrim Together utilisé pendant le développement.

## 0.3.2 — 2026-08-31

### Corrections
- Suppression du hook bas niveau `UIMessageQueue::AddMessage` après un crash au démarrage.
- Remplacement par des sinks d'entrée/menu CommonLib/SKSE.

### Limitation historique
- Cette version laissait encore le menu Wait s'afficher ; approche remplacée par 0.3.3.

## 0.3.1 — 2026-08-31

### Corrections
- Adaptation du hook à l'API trampoline SKSE afin de corriger l'erreur de compilation `write_branch`.

### Régression historique
- Crash au démarrage observé dans une modlist contenant notamment OStim ; l'adresse de retour du hook était invalide. Approche abandonnée.

## 0.3.0 — 2026-08-30

### Modifications
- Première tentative de préserver le mapping `Wait` pour RaceMenu tout en bloquant le menu natif.
- Introduction d'une détection d'entrée et d'un hook de `UIMessageQueue::AddMessage`.

### Limitation historique
- La première implémentation ne compilait pas avec l'API CommonLibSSE-NG utilisée localement.

## 0.2.2 — 2026-08-16

### Corrections
- Réapplication de l'unbind après fermeture de menus afin de résister au remapping des contrôles.

### Régression historique
- RaceMenu perdait son raccourci `Choose Texture` parce qu'il réutilise le binding vanilla `Wait`.

## 0.2.1 — 2026-08-16

Version reconstruite depuis l'historique Git.
- Introduction du fichier `VERSION` comme source de vérité.
- Centralisation de la version dans CMake, le log et le nom d'archive.
- Correction de la déclaration du plugin CommonLib/SKSE et ajout du PCH nécessaire au code généré.
- Séparation des répertoires `package/` et `dist/`.

## 0.2.0 — 2026-08-14

- Première version du dépôt.
- Désactivation de Wait en mettant son mapping gameplay à la valeur invalide.
- Build CMake/vcpkg, packaging Vortex, licence MIT.
