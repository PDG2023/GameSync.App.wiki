# Processus de travail

Le travail s'effectue de manière générale selon le diagramme ci-dessous.

```mermaid
flowchart TD
    St[Start] --> Task{Tâches à effectuer ?}
    Task --Oui--> TaskAvail[Choix d'une tâche]
    Task --Non--> NoTask{{"Plus aucune tâche, développement terminé 🥳"}}
    TaskAvail --> Assign[Assignation de la tâche]
    Assign --> Branch[Création d'une branche \ndécrivant l'ajout et faisant \nréférence à la tâche]
    Branch --> BranchPub["Publication de la branche \n(suivi de l'état d'avancement)"]
    BranchPub --> Work[Développement de la fonctionnalité \nTravail sur le code]
    Work --> Commit[Commit fréquents détaillant \néventuellement le travail déjà \naccompli]
    Commit --> Eval{"Travail terminé ? \n(Répond à la tâche ?)"}
    Eval --Non--> Work
    Eval --Oui--> MergeMain[S'assurer d'avoir la dernière version du \nmain et merge cette dernière dans la \n'feature branch']
    MergeMain --> PR[Création d'une PR]
    PR --> EvalPR{Review par min 2 autre membres \n+Tests CI/CD}
    EvalPR --validé--> Merge["Merge par squash (main plus clair) \n mentionnant la tâche et décrivant le \ncontenu"]
    EvalPR --rejeté--> Work
    Merge --> Task

```

## Tâches
Les tâches sont créées à partir des personas (établis à partir du cahier des charges). Elles références ces dernières.

Des tâches additionnelles sont ajoutées à la découvertes de `BUGs`. Elles sont taguées comme telles.

## Commits
Les commits sont fréquents et poussés régulièrement, de manière à ce que l'équipe puisse suivre l'avancement des divers "chantiers".

## Branches
Les branches sont systématiquement créées au commencement du traitement d'une tâche et automatiquement supprimées lors de leur merge. On garde ainsi une bonne vue d'ensemble.

## Sprints
Chaque 2 semaines, les tâches les plus urgentes et importantes sont sélectionnées pour être implémentées. Toutes les semaines, une mini-réunion informelle permet de faire le point sur l'état du travail en cours ... et éventuellement de prendre en groupe les décisions liées au projet.
