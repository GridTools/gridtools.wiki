# Development process

### Feature planning
The product owner identifies a set of products and features required to develop the software. He creates a backlog of features. He prioritizes the features of each product to be developed. He meets the gatekeeper and the dev team lead to explain all the features.
Every 3-6 sprints the development lead team gives report to the product owner and the product owner decides if a new prioritization of the features is required.

### Release management
A product release is a set of defined features. When the all these features are completed, the team lead endorse the role of a release manager. His first action is to call for a code freeze i.e. a date from which code cannot be committed anymore. Following the code freeze few days could be necessary to test the code. Then, he schedules 2 special sprints. The first sprint is the alpha testing sprint which consists on fixing all remaining bugs, ensuring that all unit and regression tests are passed and the documentation well written. The second sprint is the beta testing sprint, during this sprint a release candidate version of the product is given to the product owner. The product owner will select a set of "power" users and ask them to test the product. The development team reacts and fixes issues raising from this testing. Once the release candidate is accepted by the product owner, the team lead assign a version number and give the completed product to the product owner.

### Sprint

#### a sprint
A sprint is a development phase. It may last between 2 to 4 weeks. During the first day of the sprint the dev team meets to create user stories, to estimate their development time, to plan them for the current sprint and to assign a developer to develop the code. Then in the same day every developer do a first break down of his assigned user stories into tasks. Then development starts and the team agree on the regularity of meetings to update each team members of each other current development progress.

#### user story
A user story is well defined set of development. They are independent among themselves and their development effort should not last more than 1-2 sprints. A product is a set of feature, features are broke down into user stories and user stories are broke down into tasks.

#### working time
A developer should not be assigned 100% of his working time to develop and review code. A certain percent of working time is needed for administration purpose (including training and holidays), and another percent is granted for him to develop his own ideas and projects related to the CSCS strategy. A 50-60% of development time per sprint is reasonable. **Bigger review task should be scheduled with a time estimate in the sprint planning.**

#### bug planing
During a spring few days should be planned for bug fixing activities.

#### code refactoring
Code refactoring is an important (often neglected) aspect of software development. Few sprints in a year should only focus on refactoring. Code coverage could help to identify part of the code to refactor.

#### retrospective
At the end of the sprint a retrospective meeting should be made. A retrospective meeting allows the dev team to talked about the positive and negative aspect of the completed sprint. They can also discuss different aspect of the agile process and propose solution to improve or tailor it.


#### development steps
For a member of the development team, developing code will have the following steps in the agile process:
- create a tech spec for the changes and propose a design for the changes.
- commit the tech spec and ask other team member for design reviews. The gatekeeper should ensure that the changes are linked to a user story before to grant the commit.
- finalize a design with the reviewer and start developing the code.
- once the code is completed, make an implementation description, write the user documentation and update the test section with test results, new added tests and code coverage.
- ask for reviews and update the implementation accordingly.
- send the tech spec to the gate keeper and ask permission to commit the code.
- commit the code when permission is granted.

### API/algorithm/design choice for developer documentation
Some concepts/implementation choices of the library are difficult to explain in code. Before the implementation is done the developer should write a documentation of the API/algorithm/design choice illustrating the idea (often with pictures). During the implementation the developer might find flaws in his original design, then he should update the documentation to have a clear view if this updated design still fits well in the whole picture. The idea is to prevent accidentally implementing hacks in the design. A good example is the documentation of the splitters. [TODO: The developer documentation should be created.]

### Technical specification

A technical specification is a comment on github explaining the code/PR. The gate keeper will add the technical specification in the merge commit message of the PR (all commits in the PR will be squashed such that only the tech spec will appear in the commit). A tech spec will have the following information:

- metadata: user story/task with reference to jira task and github issue(s) (author, date is managed by git in our workflow)

- summary of design + review (if applicable)

- summary of implementation + review

- tests results, new added tests and code coverage

- documentation

Template for a bug fix technical specification:

> Bug description: Blabla...
>
> Solution: Blabla...
>
> [Performance changes: explain why performance changed]
>
> [Additional changes:
> * first change
> * second change]


Template for a feature technical specification:

> Feature description: Blabla...
>
> Details:
> * added this and that
> * removed something
> * added a unit test for
>
> [Performance changes: explain why performance changed]
>
> [Additional changes:
> * first change
> * second change]

Important note: In both cases the purpose of "Additional Changes" is not to sneak in unrelated features but to allow for small refactorings, e.g. cleanup code that is touched by the feature/bug fix or to enable a cleaner implementation of the feature/bug fix. If a refactoring is not small a separate pull request should be opened with its own tech spec. The reviewer should point out if the refactoring is too big and the gate keeper should deny the merge in such cases.

### Review process

Once a feature/bug fix is implemented 

1. a) the developer **opens a PR** in the main repository, b) puts the **technical specification** there, c) does a **first review** of the changes himself to spot trivial problems (typos, formatting) and d) finally **signs in a comment** that he did his self-review. (This last point is to train us to do this step and not bother the reviewer with two many *stupid* issues.)
2. [the developer improves the code if needed]
2. the developer runs the jenkins tests and runs the performance benchmark (mention on github if performance is ok)
4. the developer assigns a reviewer in jira and moves the task to the "Needs review" column
5. a) the reviewer comments on / approves the PR
   b) very small fixes should be addressed by the reviewer (e.g. typos, update of a comment)
6. the reviewer moves the jira task to "Ready to merge" or "Needs refinement" (goto 2).
7. the gate keeper ensures that the technical specification is complete, puts the technical specification in the commit message and finally "squash and merge"s the PR. The gate keeper will inform the developer when his branch will be merged and should be updated to the master. 
