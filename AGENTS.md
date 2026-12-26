# AGENTS.md — GameSaveSync

## Point d'entrée

- Lire [README.md](README.md), [CURRENT_HANDOFF](docs/continuity/CURRENT_HANDOFF.md), le [workflow local](docs/development/WORKFLOW.md), la tranche active et les ADR concernés.
- Respecter le découpage Core/Application/Persistence/Storage/Server/Agent; le domaine et l'application restent indépendants des infrastructures et des interfaces. Préserver la distinction inspection read-only, décision autorisée et mutation.
- Vérifier le statut du POC Windows TPM/mTLS et les décisions d'enrollment dans le handoff avant d'engager H3. Ne pas confondre un POC autorisé et l'autorisation de coder H3.
- Développement sur feature/* depuis develop conformément au workflow; aucune promotion de branche stable ou déploiement implicite.
- Contrôles de référence : `dotnet build GameSaveSync.sln --configuration Release`, `dotnet test GameSaveSync.sln --configuration Release --no-build`, `git diff --check`, `git status --short`. Tests et smoke adaptés au lot; aucune manipulation des sauvegardes, certificats ou données de production.

## Référentiel transverse

Utiliser le [mode opératoire NexusPrincipia](https://github.com/Yrekk/NexusPrincipia/blob/main/docs/development/ai-development-operating-model.md), puis les références nécessaires depuis son [index développement](https://github.com/Yrekk/NexusPrincipia/blob/main/docs/README.md). Ce dépôt est privé : l'accès autorisé est nécessaire; ne pas prétendre avoir chargé une référence inaccessible. Les décisions et exceptions du projet restent dans ce dépôt.

## Règles de travail

- Vérifier le dépôt, la branche, le HEAD réel et l'état du checkout avant de modifier. Ne pas écraser les changements existants.
- Charger le README, le point de reprise, la tranche en cours et les décisions pertinentes; confronter les documents au code. Signaler les contradictions et les accès manquants.
- Le mainteneur décide des choix structurants et de l'acceptation de la tranche. Implémenter seulement le périmètre validé; poser une question pour un arbitrage qui change le contrat, pas pour chaque détail réversible.
- Exécuter les contrôles ciblés et les validations du projet; présenter le diff, les résultats effectifs et ce qui reste non vérifié. Mettre à jour la documentation de reprise lorsqu'un jalon change réellement.
- Respecter les branches et autorisations existantes; aucun merge, promotion, déploiement ou modification des données réelles sans accord explicite. Aucun secret, identifiant privé ou donnée personnelle dans les commits.

Suivre la cadence H3 du handoff, sans multiplier les micro-tranches; revue des points importants et acceptation explicite.
