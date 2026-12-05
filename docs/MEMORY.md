# Mémoire persistante du projet

## Finalité

Disable Wait Runtime a été créé pour libérer la touche utilisée par l'action native `Wait` de Skyrim, en particulier la touche par défaut `T`, afin qu'elle puisse être utilisée par d'autres mods/hotkeys. Le besoin initial provenait notamment d'un usage avec TradeTogether.

L'objectif a évolué : il ne suffit pas d'empêcher le menu Wait. Le binding vanilla doit rester observable par les interfaces qui le réutilisent, notamment RaceMenu pour `Choose Texture`.

## Connaissances durables

### Comportement attendu validé

La solution actuelle, introduite en 0.3.3, conserve `RE::ControlMap` intact et filtre uniquement l'événement `Wait` transitoire pendant le gameplay non pausé. Le keycode physique reste présent. Les interfaces qui mettent le jeu en pause ne sont pas filtrées.

La mainteneuse a confirmé le 31 août 2026 que la 0.3.3 compile et fonctionne dans son environnement cible. Cette validation manuelle est la preuve de référence actuelle ; il n'existe pas encore de suite de tests automatisée.

### RaceMenu

Un commentaire utilisateur Nexus a révélé que RaceMenu utilise le binding de l'action Skyrim `Wait` pour `Choose Texture`. L'approche 0.2.x, qui mettait ce mapping à `RE::ControlMap::kInvalid`, empêchait donc cette action sans offrir de moyen de la rebind dans RaceMenu.

Conséquence permanente : ne pas supprimer ou invalider le mapping `Wait` dans `ControlMap`.

### Approches rejetées

1. **Unbind de `ControlMap` (0.2.x)**  
   Fonctionnait pour bloquer Wait mais cassait RaceMenu et potentiellement d'autres mods qui interrogent le binding vanilla.

2. **Hook de `UIMessageQueue::AddMessage` (0.3.0/0.3.1)**  
   La première variante ne compilait pas avec l'API `write_branch` disponible. La variante trampoline compilait mais a causé un `EXCEPTION_ACCESS_VIOLATION` au démarrage lorsqu'un autre plugin (OStim) enregistrait un menu. Cette famille d'approches est à éviter sans nouvelle analyse et preuve solide.

3. **Ouverture puis fermeture différée du menu (0.3.2)**  
   Stable au démarrage mais inefficace : le menu Wait continuait de s'afficher. Ne pas revenir à cette stratégie.

4. **Filtrage d'événement avec priorité (0.3.3)**  
   Solution retenue. Le sink est ajouté à `BSInputDeviceManager` puis déplacé au début de la liste des sinks sous verrou. Le `userEvent` `Wait` est remplacé par `DisableWaitRuntime_Consumed` uniquement lorsque le jeu n'est pas pausé.

## Construction du plugin

Le dépôt a initialement utilisé `add_library(... SHARED)`. La DLL compilait mais SKSE ne la chargeait pas comme plugin. Le correctif durable est `add_commonlibsse_plugin`.

Le code généré par CommonLibSSE-NG a également nécessité un PCH et l'import des littéraux `std::string_view`. Voir `src/PCH.h` et les commits historiques référencés dans [DECISIONS.md](DECISIONS.md).

## Version et packaging

`VERSION` est la source de vérité. Les petites corrections/évolutions incrémentent le troisième nombre ; les changements structurels importants incrémentent le deuxième nombre et remettent le troisième à zéro.

Le packaging distingue :
- `package/` : arborescence staging Vortex.
- `dist/` : archive finale versionnée.

Le ZIP ne doit contenir que l'arborescence déployable `SKSE/Plugins/DisableWaitRuntime.dll`.

## Compatibilité et portée

- Cible : Skyrim Special Edition / Anniversary Edition avec SKSE64 et Address Library.
- Dépendance de build : `commonlibsse-ng-flatrim` via le registre ColorGlass.
- Skyrim VR n'est pas une cible du manifeste actuel.
- Aucun ESP/ESL, Papyrus, `controlmap.txt` ou donnée persistante de save.
- Le plugin est sous licence MIT.

## Environnement historiquement observé

Le développement et les tests connus ont été réalisés sous Windows avec MSVC/CMake/vcpkg. Le crash ayant conduit à l'abandon du hook a été observé sur Skyrim SSE 1.6.1170 dans un environnement Skyrim Together fortement moddé. Les chemins locaux de machine ne sont pas des exigences du projet : utiliser `VCPKG_ROOT`.

## Informations non disponibles lors de la restructuration

Cette restructuration a pu exploiter l'historique de conversation du projet, l'état GitHub distant, le code et l'historique Git. L'état du disque local de la mainteneuse et une éventuelle mémoire locale Codex n'étaient pas accessibles depuis cette session ; ils n'ont donc pas été inventés ni importés.
