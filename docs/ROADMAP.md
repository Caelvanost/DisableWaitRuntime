# Feuille de route

## État de référence

Le comportement fonctionnel demandé est actuellement implémenté par la 0.3.3 et conservé en 0.4.0 : neutraliser Wait en gameplay tout en conservant le binding vanilla pour RaceMenu et les usages UI.

## Demandes explicitement établies

### P0 — Préserver le comportement validé

- Wait ne doit pas ouvrir le menu natif pendant le gameplay normal.
- Le binding `Wait` doit rester présent dans `ControlMap`.
- RaceMenu `Choose Texture` doit rester utilisable avec la touche liée à Wait.
- Les autres mods lisant le keycode physique doivent pouvoir utiliser la même touche.
- Le sommeil via les lits ne doit pas être affecté.
- Aucun retour aux approches 0.2.x / 0.3.0-0.3.2 rejetées sans justification nouvelle.

**Critère de validation** : scénario manuel complet de [TESTING.md](TESTING.md).

### P0 — Maintenir la mémoire documentaire

À chaque changement fonctionnel ou technique :
- mettre à jour STATUS/HANDOVER ;
- enregistrer les décisions et problèmes importants ;
- maintenir exigences, architecture et changelog.

## Suggestions techniques — non demandées explicitement

Ces éléments sont proposés pour améliorer la maintenabilité ; ils ne sont pas engagés tant qu'ils ne sont pas priorisés.

### P1 — CI de compilation Windows

Objectif :
- compiler automatiquement le plugin sur push/PR ;
- détecter les régressions CMake/CommonLib avant test en jeu.

Limite : aucun workflow GitHub Actions n'existe actuellement.

### P1 — Vérification statique des métadonnées de version

Contrôler automatiquement que :
- `VERSION` == `vcpkg.json.version-string` ;
- README/CHANGELOG référencent la bonne version ;
- le nom de ZIP attendu dérive correctement de VERSION.

### P1 — Tests de compatibilité élargis

À vérifier :
- manette ;
- remapping de Wait vers une touche autre que T ;
- menus non pausants qui réutilisent l'userEvent Wait ;
- coexistence avec davantage de mods de contrôle/hotkey ;
- SE/AE sur d'autres runtimes supportés.

### P2 — Réduire la dépendance aux détails internes des sinks

La 0.3.3 accède à `BSTEventSource::sinks` et `lock` pour imposer la priorité. Étudier une solution aussi fiable mais moins couplée aux détails CommonLib si une API adaptée apparaît.

## Reporté / abandonné

- Remplacer `controlmap.txt` : refusé.
- Invalider le mapping Wait : abandonné pour incompatibilité RaceMenu.
- Hook `UIMessageQueue::AddMessage` : abandonné après crash.
- Fermer le menu Wait après ouverture : abandonné car inefficace.

Voir [DECISIONS.md](DECISIONS.md).
