**Description:** The purpose of this document is to describe a workflow on how to manage our agile workflow, additional it proposes how to triage incoming issues.

# Agile workflow

## Sprint board
We have only one board (github project) which will be used for all sprints with the following columns:
- **To Do** (automation: new issues added to the board will end up here)
- **In progress** (automation: new PRs added to the board will end up here)
- **In review**
- **Done** (automation: closed issues and merged/closed PRs will be automatically moved here)

## How to manage the backlog?
I propose 2 different ideas:

### Proposal 1 (simple)
Label all items of the backlog e.g. `SCRUM: backlog`. They can be easily filtered and added to the sprint board. A link to the filter can be added e.g. to the board.

### Proposal 2 (an extra board, but more control)
We add a second project "Backlog" to manage the backlog. As a starting point for a discussion I propose the following columns:
- **New**: All new items go here, e.g. a developer can easily add a new user story / task to the backlog here, without disturbing the workflow of the product owner.
- **Work breakdown done**: Items should go from new to this column once the idea is considered mature, in the sense that they are broken down into reasonable chunks (ideally before a sprint planning). Additional cards might be created here in the process of breaking down the user story.
- **Proposal for next sprint**: The product owner moves cards to this column which he thinks should be considered next. This and the previous column should be ordered by priority.

## How to manage story points:
Labels are created with `SP: X` where X = 1 to 8 (tasks with more story points can be considered too big). These labels show up in the project board.
