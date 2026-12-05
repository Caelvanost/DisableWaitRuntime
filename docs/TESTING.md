# Stratégie de test

## Principe

Le projet ne possède actuellement aucun test automatisé ni workflow CI. La validation runtime est manuelle dans Skyrim.

Ne jamais déclarer un scénario réussi sans l'avoir exécuté.

## Matrice de référence

| ID | Scénario | Exigences | Procédure | Résultat historique |
|---|---|---|---|---|
| TC-01 | Wait neutralisé en gameplay | FR-001 | Mapper Wait sur T, charger une partie, appuyer sur T en gameplay | Réussi sur 0.3.3 selon validation mainteneuse |
| TC-02 | T disponible pour un autre mod | FR-003 | Configurer un mod/hotkey utilisant T et vérifier sa réaction | Inclus dans l'objectif de validation 0.3.3 ; résultat global confirmé, détail non journalisé séparément |
| TC-03 | RaceMenu Choose Texture | FR-002, FR-004 | Ouvrir RaceMenu, aller sur un overlay nécessitant Choose Texture, utiliser la touche Wait | Régression 0.2.x signalée ; correction 0.3.3 confirmée globalement par la mainteneuse |
| TC-04 | Sommeil par lit | FR-005 | Activer un lit et vérifier que l'interface de sommeil fonctionne | Attendu et inclus dans le scénario de validation ; pas de trace de résultat individuel séparé |
| TC-05 | Rebind Wait | FR-001, FR-002 | Réassigner Wait à une autre touche puis vérifier que l'action native reste neutralisée en gameplay | À revalider explicitement sur 0.4.0 |
| TC-06 | Démarrage avec modlist lourde | TR-005 | Lancer Skyrim Together avec OStim et autres plugins | 0.3.1 échoue ; 0.3.3 démarre et fonctionne selon validation mainteneuse |
| TC-07 | Désinstallation | TR-004 | Retirer la DLL, relancer Skyrim, vérifier le retour du comportement vanilla | Non exécuté/documenté explicitement |
| TC-08 | Manette | FR-001 à FR-005 | Répéter les scénarios avec un mapping gamepad | Non testé/documenté |
| TC-09 | Menu non pausant réutilisant Wait | FR-004 | Identifier un menu non pausant utilisant Wait et vérifier son comportement | Non testé |

## Validation connue de la 0.3.3

Le 31 août 2026 :
- le build 0.3.3 a réussi ;
- après installation, la mainteneuse a indiqué « ça a build et ça marche ».

Cette confirmation intervient après une séquence de tests ciblant le blocage de Wait, RaceMenu, les autres hotkeys et le sommeil. Comme les résultats de chaque sous-test n'ont pas été enregistrés séparément dans un rapport structuré, la documentation distingue la confirmation globale des preuves individuelles.

Environnement connu pendant cette phase :
- Skyrim SSE 1.6.1170 ;
- Skyrim Together ;
- Windows 11 ;
- modlist comprenant notamment OStim lors du diagnostic précédent.

## Procédure minimale avant publication

1. Vérifier `VERSION` et le nom du package.
2. Exécuter :

    .\build_release.bat

3. Vérifier la présence de :

    package/SKSE/Plugins/DisableWaitRuntime.dll
    dist/Disable-Wait-Runtime-v<version>.zip

4. Lancer Skyrim via SKSE / Skyrim Together.
5. Contrôler le log du plugin.
6. Exécuter TC-01, TC-02, TC-03 et TC-04.
7. Si la logique d'entrée a changé, exécuter aussi TC-05 et TC-06.
8. En cas de changement de dépendance, revalider plusieurs runtimes SE/AE si possible.
9. Noter les résultats dans `docs/STATUS.md` et `docs/HANDOVER.md`.

## Vérifications statiques recommandées

Sans lancer Skyrim :
- vérifier que `src/plugin.cpp` ne modifie pas `ControlMap` ;
- vérifier l'absence de hook/trampoline `UIMessageQueue` ;
- vérifier l'absence de `controlmap.txt`, ESP/ESL et scripts Papyrus dans le package ;
- vérifier la cohérence de version entre `VERSION` et `vcpkg.json` ;
- vérifier que les artefacts générés restent ignorés par Git.

## Tests automatisés

État actuel : aucun.

Suggestions :
- CI Windows de compilation ;
- contrôle de cohérence des versions ;
- éventuellement tests C++ unitaires sur une logique de filtrage extraite si le code grossit suffisamment pour le justifier.
