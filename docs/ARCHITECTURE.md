# Architecture technique

## Vue d'ensemble

Disable Wait Runtime est un plugin SKSE natif très compact. Il ne contient ni ESP/ESL, ni Papyrus, ni configuration runtime persistante.

Le comportement principal se trouve dans `src/plugin.cpp`.

```mermaid
flowchart TD
    A[SKSE charge DisableWaitRuntime.dll] --> B[SKSEPluginLoad]
    B --> C[Initialisation SKSE + logger]
    C --> D[Enregistrement MessageHandler]
    D --> E[kInputLoaded]
    E --> F[RegisterInputFilter]
    F --> G[Ajout du sink à BSInputDeviceManager]
    G --> H[Déplacement du sink en première position]
    H --> I[Événements InputEvent]
    I --> J{UI::GameIsPaused ?}
    J -- Oui --> K[Ne rien modifier]
    J -- Non --> L{ButtonEvent userEvent == Wait ?}
    L -- Non --> K
    L -- Oui --> M[Renommer userEvent en DisableWaitRuntime_Consumed]
    M --> N[Handlers suivants reçoivent l'événement neutralisé]
```

## Fichiers techniques

### `src/plugin.cpp`

Responsabilités :
- initialisation SKSE ;
- configuration du fichier de log ;
- inscription au bus de messages SKSE ;
- installation du filtre d'entrée après `kInputLoaded` ;
- neutralisation de l'événement `Wait` en gameplay.

Symboles importants :
- `DisableWait::kWaitEvent` : nom vanilla de l'action.
- `DisableWait::kConsumedWaitEvent` : nom de remplacement transitoire.
- `DisableWait::InputFilter` : sink d'entrée.
- `DisableWait::RegisterInputFilter()` : enregistrement et priorité du sink.
- `DisableWait::MessageHandler()` : réaction à `kInputLoaded`.
- `SKSEPluginLoad` : point d'entrée du plugin.

### `src/PCH.h`

PCH utilisé par le plugin CommonLibSSE-NG et par le code généré par `add_commonlibsse_plugin`. Il fournit notamment les littéraux `std::string_view`.

### `CMakeLists.txt`

- CMake minimum : 3.21.
- Standard C++ : C++23.
- Dépendance : `CommonLibSSE`.
- Déclaration du plugin via `add_commonlibsse_plugin`.
- PCH : `src/PCH.h`.
- Définition `DISABLE_WAIT_RUNTIME_VERSION` dérivée de `VERSION`.
- MSVC : `/permissive- /W4 /utf-8`.

### `vcpkg.json` et `vcpkg-configuration.json`

Le manifeste dépend de `commonlibsse-ng-flatrim`.

Le registre ColorGlass est fixé au baseline :
`9eae9f03f03e0ca96fce5031f44f4e64cd6debdc`.

Le registre vcpkg par défaut est fixé au baseline :
`ef3a5a82e39424b7f5740c4576f027c3173767f4`.

Le manifeste ne fixe pas explicitement un numéro de version CommonLibSSE-NG ; la résolution dépend du baseline du registre.

### `build_release.bat`

Pipeline local Windows :
1. lit `VERSION` ;
2. vérifie `VCPKG_ROOT` ;
3. supprime `build/` et `package/` ;
4. configure CMake avec le toolchain vcpkg ;
5. compile en Release ;
6. copie la DLL dans `package/SKSE/Plugins/` ;
7. crée/remplace le ZIP versionné dans `dist/`.

## Flux d'entrée

`BSInputDeviceManager` est une `BSTEventSource<RE::InputEvent*>`. Le plugin s'y enregistre comme sink.

Comme `AddEventSink` ajoute le nouveau sink à la fin, `RegisterInputFilter()` accède ensuite à `source->sinks` sous `BSSpinLockGuard` et utilise `std::rotate` pour déplacer son sink au début sans changer l'ordre relatif des autres sinks.

Cette priorité est essentielle : si les handlers natifs recevaient `Wait` avant le filtre, Skyrim pourrait ouvrir le menu.

## Neutralisation de Wait

Pour chaque `ButtonEvent` :
- si le jeu est pausé, aucun changement ;
- sinon, si `QUserEvent() == "Wait"`, le champ `button->userEvent` devient `DisableWaitRuntime_Consumed`.

Le plugin ne modifie pas :
- `button->idCode` ;
- le mapping `ControlMap` ;
- les fichiers de contrôle ;
- la save.

Conséquence : un mod qui lit le keycode physique peut toujours réagir à la touche. En revanche, un sink placé après Disable Wait Runtime et qui dépend spécifiquement de `userEvent == "Wait"` en gameplay ne le verra plus. C'est une limitation intentionnelle à documenter.

## Détection du contexte UI

Le filtre utilise `RE::UI::GameIsPaused()` comme frontière entre gameplay et menus pausants.

RaceMenu (`RaceSexMenu`) est un menu pausant dans CommonLibSSE-NG ; son entrée Wait n'est donc pas neutralisée.

Les menus non pausants qui réutiliseraient `Wait` n'ont pas fait l'objet d'une validation exhaustive. Voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## Journalisation

Fichier :

`Documents/My Games/Skyrim Special Edition/SKSE/DisableWaitRuntime.log`

Niveau configuré : `info`.

Le plugin journalise notamment :
- version au chargement ;
- échec d'accès à `BSInputDeviceManager` ;
- enregistrement du filtre.

## Persistance

Aucune persistance propre au plugin :
- pas de fichier INI ;
- pas de serialization SKSE ;
- pas de données de save ;
- pas de formulaire plugin.

## Points d'extension

Aucun mécanisme d'extension public n'est actuellement prévu.

Tout changement vers une configuration utilisateur, plusieurs actions filtrables ou des règles par contexte doit être traité comme une évolution fonctionnelle et documenté dans [REQUIREMENTS.md](REQUIREMENTS.md) et [DECISIONS.md](DECISIONS.md).

## Contraintes de compatibilité

- Skyrim SE/AE supporté par le couple SKSE/CommonLibSSE-NG utilisé.
- Address Library requis côté runtime.
- VR non ciblé par `commonlibsse-ng-flatrim`.
- L'ordre des sinks et l'accès à `BSTEventSource::sinks` / `lock` sont des détails CommonLib importants ; toute mise à jour majeure de dépendance doit les revalider.
