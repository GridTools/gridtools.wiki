# Roles

### Product owner
The product owner is a domain expert. He is in contact with the community of users. His role is to ensure that the delivered products are what the community of users is expecting. He manages different products and defines the features for each of them. He prioritize the features in the development plan. He can also prioritize bugs to be solved.

He does not plan user stories to be developed, the team knows better its capacity to deliver user stories and complete features.

For GridTools the Product Owner is part of the core team, but has deep knowledge of the domain and is in close contact with the users of the libraries.

### Gatekeeper / Test manager
The gatekeeper is responsible of the quality of the product. For that reason he grants or denied pull requests made by the developer team. This requires to be enforced, the system should prevent any member of the development team to commit a code unless the gatekeeper had granted access.
He ensures that the unit and regression tests are running correctly together.

Many of the activities of the Gatekeeper can be automatized, for instance by using comment-triggered automated tests on GitHub and obtaining a green flag from the system.

Checklist for the gatekeeper:

1. Is the Technical Specification there and complete? (should already be checked by the reviewer)
2. Do we need a performance test? This decision should be evaluated already by the reviewer.
3. When the PR is next in the _Ready to Merge_ queue: merge with the master and re-run jenkins tests if needed. In case of a merge conflict which is non-trivial to resolve hand it back to the developer.
4. Before merging check for some patterns which are easily missed by the reviewers
   - Is the license up-to-date? (Old PRs have a high probability that they have and old license somewhere. Just run the license checker...)
   - Does the PR use the new GT_INTERNAL_ERROR pattern in static asserts?
5. Finally:
   - Click on "Squash and merge".
   - Put a descriptive title for the feature/bugfix, usually the title of the PR is not descriptive enough.
   - Add the Jira ticket number in the parenthesis and all GitHub issue numbers which are resolved by this PR (and keep the issue number of the GitHub PR).
   - Copy the TS as the commit message and fix formatting and language. See old PRs for examples and the description for a TS in [[Process|Process]]. (Note that the commit message won't be displayed as Markdown.) Add a statement "Fixes #???" for each issue which is resolved by this PR to automatically close the issue on mere.



### Development team
The responsibility of the development team is to write code and tests of good quality to ensure that the planed features by the product owner will deliver the expected products. The team is fully responsible on the development process and gives an estimation of the time required to complete the features. The team together breaks the features into user stories and estimate development time. They plan together the user story to work on per sprint and assign them to each developer.

#### Dev team/tech lead
The team lead responsibility is on one hand to develop code as a member of the development team, and on the other hand is to ensure that the agile process is followed and respected. To do so he plans the different meeting, he manages consensus formation during design discussion on user stories, and he has the authority to have the final word in case disagreement.


#### Dev team member
A development team member do the break down into tasks of each user stories assigned to him. He writes the code, do design and implementation reviews ask by other team members, provide unit and regression tests for his development with path coverage. He writes a technical specification which explains his development and ask permission to the gatekeeper to commit the code. He also fixes any bug assign to him and writes the user documentation of the developed code.