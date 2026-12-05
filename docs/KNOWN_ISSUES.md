# Problèmes connus et régressions historiques

Les problèmes résolus sont conservés lorsqu'ils peuvent prévenir une régression.

## KI-001 — DLL compilée mais non chargée par SKSE

- **Statut** : résolu
- **Gravité** : élevée
- **Symptôme** : aucun log du plugin ; comportement absent malgré une DLL compilée.
- **Cause** : utilisation initiale de `add_library(... SHARED)` au lieu de la déclaration plugin CommonLib.
- **Solution validée** : `add_commonlibsse_plugin`.
- **Références** : commit `854efd1`, `CMakeLists.txt`.

## KI-002 — Erreurs de build du code généré CommonLib

- **Statut** : résolu
- **Gravité** : élevée
- **Symptômes** : erreurs CommonLib après passage à `add_commonlibsse_plugin`, puis erreur de littéral `"sv"`.
- **Cause** : PCH manquant/incomplet pour le code généré.
- **Solution validée** : `src/PCH.h`, `target_precompile_headers`, `std::literals::string_view_literals`.
- **Références** : commits `e9a77f0`, `57d97be`, `f21b881`.

## KI-003 — Remapping des contrôles restaure Wait

- **Statut** : résolu historiquement, approche ensuite remplacée
- **Version concernée** : 0.2.1
- **Symptôme** : réassigner Wait dans les options pouvait restaurer le menu.
- **Solution 0.2.2** : réappliquer l'unbind après fermeture de menu.
- **Remarque** : cette famille d'unbind n'est plus utilisée depuis 0.3.x.

## KI-004 — RaceMenu perd Choose Texture

- **Statut** : résolu en 0.3.3
- **Gravité** : élevée
- **Version concernée** : 0.2.x
- **Symptôme** : `Choose Texture` dans RaceMenu n'a plus de touche et ne peut pas être rebind depuis RaceMenu.
- **Cause** : RaceMenu réutilise le binding Skyrim `Wait`; le plugin le mettait à `kInvalid`.
- **Comportement attendu** : mapping Wait conservé, mais action native Wait neutralisée en gameplay.
- **Solution validée** : filtrage de l'événement transitoire, sans modifier `ControlMap`.
- **Références** : ADR-006/ADR-009.

## KI-005 — 0.3.0 ne compile pas avec write_branch

- **Statut** : résolu techniquement en 0.3.1, approche ensuite abandonnée
- **Symptôme** : erreur C2039 : `write_branch` n'est pas membre de `REL::Relocation<uintptr_t>`.
- **Cause** : API utilisée incompatible avec la version CommonLibSSE-NG présente.
- **Tentative** : passage à `SKSE::GetTrampoline().write_branch<5>`.
- **Références** : commit `b2c169e`.

## KI-006 — Crash au démarrage en 0.3.1

- **Statut** : résolu par suppression du hook en 0.3.2
- **Gravité** : critique
- **Symptôme** : `EXCEPTION_ACCESS_VIOLATION` environ 4 secondes après le lancement.
- **Contexte observé** : Skyrim SSE 1.6.1170, Skyrim Together, OStim 7.5.0.3 présent.
- **Indice du crash log** : `DisableWaitRuntime.dll` dans la pile pendant un appel OStim à `RE::UIMessageQueue::AddMessage`, puis exécution d'une adresse invalide.
- **Cause retenue** : hook/trampoline `UIMessageQueue::AddMessage` non sûr dans cet environnement.
- **Solution** : suppression complète du hook.
- **Références** : ADR-007, commit `3814a97`.

## KI-007 — 0.3.2 laisse le menu Wait s'afficher

- **Statut** : résolu en 0.3.3
- **Gravité** : élevée
- **Symptôme** : appuyer sur T ouvre toujours Wait.
- **Cause fonctionnelle** : fermeture du menu trop tardive / détection non suffisamment prioritaire.
- **Solution validée** : filtrage de l'événement avant les handlers natifs et déplacement du sink en première position.
- **Références** : commit `adf8f04`.

## KI-008 — Les sinks suivants ne voient plus userEvent == Wait en gameplay

- **Statut** : limitation connue / par conception
- **Gravité** : moyenne selon le mod tiers
- **Condition** : un mod dépend du nom d'événement `Wait` et traite l'entrée après le sink Disable Wait Runtime.
- **Comportement observé par conception** : il reçoit `DisableWaitRuntime_Consumed` au lieu de `Wait`.
- **Contournement côté mod tiers** : utiliser le keycode physique si l'objectif est de partager la touche.
- **Justification** : c'est précisément le mécanisme qui empêche les handlers natifs d'exécuter Wait.
- **Statut de résolution** : aucune modification prévue tant qu'un cas réel ne justifie pas une nouvelle architecture.

## KI-009 — Menus non pausants réutilisant Wait non validés

- **Statut** : ouvert / à vérifier
- **Gravité** : inconnue
- **Cause potentielle** : le filtre ne se désactive que lorsque `UI::GameIsPaused()` est vrai.
- **Risque** : un menu non pausant qui dépend de `userEvent == Wait` pourrait voir l'événement neutralisé.
- **RaceMenu** : non concerné dans l'architecture connue, car `RaceSexMenu` est pausant.
- **Action recommandée** : ajouter un cas de test si une incompatibilité est signalée.

## KI-010 — Dépendance à l'ordre interne des sinks CommonLib

- **Statut** : dette technique ouverte
- **Gravité** : moyenne
- **Description** : `RegisterInputFilter()` accède directement à `BSTEventSource::sinks` et `lock`.
- **Risque** : une future version CommonLibSSE-NG peut modifier cette représentation ou les attentes d'ordre.
- **Action recommandée** : revalider lors de toute mise à jour majeure de dépendance.
