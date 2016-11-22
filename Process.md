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
A developer should not be assigned 100% of his working time to develop and review code. A certain percent of working time is needed for administration purpose (including training and holidays), and another percent is granted for him to develop his own ideas and projects related to the CSCS strategy. A 50-60% of development time per sprint is reasonable.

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

### Technical specification

A technical specification is a text file which explain the committed code. The tech spec is part of the repository where the code resides. A tech specs will have the following information:

- metadata: user story/task reference, author, date, product release if applicable

- design+review

- implementation+review

- tests results, new added tests and code coverage

- documentation

