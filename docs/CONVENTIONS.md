# Conventions de développement

## Langue

- Documentation interne : français.
- Identifiants techniques, symboles C++, chemins et noms d'API : conserver leur forme originale.
- README public : l'anglais existant est conservé comme convention historique orientée utilisateurs ; il peut renvoyer vers la documentation interne française.

## C++

- Standard : C++23.
- Style actuel : indentation de 4 espaces, accolades de style Allman pour fonctions/classes, conditions courtes idiomatiques.
- Namespace principal : `DisableWait`.
- Préfixe `k` pour les constantes immuables (`kWaitEvent`, `kConsumedWaitEvent`).
- Préférer les API CommonLib/SKSE aux adresses ou hooks bas niveau lorsqu'une API sûre existe.
- Vérifier les pointeurs singleton avant utilisation et journaliser les échecs pertinents.
- Éviter les abstractions supplémentaires sans bénéfice pour ce plugin très compact.

## Commentaires

Les commentaires doivent expliquer le **pourquoi**, en particulier :
- dépendance à l'ordre des sinks ;
- compatibilité RaceMenu ;
- raison de préserver `ControlMap`.

Ne pas recopier le code en prose.

## Journalisation

- Namespace : `SKSE::log`.
- Log : `DisableWaitRuntime.log`.
- `info` pour état de chargement/enregistrement important.
- `error` ou `critical` pour impossibilité de fonctionner correctement.
- Éviter les logs par frame ou par touche à niveau info.

## Organisation

L'arborescence source actuelle est volontairement minimale :
- `src/plugin.cpp`
- `src/PCH.h`

Ne pas fragmenter le code en plusieurs modules tant que la complexité ne le justifie pas.

La documentation détaillée vit dans `docs/`.

## Versionnage

`VERSION` est la source de vérité.

Règle permanente du projet :
- correction de bug ou ajout de feature mineur : incrémenter le dernier nombre ;
- changement structurel conséquent : incrémenter le deuxième nombre et remettre le dernier à zéro.

Synchroniser :
- `vcpkg.json`
- `README.md`
- `CHANGELOG.md`
- documentation d'état.

## Commits Git

- Message court, impératif ou descriptif clair, en anglais ou français cohérent avec l'historique.
- Un changement doit rester ciblé.
- Ne pas réécrire l'historique.
- Aucun force-push.
- Ne pas committer de build, ZIP, DLL, logs, secrets ou état local d'agent.

## Publication

La consigne permanente du projet demande de publier les modifications de code sur le dépôt correspondant après réalisation d'une tâche autorisée. Une demande explicite d'appliquer une modification au dépôt vaut autorisation pour les commits nécessaires à cette tâche.

Les opérations destructives, changements d'historique ou suppressions non triviales nécessitent une autorisation explicite.

## Documentation vivante

À la fin d'une session :
- STATUS et HANDOVER doivent refléter la réalité ;
- MEMORY ne reçoit que les connaissances durables ;
- DECISIONS conserve l'historique, y compris les décisions remplacées ;
- KNOWN_ISSUES conserve les régressions utiles ;
- ROADMAP distingue toujours demandes explicites et suggestions.

## Sécurité

Ne jamais intégrer :
- jetons GitHub/Nexus ;
- mots de passe ;
- fichiers d'authentification ChatGPT/Codex ;
- contenu brut d'un dossier local `.codex` ou équivalent sans tri explicite.

Les chemins locaux peuvent être mentionnés uniquement comme exemples non normatifs lorsqu'ils sont réellement utiles.
