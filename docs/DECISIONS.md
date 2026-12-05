# Registre des décisions

Les identifiants sont stables. Les décisions remplacées restent conservées.

## ADR-001 — Ne pas distribuer de controlmap.txt, ESP ou Papyrus

- **Date** : 2026-08-14
- **Statut** : acceptée
- **Contexte** : le mod doit libérer l'action Wait avec un impact minimal.
- **Décision** : implémentation SKSE native, sans `controlmap.txt`, ESP/ESL ni Papyrus.
- **Justification connue** : réduire les conflits avec les mods de contrôles/UI et éviter les données de save.
- **Conséquences** : installation limitée à une DLL SKSE ; dépendance à SKSE/CommonLibSSE-NG.
- **Références** : commit `a54bbc7`, `src/plugin.cpp`, `README.md`.

## ADR-002 — Déclarer le binaire avec add_commonlibsse_plugin

- **Date** : 2026-08-16
- **Statut** : acceptée
- **Contexte** : la DLL produite avec `add_library(... SHARED)` n'était pas chargée correctement comme plugin SKSE et aucun log n'était produit.
- **Décision** : utiliser `add_commonlibsse_plugin`.
- **Alternatives** : conserver une DLL générique et gérer manuellement les métadonnées/plugin exports.
- **Conséquences** : génération du code plugin CommonLib ; nécessité du PCH.
- **Références** : commit `854efd1`, `CMakeLists.txt`.

## ADR-003 — Utiliser un PCH compatible avec le code généré CommonLib

- **Date** : 2026-08-16
- **Statut** : acceptée
- **Contexte** : après ADR-002, le code généré rencontrait des erreurs CommonLib et une erreur liée au littéral `"sv"`.
- **Décision** : ajouter `src/PCH.h`, l'utiliser via `target_precompile_headers` et importer `std::literals::string_view_literals`.
- **Références** : commits `e9a77f0`, `57d97be`, `f21b881`.

## ADR-004 — VERSION comme source de vérité

- **Date** : 2026-08-16
- **Statut** : acceptée
- **Décision** : centraliser la version dans `VERSION`.
- **Conséquences** : CMake, log et ZIP en dérivent ; `vcpkg.json`, README et changelog doivent rester synchronisés.
- **Références** : commits `fce9323`, `4a2610a`, `80f39f1`, `069594f`.

## ADR-005 — Séparer staging et distribution

- **Date** : 2026-08-14
- **Statut** : acceptée
- **Décision** : `package/` contient l'arborescence Vortex prête à zipper ; `dist/` contient les archives finales.
- **Références** : commit `11bf0b4`, `build_release.bat`.

## ADR-006 — Invalider le mapping Wait dans ControlMap

- **Date** : 2026-08-14
- **Statut** : remplacée
- **Contexte** : première solution pour empêcher l'action Wait.
- **Décision historique** : mettre le mapping gameplay `Wait` à `RE::ControlMap::kInvalid`.
- **Évolution** : en 0.2.2, l'unbind était réappliqué après fermeture de menus pour résister au remapping.
- **Motif du remplacement** : RaceMenu réutilise le binding vanilla Wait pour `Choose Texture`. L'invalidation cassait cette fonction.
- **Références** : commits `a54bbc7`, `bc61e7f`.

## ADR-007 — Préserver ControlMap et bloquer l'ouverture du menu par hook UI

- **Date** : 2026-08-30
- **Statut** : abandonnée
- **Contexte** : corriger l'incompatibilité RaceMenu sans rendre Wait fonctionnel.
- **Décision historique** : laisser le mapping intact, détecter Wait puis intercepter `UIMessageQueue::AddMessage`.
- **Problèmes** :
  - première variante : erreur de compilation, `REL::Relocation<uintptr_t>` n'exposait pas `write_branch` ;
  - variante trampoline : crash au démarrage avec exécution d'une adresse invalide pendant l'enregistrement de menus OStim.
- **Références** : commits `47bd319`, `b2c169e`, crash du 2026-08-31.

## ADR-008 — Fermer le Sleep/Wait Menu via des événements UI

- **Date** : 2026-08-31
- **Statut** : abandonnée
- **Contexte** : supprimer les hooks exécutables après ADR-007.
- **Décision historique** : détecter Wait, attendre `MenuOpenCloseEvent`, puis envoyer un `kHide` via la TaskInterface.
- **Motif de l'abandon** : le menu Wait continuait de s'afficher en pratique.
- **Références** : commit `3814a97`, version 0.3.2.

## ADR-009 — Filtrer l'événement Wait avant les handlers natifs

- **Date** : 2026-08-31
- **Statut** : acceptée
- **Contexte** : préserver ControlMap et empêcher Wait sans hook executable ni fermeture tardive.
- **Décision** :
  - s'enregistrer sur `BSInputDeviceManager` à `kInputLoaded` ;
  - déplacer le sink en tête sous verrou ;
  - quand le jeu n'est pas pausé, remplacer uniquement `ButtonEvent::userEvent == "Wait"` par `DisableWaitRuntime_Consumed`.
- **Justification** : neutralise l'action avant les handlers natifs, conserve le keycode et le mapping, évite les hooks bas niveau.
- **Conséquences** :
  - RaceMenu reste compatible lorsqu'il met le jeu en pause ;
  - les sinks placés après le plugin ne voient plus l'userEvent Wait en gameplay ;
  - l'ordre interne des sinks CommonLib devient une dépendance technique.
- **Validation** : build et fonctionnement confirmés manuellement par la mainteneuse.
- **Références** : commit `adf8f04`, `src/plugin.cpp`.

## ADR-010 — Politique de versionnage du projet

- **Date** : 2026-08-16, formalisée 2026-12-06
- **Statut** : acceptée
- **Décision** :
  - correction ou ajout mineur : troisième nombre ;
  - changement structurel conséquent : deuxième nombre, troisième remis à zéro.
- **Conséquence** : la restructuration documentaire majeure fait passer le dépôt de 0.3.3 à 0.4.0 sans changement runtime intentionnel.

## ADR-011 — Documentation persistante dans le dépôt

- **Date** : 2026-12-06
- **Statut** : acceptée
- **Contexte** : le développement doit pouvoir reprendre sans mémoire ChatGPT/Codex.
- **Décision** : `AGENTS.md` + documentation structurée dans `docs/`, maintenue à chaque évolution.
- **Conséquences** : les nouvelles décisions, erreurs et états de test doivent être écrits dans le dépôt, pas uniquement dans une conversation.
