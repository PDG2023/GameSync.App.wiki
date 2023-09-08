Le travail s'effectue de manière générale selon le diagramme ci-dessous.

```mermaid
flowchart TD
    St[Start] --> Task{Tâches à effectuer ?}
    Task --Oui--> TaskAvail[Choix d'une tâche]
    Task --Non--> NoTask{{"Plus aucune tâche, développement terminé 🥳"}}
    TaskAvail --> Assign[Assignation de la tâche]
    Assign --> Branch[Création d'une branche \ndécrivant l'ajout et faisant \nréférence à la tâche]
    Branch --> BranchPub["Publication de la branche \n(suivi de l'état d'avancement)"]
    BranchPub --> Spec["Ecriture de tests (spécifications par des exemples)"]
    Spec --> Work[Développement de la fonctionnalité \nTravail sur le code]
    Work --> Commit[Commit fréquents détaillant \néventuellement le travail déjà \naccompli]
    Commit --> Eval{"Tous tests verts ? \n(Répond à la tâche ?)"}
    Eval --Non--> Work
    Eval --Oui--> Refactor[Refactoring]
    Refactor --> MergeMain[S'assurer d'avoir la dernière version du \nmain et merge cette dernière dans la \n'feature branch']
    MergeMain --> PR[Création d'une PR]
    PR --> EvalPR{Review par min 1 autre membre \n+Tests CI/CD}
    EvalPR --validé--> Merge["Merge par squash (main plus clair) \n mentionnant la tâche et décrivant le \ncontenu"]
    EvalPR --rejeté--> Work
    Merge --> Task

```

# Tâches
Les tâches sont créées à partir des personas (établis à partir du cahier des charges). Elles décrivent sommairement de petites parties du tout (l'appli) qui est souhaité.

Des tâches additionnelles sont ajoutées à la découvertes de `BUGs`. Elles sont taguées comme telles.

# Planification
Chaque tâche est évaluée en terme de temps de développement nécessaire. On a pour ce faire mis en place un système de points : chaque point correspond à environ 8h de travail, soit de l'ordre d'une journée. Ces derniers sont utilisés lors du choix des tâches à effectuer.

# Commits
Les commits sont fréquents et poussés régulièrement, de manière à ce que l'équipe puisse suivre l'avancement des divers "chantiers".

# Branches
Les branches sont systématiquement créées au commencement du traitement d'une tâche et automatiquement supprimées lors de leur merge. On garde ainsi une bonne vue d'ensemble.

# Sprints
Chaque 2 semaines, les tâches les plus urgentes et importantes sont sélectionnées pour être implémentées. Toutes les semaines, une mini-réunion informelle permet de faire le point sur l'état du travail en cours ... et éventuellement de prendre en groupe les décisions liées au projet.

Fonctionnant d'une manière proche de l'agile, Bastian, l’instigateur du projet, prend le rôle du client. A ce titre il donne régulièrement du feedback sur la direction et ce qui est nécessaire ou la manière dont il serait utile d'implémenter les solutions.

Il est à ce titre aussi responsable de valider nos choix et implémentation (`Definition of Done`, DoD). Et a une voix
prépondérante les décisions, en particulier concernant l'interface utilisateur.

# Développement
Le projet est conduit par les tests et exemples. La manière de travailler sera donc très proche du `Test Driven Development` (TDD) ou du `Test First Programming` (TFP). Concernant la manière de travailler, en particulier de spécifier ce qui est attendu, nous utiliserons un mélange de `Test is Spec` et de `Spec by Example`.

# Répartition
- Responsable backend : Kevin
- Responsable frontend : Bastian
- Responsable sécurité : Flavio
- Reste et support : Kévin & Flavio

# Instructions de contribution
Un nouveau contributeur devra suivre le processus décrit ci-dessus. Pour ajouter de nouvelle fonctionnalités, il pourra créer une issue avec la proposition. Cette dernière sera discutée et une fois bien définie et acceptée, on aura une nouvelle tâche et le processus standard ci-dessus pourra être suivi.