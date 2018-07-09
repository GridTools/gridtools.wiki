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

# Managing issues
Hannes' opinion: I recently saw some github repositories which use a nice set of orthogonal sets of labels and grouping each set by using the color + category label. (Unfortunately I cannot find a good one atm.) 

New issues should be triaged by one of the developers by labeling them with `category: bug`, `category: feature request` or `category: question`.

(numbers are just examples)

All new `bug`s should be discussed on the next sprint planning and moved in the sprint as soon as possible and moved to the backlog. If the bugs are there for more than 4 sprints (without going in the backlog) they should probably be closed or archived.

`feature request`s should be discussed when appropriate. They should be considered for closed (denied) or archived after 2 sprints if they don't manage to go into the backlog.

`questions` should be answered and closed after maximum one sprint (as part of the sprint closing).

(optional: An additional set of labels could be introduced to classify severity `severity: high`, `severity: normal`, `severity: low`)

Additionally I would propose to add labels for the modules which are affected by the issue: `module: stencil-composition`, etc.
