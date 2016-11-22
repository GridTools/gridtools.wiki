# Roles

### Product owner
The product owner is a domain expert. He is in contact with the community of users. His role is to ensure that the delivered products are what the community of users is expecting. He manages different products and defines the features for each of them. He prioritize the features in the development plan. He can also prioritize bugs to be solved.

He does not plan user stories to be developed, the team knows better its capacity to deliver user stories and complete features.

For GridTools the Product Owner is part of the core team, but has deep knowledge of the domain and is in close contact with the users of the libraries.

### Gatekeeper / Test manager
The gatekeeper is responsible of the quality of the product. For that reason he grants or denied pull requests made by the developer team.
This requires to be enforced, the system should prevent any member of the development team to commit a code unless the gatekeeper had granted access.
He ensures that the unit and regression tests are running correctly together with ensuring that every pull request includes a number of tests that cover ideal 100% of the path of the submitted code.
If a committed pull request had deteriorated the quality of the product, he might either revert the changes and ask the development team to rework them or assign a bug with high priority.

Many of the activities of the Gatekeeper can be automatize, for instance by using comment-triggered automated tests on GtiHub and obtaining a green flag from the system.

For small teams the gatekeeper can be a developer. He should have a deputy gatekeeper for when the code in consideration is made by the gatekeeper himself.

### Development team
The responsibility of the development team is to write code and tests of good quality to ensure that the planed features by the product owner will deliver the expected products. The team is fully responsible on the development process and gives an estimation of the time required to complete the features. The team together breaks the features into user stories and estimate development time. They plan together the user story to work on per sprint and assign them to each developer.

#### Dev team/tech lead
The team lead responsibility is on one hand to develop code as a member of the development team, and on the other hand is to ensure that the agile process is followed and respected. To do so he plans the different meeting, he manages consensus formation during design discussion on user stories, and he has the authority to have the final word in case disagreement.


#### Dev team member
A development team member do the break down into tasks of each user stories assigned to him. He writes the code, do design and implementation reviews ask by other team members, provide unit and regression tests for his development with path coverage. He writes a technical specification which explains his development and ask permission to the gatekeeper to commit the code. He also fixes any bug assign to him and writes the user documentation of the developed code.